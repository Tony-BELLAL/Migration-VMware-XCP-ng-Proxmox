# POC Migration & Benchmark d'Hyperviseurs : VMware vers XCP-ng et Proxmox VE

![Statut](https://img.shields.io/badge/Statut-POC%20en%20cours-orange)
![Hyperviseurs](https://img.shields.io/badge/Cibles-XCP--ng%20%7C%20Proxmox%20VE-blue)
![Source](https://img.shields.io/badge/Source-VMware%20ESXi-lightgrey)

## 1. Présentation du Projet

Ce dépôt documente un **Proof of Concept (POC)** visant à évaluer deux alternatives open-source à **VMware** : **XCP-ng** (piloté par **Xen Orchestra**) et **Proxmox VE**.

L'étude s'appuie sur un environnement de test composé de **deux clusters distincts de 3 serveurs chacun** (3 nœuds XCP-ng et 3 nœuds Proxmox VE) afin de comparer objectivement les deux solutions sur la migration de machines virtuelles, les performances matérielles/applicatives et la haute disponibilité.

---

## 2. Sommaire de la Documentation

| Module | Description |
| --- | --- |
| **01-contexte-et-architecture.md** | Objectifs du POC, schéma d'architecture des deux clusters (3 nœuds XCP-ng & 3 nœuds Proxmox VE) et critères d'évaluation |
| **02-procedures-migration.md** | Méthodologie de migration depuis VMware (Linux & Windows), gestion des pilotes et scripts d'automatisation (`xe`, `qm`, `qemu-img`) |
| **03-benchmarks-et-metriques.md** | Protocoles de tests (Hyperviseur pur, VMs, Cluster HA / Live Migration) et tableau de suivi des mesures |
| **04-bilan-et-comparatif.md** | Matrice comparative des forces et limites, premiers retours du POC et préconisations |

---

## 3. Périmètre Technique & Architecture de Test

- **Cluster XCP-ng (3 nœuds) :** Hyperviseur Type 1 (Xen) organisé en *Resource Pool* avec stockage partagé et administration centralisée via **Xen Orchestra (XOA)**.
- **Cluster Proxmox VE (3 nœuds) :** Hyperviseur Debian / **KVM-QEMU** + conteneurs **LXC** avec gestion de quorum **Corosync** et interface web distribuée.
- **Workloads migrés :** Machines virtuelles **Linux** et **Windows Server** importées depuis VMware avec adaptation des pilotes paravirtualisés (**XCP-ng Guest Tools / PV Drivers** vs **VirtIO**).

---

## 4. Avancement du POC

- [x]  Déploiement des deux clusters de test (3 nœuds XCP-ng et 3 nœuds Proxmox VE)
- [x]  Rédaction des procédures de migration manuelle et automatisée (Linux & Windows)
- [x]  Premiers relevés de performance CPU single-thread (`1 076 events/s`) et mémoire (`6 349 MiB/s`)
- [ ]  Finalisation des campagnes de benchmarks stockage (`fio`), réseau (`iperf3`), *Live Migration* et bascule HA
- [ ]  Rédaction de la conclusion finale et choix d'architecture cible
