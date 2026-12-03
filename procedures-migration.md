# 02 — Procédures de Migration (VMware vers XCP-ng & Proxmox VE)

## 1. Principes & Préparation Avant Migration

Pour éviter les écrans bleus (BSOD) sous Windows, les échecs de démarrage (kernel panic / mauvais nom d'interface réseau) sous Linux et les pertes de données, chaque migration suit une méthode cadrée en amont :

- **Inventaire de la VM source :** Relevé du nombre de vCPU, de la quantité de RAM, du type et de la taille des disques (`VMDK`), de la configuration réseau (MAC, VLAN, IP statique ou DHCP) et des services hébergés.
- **Nettoyage & Préparation OS :**
    - Désinstallation propre des **VMware Tools** (ou préparation du passage vers les pilotes natifs/paravirtualisés de l'hyperviseur cible).
    - Vérification de l'espace disque disponible et arrêt propre des services métiers sensibles (bases de données, annuaires, applications) avant la passe finale.
- **Sauvegarde de sécurité :** Prise d'un snapshot ou d'une sauvegarde complète côté VMware avant toute opération d'export ou de bascule.

---

## 2. Migration vers XCP-ng (via Xen Orchestra)

L'écosystème **XCP-ng / Xen Orchestra** intègre une fonctionnalité native d'importation directe depuis un hôte ESXi ou vCenter (*Import VM from VMware*).

### Étapes de migration

1. **Déclaration de la source VMware :** Dans **Xen Orchestra**, ajout de la connexion vers l'hôte ESXi / vCenter source.
2. **Importation de la VM :** Sélection de la VM à migrer, choix du **Resource Pool** (3 nœuds), du **Storage Repository (SR)** cible et du réseau de destination.
3. **Démarrage & Adaptation OS :**
    - **Sous Linux :** Vérification du montage des partitions (`/etc/fstab` en UUID plutôt que `/dev/sdX`), ajustement du nom d'interface réseau (`ens`/`eth`) si nécessaire et installation des **XCP-ng Guest Tools** (`xe-guest-utilities`).
    - **Sous Windows Server :** Démarrage de la VM, installation des **XCP-ng Windows PV Drivers** (réseau et stockage), vérification des cartes réseau et réactivation des paramètres IP statiques si réinitialisés.
4. **Validation fonctionnelle :** Test des accès réseau, des services applicatifs, de la supervision et réalisation d'une *Live Migration* entre les nœuds du pool XCP-ng.

---

## 3. Migration vers Proxmox VE (KVM / QEMU)

Sur **Proxmox VE**, la migration peut s'effectuer via l'outil d'importation natif ESXi intégré aux versions récentes de Proxmox ou par transfert/conversion des disques virtuels (`VMDK` vers le format cible du stockage Proxmox : `raw`/`LVM-thin`, `ZFS` ou `QCOW2`).

### Étapes de migration

1. **Création ou importation de la VM :**
    - Importation via la source de stockage ESXi dans Proxmox VE ou création d'une nouvelle VM paramétrée avec le contrôleur disque (**VirtIO SCSI single**) et la carte réseau (**VirtIO**).
2. **Conversion & Rattachement des disques :** Conversion des disques `VMDK` si nécessaire (ex. via `qemu-img convert`) vers le stockage cible du cluster Proxmox (3 nœuds), puis rattachement du disque bootable.
3. **Gestion des pilotes & du démarrage :**
    - **Sous Linux :** Génération d'un nouvel `initramfs` (`update-initramfs -u` ou `dracut --force`) si le contrôleur de stockage change vers `virtio_scsi` / `virtio_blk`, et vérification de la configuration réseau.
    - **Sous Windows Server :** *Point critique* — installer le pilote de stockage **VirtIO (`viostor`)** et le pilote réseau **VirtIO (`NetKVM`)** (via l'ISO `virtio-win`) *avant* de basculer le disque système sur VirtIO afin d'éviter un démarrage en erreur (`INACCESSIBLE_BOOT_DEVICE`).
4. **Validation fonctionnelle :** Contrôle des services, des flux réseau, de la synchronisation du cluster et test de migration à chaud entre nœuds Proxmox.

---

## 4. Stratégie de Bascule (Minimiser l'Indisponibilité)

- **Phase de pré-migration (à chaud) :** Premier transfert/import de la VM pour valider la compatibilité OS, les pilotes et estimer la durée de copie des données.
- **Fenêtre de bascule (à froid / courte coupure) :** Arrêt propre de la VM VMware, synchronisation finale des modifications (ou import final), démarrage sur le nouvel hyperviseur (XCP-ng ou Proxmox VE) et bascule DNS / IP si nécessaire.
- **Plan de retour arrière (*Rollback*) :** Conservation temporaire de la VM arrêtée sur VMware pendant la phase de recette afin de pouvoir redémarrer l'ancien environnement en cas d'anomalie bloquante.

## 5. Automatisation de la Migration (XCP-ng & Proxmox VE)

Pour industrialiser le transfert et la remise en service des machines virtuelles (lot de VMs Linux et Windows) sans ressaisie manuelle, l'automatisation s'appuie sur l'API / CLI de chaque plateforme et des scripts de préparation/post-migration :

### A. Automatisation sur XCP-ng (CLI `xe` & API Xen Orchestra)
* **Scriptage via `xe` (hôte/pool XCP-ng) ou API REST Xen Orchestra :** Automatisation de la création des VMs cibles, de l'attachement aux réseaux/VLANs, du démarrage et de la *Live Migration* entre les nœuds du pool.
* **Post-migration Linux & Windows :** Injection automatique des paramètres réseau, des clés SSH ou des scripts de configuration (ex. activation de l'agent de supervision et vérification des services) dès le premier boot.

```bash
# Exemple de script d'automatisation côté hôte XCP-ng (vérification pool, liste VMs et migration à chaud)
#!/usr/bin/env bash
set -euo pipefail

VM_NAME="${1:?Usage: $0 <nom_vm> <hote_cible>}"
TARGET_HOST="${2:?Usage: $0 <nom_vm> <hote_cible>}"

VM_UUID=$(xe vm-list name-label="$VM_NAME" --minimal)
HOST_UUID=$(xe host-list name-label="$TARGET_HOST" --minimal)

if [[ -z "$VM_UUID" \vert{}\vert{} -z "$HOST_UUID" ]]; then
  echo "Erreur : VM ou hôte cible introuvable." >&2
  exit 1
fi

echo "Migration à chaud de $VM_NAME ($VM_UUID) vers $TARGET_HOST ($HOST_UUID)..."
xe vm-migrate vm="$VM_UUID" host="$HOST_UUID" live=true
echo "Migration terminée avec succès."

```

## B. Automatisation sur Proxmox VE (qm, pvesh & qemu-img)

 * Conversion & création automatisée : Utilisation de qemu-img convert pour convertir les disques VMDK vers le format cible (qcow2 ou raw), suivie de qm create et qm importdisk pour instancier la VM avec les pilotes VirtIO SCSI et réseau VirtIO.

 * Déploiement reproductible : Combinaison des commandes qm / API Proxmox (pvesh) avec Cloud-Init (Linux) ou Cloudbase-Init (Windows) pour standardiser l'adressage IP, les comptes d'administration et les agents au démarrage.

```bash
# Exemple de script d'automatisation sur un nœud Proxmox VE (conversion VMDK + création VM VirtIO)
#!/usr/bin/env bash
set -euo pipefail

VM_ID="${1:?Usage: $0 <vmid> <nom_vm> <chemin_vmdk> <storage_cible>}"
VM_NAME="${2:?Usage: $0 <vmid> <nom_vm> <chemin_vmdk> <storage_cible>}"
VMDK_PATH="${3:?Usage: $0 <vmid> <nom_vm> <chemin_vmdk> <storage_cible>}"
TARGET_STORAGE="${4:?Usage: $0 <vmid> <nom_vm> <chemin_vmdk> <storage_cible>}"

qm create "$VM_ID" \
  --name "$VM_NAME" \
  --memory 4096 \
  --cores 2 \
  --cpu x86-64-v2-AES \
  --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-single \
  --ostype l26

qm importdisk "$VM_ID" "$VMDK_PATH" "$TARGET_STORAGE" --format raw
qm set "$VM_ID" --scsi0 "${TARGET_STORAGE}:vm-${VM_ID}-disk-0,discard=on,ssd=1"
qm set "$VM_ID" --boot order=scsi0

echo "VM $VM_NAME (ID$VM_ID) créée et disque importé sur $TARGET_STORAGE."
```

## C. Bonnes pratiques d'industrialisation
 * Exécution par lots (Batch) : Migrer d'abord un lot pilote (VM non critique) pour valider le script, puis traiter les VMs par vagues avec journalisation (logs) de chaque étape.
 * Vérification post-bascule automatisée : Contrôler automatiquement l'état de la VM (running), la connectivité réseau (ping / port applicatif) et la remontée de supervision avant de clore la fenêtre de migration.

