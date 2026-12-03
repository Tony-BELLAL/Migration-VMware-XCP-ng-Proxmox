# 01 — Contexte & Architecture du POC

## 1. Contexte & Objectifs du POC

Face à l'évolution des modèles de licences et des coûts d'exploitation de l'écosystème **VMware**, ce Proof of Concept (POC) a pour objectif d'évaluer de manière objective et reproductible deux alternatives open-source majeures : **XCP-ng** et **Proxmox VE**.

### Enjeux techniques de l'évaluation
* **Comparer les architectures :** Opposer l'approche hyperviseur type 1 dédié (**XCP-ng / Xen** piloté par **Xen Orchestra**) à l'approche hyperviseur Linux intégré (**Proxmox VE / KVM-QEMU**).
* **Identifier les forces et limites :** Évaluer l'ergonomie d'administration, la gestion du stockage partagé, la haute disponibilité (HA), les sauvegardes natives et la courbe d'apprentissage.
* **Mesurer les performances réelles :** Réaliser des campagnes de tests à iso-périmètre sur trois niveaux (hyperviseur nu, machines virtuelles Linux/Windows et fonctionnalités de cluster).
* **Valider la migration :** Tester l'importation et la conversion de machines virtuelles existantes depuis VMware.

---

## 2. Topologie de l'Environnement de Test

L'environnement de test est constitué de **deux clusters distincts à 3 nœuds chacun**, permettant de tester en parallèle les mécanismes de clustering, de quorum, de migration à chaud (*Live Migration*) et de bascule automatique (HA).

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 40, 'rankSpacing': 55, 'curve': 'basis'}}}%%
flowchart TB
    %% ADMINISTRATION & SUPERVISION
    ADMIN["🖥️ Poste d'Administration & Outils de Benchmark<br/>Accès Web UI / CLI / Collecte des métriques"]

    %% CLUSTER 1 : XCP-NG
    subgraph XCP["CLUSTER 1 : XCP-NG (3 Nœuds — Hyperviseur Xen)"]
        direction LR
        XCP1["Nœud XCP-01<br/>Pool Master"]
        XCP2["Nœud XCP-02<br/>Member"]
        XCP3["Nœud XCP-03<br/>Member"]
        XO["🎛️ Xen Orchestra (XOA)<br/>Console centrale & Backups"]
    end

    %% CLUSTER 2 : PROXMOX VE
    subgraph PVE["CLUSTER 2 : PROXMOX VE (3 Nœuds — KVM / QEMU)"]
        direction LR
        PVE1["Nœud PVE-01<br/>Web UI & Corosync"]
        PVE2["Nœud PVE-02<br/>Web UI & Corosync"]
        PVE3["Nœud PVE-03<br/>Web UI & Corosync"]
        PBS["💾 Proxmox Backup Server<br/>(Optionnel / Sauvegarde dédiée)"]
    end

    %% INFRASTRUCTURE SOUS-JACENTE (SOURCE & STOCKAGE)
    subgraph INFRA["INFRASTRUCTURE RÉSEAU, STOCKAGE & SOURCE MIGRATION"]
        direction LR
        NET["🔀 Réseau Dédié<br/>Management / Flux VMs / Stockage & Migration"]
        SAN["🗄️ Stockage Partagé<br/>(NFS / iSCSI / Ceph / ZFS)"]
        VMW["📦 Environnement VMware Source<br/>(VMs de référence à migrer)"]
    end

    ADMIN --> XO
    ADMIN --> PVE1

    XCP <--> NET
    PVE <--> NET
    NET <--> SAN
    VMW -.->|Export / Import VMs| XCP
    VMW -.->|Import direct / Conversion| PVE

    %% STYLES CONTRASTÉS
    style ADMIN fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff
    style XCP fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style PVE fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style INFRA fill:#1e293b,stroke:#10b981,stroke-width:2px,color:#f8fafc

    style XCP1 fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style XCP2 fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style XCP3 fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style XO fill:#0369a1,stroke:#bae6fd,stroke-width:2px,color:#ffffff

    style PVE1 fill:#d97706,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style PVE2 fill:#d97706,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style PVE3 fill:#d97706,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style PBS fill:#b45309,stroke:#fde68a,stroke-width:1.5px,color:#ffffff

    style NET fill:#047857,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style SAN fill:#065f46,stroke:#d1fae5,stroke-width:1.5px,color:#ffffff
    style VMW fill:#0f766e,stroke:#ccfbf1,stroke-width:1.5px,color:#ffffff
```
## 3. Architecture des Deux Clusters

### A. Cluster XCP-ng (3 serveurs)

 * Architecture système : Hyperviseur Type 1 basé sur le micro-noyau Xen avec un domaine de contrôle allégé (Dom0).
 * Organisation en Pool : Les 3 hôtes sont regroupés au sein d'un même Resource Pool (1 Pool Master + 2 membres) partageant un référentiel de stockage (Storage Repository - SR).
 * Administration & Sauvegarde : Pilotage centralisé via l'appliance web Xen Orchestra (XOA), qui gère l'administration multi-pool, la migration depuis VMware (V2V), la réplication et les sauvegardes incrémentales sans agent.

### B. Cluster Proxmox VE (3 serveurs)

 * Architecture système : Distribution Linux basée sur Debian intégrant l'hyperviseur KVM/QEMU (virtualisation complète) et les conteneurs LXC.
 * Organisation en Cluster : Les 3 nœuds forment un cluster Proxmox VE Cluster Manager (pvecm) reposant sur Corosync pour la synchronisation de la configuration et le maintien du quorum à 3 nœuds.
 * Administration & Sauvegarde : Interface web native intégrée sur chaque nœud (architecture sans point de défaillance unique pour la console d'administration), couplée aux outils intégrés de sauvegarde (vzdump / Proxmox Backup Server).

## 4. Matrice des Critères d'Évaluation du POC

| Domaine évalué | Points de contrôle & Métriques |
|---|---|
| Déploiement & Prise en main | Facilité d'installation des nœuds, création du cluster/pool, configuration réseau et stockage partagé |
| Migration depuis VMware | Compatibilité d'importation (Linux & Windows), gestion des pilotes (VirtIO vs Xen Guest Tools), temps d'arrêt |
| Performances (Benchmarks) | Tests CPU, mémoire, débit/IOPS stockage et latence réseau (hyperviseur pur, VMs et charge multi-VMs) |
| Haute Disponibilité & Cluster | Temps de Live Migration, comportement lors de la perte brutale d'un nœud (bascule HA, gestion du quorum) |
| Sauvegarde & Restauration | Sauvegardes incrémentales à chaud, déduplication, vitesse de restauration complète ou granulaire |
| Exploitation & Coûts | Ergonomie de la console, automatisation (API / Terraform / Cloud-Init), modèle de support et licensing |
