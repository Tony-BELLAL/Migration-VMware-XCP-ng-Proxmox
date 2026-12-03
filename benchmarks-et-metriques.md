# 03 — Benchmarks & Métriques (XCP-ng vs Proxmox VE)
    
## 1. Méthodologie & Conditions de Test
    
Pour garantir une comparaison fiable et reproductible entre le cluster **XCP-ng (3 nœuds)** et le cluster **Proxmox VE (3 nœuds)**, chaque campagne suit des règles strictes :
   - **Iso-périmètre matériel & réseau :** Tests exécutés sur des configurations matérielles équivalentes (vCPU, RAM, stockage et interfaces réseau dédiées) afin d'isoler le comportement de chaque hyperviseur.
   - **Isolation des mesures :** Exécution des benchmarks hors charge parasite, avec plusieurs passes successives et conservation de la médiane/moyenne pour lisser les variations ponctuelles.
   - **Traçabilité :** Enregistrement des paramètres exacts (taille de bloc, nombre de threads, durée, stockage cible, mode de migration) et des mesures avant/après charge.
    
## 2. Niveau 1 — Benchmarks Hyperviseur (Hôtes & Stockage)
    
Ce premier niveau évalue les performances brutes de la couche de virtualisation et des sous-systèmes :
  - **Calcul CPU :** Mesure du débit de calcul et du comportement sous forte concurrence multi-cœurs (`sysbench cpu` ou équivalent).
  - **Mémoire :** Évaluation de la bande passante mémoire et de la latence (`sysbench memory` / `mbw`).
  - **Stockage (IOPS, Débit & Latence) :** Mesure des lectures/écritures séquentielles et aléatoires (`fio` avec profils `randread`, `randwrite`, `read`, `write`, `bs=4k` et `bs=64k`, `iodepth` varié) sur les différents types de stockage (local, partagé NFS/iSCSI, ZFS/Ceph selon le cluster).
  - **Réseau :** Mesure du débit maximal, de la gigue et de la latence entre nœuds et VMs (`iperf3` et `ping` / `sockperf`).
    
## 3. Niveau 2 — Benchmarks Machines Virtuelles (Linux & Windows)
    
Ce deuxième niveau mesure l'expérience réelle des systèmes invités et des opérations d'exploitation courantes :
    
- **Workloads Linux & Windows Server :**
  - **Linux :** Tests CPU/RAM/disque applicatifs (`sysbench`, `fio` dans la VM) et temps de réponse réseau avec pilotes paravirtualisés (`xe-guest-utilities` / `VirtIO`).
  - **Windows Server :** Réactivité système, débits disque/réseau avec les pilotes natifs (**XCP-ng Windows PV Drivers** vs **VirtIO drivers**) et comportement sous charge.

- **Opérations de cycle de vie :**
  - Temps de création/clonage d'une VM depuis un template.
  - Temps de prise et de suppression de *snapshot* (notamment avec mémoire/état ou disque actif).
    
## 4. Niveau 3 — Benchmarks Cluster, Haute Disponibilité & Résilience
Ce troisième niveau valide le comportement des clusters à **3 nœuds** en situation de mobilité et de panne :

- **Live Migration (Migration à chaud) :**
    - Mesure de la durée totale de migration d'une VM active entre deux nœuds du cluster/pool.
    - Observation de l'impact réseau et de la coupure éventuelle (*downtime* / perte de paquets pendant la bascule finale).
- **Haute Disponibilité (HA) & Quorum :**
    - Simulation de la perte d'un nœud du cluster (3 nœuds → 2 nœuds actifs : maintien du quorum).
    - Mesure du temps de détection de la panne et de redémarrage automatique des VMs protégées sur les nœuds survivants.
- **Sauvegarde & Restauration :**
    - Temps d'exécution d'une sauvegarde complète puis incrémentale (via **Xen Orchestra** côté XCP-ng et outils de sauvegarde / **Proxmox Backup Server** côté Proxmox VE).
    - Temps de restauration d'une VM et vérification de l'intégrité des données.
    
## 5. Tableau de Synthèse des Résultats

> **Note méthodologique :** Les valeurs chiffrées ci-dessous correspondent aux mesures relevées sur le banc de test (XCP-ng). Les ordres de grandeur attendus sur Proxmox VE (à matériel identique) servent de référence avant campagne complète.
> 

| Axe de test | Métrique / Indicateur | Unité | XCP-ng (3 nœuds) | Proxmox VE (3 nœuds) | Observation |
| --- | --- | --- | --- | --- | --- |
| **CPU (Single-Thread)** | Débit de calcul `sysbench cpu` (1 thread) | `events/s` | **1 076** *(mesuré)* | *~1 080 – 1 120 (attendu)* | Écart marginal (< 5 %) attendu entre Xen et KVM en calcul pur |
| **Mémoire (RAM)** | Bande passante séquentielle `sysbench memory` | `MiB/s` | **6 349** *(mesuré)* | *~6 500 – 7 000 (attendu)* | Légère surcouche possible côté Dom0 XCP-ng selon l'allocation RAM |
| **Stockage (4K Rand)** | IOPS lecture / écriture & latence (`fio`) | `IOPS` / `ms` | *À mesurer* | *Généralement +10 à +20 % IOPS* | KVM + VirtIO SCSI offre souvent une latence I/O plus faible que Xen |
| **Réseau Inter-Nœuds** | Débit maximal TCP (`iperf3`) | `Gbit/s` | *À mesurer* | *Équivalent (proche du lien physique)* | Limité par l'interface physique (1 GbE ou 10 GbE) sur les deux |
| **VM Linux / Windows** | Réactivité sous charge & pilotes PV | `MB/s` / `IOPS` | *À mesurer* | *Très proche (avec VirtIO)* | Windows nécessite VirtIO (PVE) ou XCP-ng PV Drivers |
| **Live Migration** | Durée totale & coupure réseau (`ping`) | `s` / `ms` | *À mesurer* | *Équivalent à RAM égale* | Dépend surtout de la RAM active de la VM et du réseau de migration |
| **Bascule HA** | Temps de redémarrage VMs après perte nœud | `s` | *À mesurer* | *~60 – 120 s (selon fencing)* | Maintien du quorum assuré à 2/3 nœuds sur les deux clusters |
| **Sauvegarde / Restore** | Durée backup incrémental & restauration | `min` / `s` | *À mesurer* | *Équivalent (XOA vs PBS)* | CBT/incrémental natif via Xen Orchestra et Proxmox Backup Server |
