# 04 — Bilan & Comparatif (XCP-ng vs Proxmox VE)

> **État d'avancement :** Ce bilan reflète les observations et premiers résultats recueillis à ce stade du POC (clusters de 3 nœuds XCP-ng et 3 nœuds Proxmox VE). Il sera consolidé au fur et à mesure de la finalisation des campagnes de benchmarks et de migration.

---

## 1. Synthèse Comparative : XCP-ng vs Proxmox VE

| Critère | XCP-ng (3 nœuds + Xen Orchestra) | Proxmox VE (3 nœuds) |
| :--- | :--- | :--- |
| **Architecture** | Hyperviseur Type 1 (Xen) avec domaine de contrôle (*Dom0*) et gestion par *Pool* | Distribution Linux (Debian) intégrant **KVM/QEMU** (VMs) et **LXC** (conteneurs) |
| **Administration** | Console **Xen Orchestra** centralisée très ergonomique (sauvegardes, réplication, import VMware) | Interface web intégrée sur chaque nœud, complète, directe et orientée administration système Linux |
| **Points forts** | Gestion fluide des pools, sauvegardes incrémentales intégrées via XOA, migration directe depuis VMware | Polyvalence (VMs + LXC), écosystème très riche (ZFS, Ceph, Proxmox Backup Server), forte adoption communautaire |
| **Points de vigilance** | Nécessite de bien dimensionner et isoler le *Dom0* ; certaines fonctions avancées passent par Xen Orchestra | Courbe d'apprentissage sur le stockage (LVM-thin, ZFS, Ceph) et le quorum/réseau du cluster |

---

## 2. Premiers Retours du POC

* **État des mesures :** Les premières métriques de base ont été relevées (`1 076 events/s` en calcul single-thread et `6 349 MiB/s` en bande passante mémoire) ; les tests complémentaires (stockage IOPS, réseau, VMs Linux/Windows, *Live Migration* et bascule HA) sont en cours d'exécution sur les deux clusters de 3 nœuds.
* **Migration VMware :** L'approche combinant préparation des VMs (pilotes, disques, sauvegardes) et automatisation (`xe` / Xen Orchestra côté XCP-ng, `qm` / `qemu-img` côté Proxmox VE) permet de structurer des migrations reproductibles.

---

## 3. Recommandations d'Orientation

* **Privilégier XCP-ng (avec Xen Orchestra)** si l'objectif est une approche très proche d'un hyperviseur dédié avec une interface centralisée de gestion, de sauvegarde et de migration depuis VMware.
* **Privilégier Proxmox VE** si l'on recherche une plateforme unifiée VM + conteneurs LXC, une intégration poussée avec ZFS/Ceph/PBS et un contrôle fin sous environnement Debian/KVM.
* **Décision finale :** À arrêter une fois l'ensemble des tests de charge, de haute disponibilité et de restauration validés sur les deux clusters de 3 nœuds.
