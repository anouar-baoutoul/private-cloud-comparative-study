
# Private Cloud Comparative Study

![Project](https://img.shields.io/badge/Project-11-blue)
![EMSI](https://img.shields.io/badge/EMSI-4IIR-green)
![Status](https://img.shields.io/badge/Status-In_Progress-orange)
![Cloud](https://img.shields.io/badge/Infrastructure-Private_Cloud-blue)
![Deadline](https://img.shields.io/badge/Deadline-22_December_2026-red)

## 1. Présentation du projet

Étude comparative des solutions de cloud privé open source
et commerciales dans le cadre du projet académique n°11
de l'EMSI Marrakech.

Ce projet consiste à analyser, déployer, tester et comparer
différentes solutions de cloud privé afin d'identifier
la solution la plus adaptée aux besoins d'une organisation
non gouvernementale (ONG).

## 2. Équipe du projet

| Étudiant | Établissement |
|---|---|
| Anouar Baoutoul | EMSI Marrakech |
| Adam Talibi | EMSI Marrakech |
| Yassine Mguadda | EMSI Marrakech |
| Maria Jaidane | EMSI Marrakech |

**Filière :** Ingénierie Informatique et Réseaux  
**Niveau :** 4ème année  
**Année universitaire :** 2026-2027  
**Date de remise :** 22 décembre 2026

## 3. Contexte et problématique

Face à l'augmentation des besoins en matière de stockage,
de sécurité et de puissance de calcul, une ONG souhaite
mettre en place une infrastructure de cloud privé.

La problématique consiste à déterminer quelle solution
offre le meilleur compromis entre les coûts, la sécurité,
les performances, les fonctionnalités, la facilité
d'administration et le support technique.

## 4. Objectifs

- Comprendre les fondamentaux du cloud privé.
- Identifier les besoins techniques et financiers de l'ONG.
- Étudier les solutions open source et commerciales.
- Déployer des environnements cloud de laboratoire.
- Réaliser des tests fonctionnels et de performance.
- Comparer les coûts d'exploitation sur trois ans.
- Évaluer la sécurité et la facilité d'administration.
- Construire une matrice de décision multicritère.
- Recommander une architecture adaptée à l'ONG.

## 5. Solutions étudiées

| Solution | Type | Évaluation prévue |
|---|---|---|
| OpenStack | Open source | Déploiement et tests |
| Apache CloudStack | Open source | Déploiement et tests |
| OpenNebula | Open source | Déploiement et tests |
| VMware vCloud Suite / Cloud Foundation | Commercial | Documentation et laboratoire si accessible |
| Microsoft Azure Stack Hub | Commercial | Analyse documentaire |

## 6. Technologies et outils

### Infrastructure et virtualisation

- VMware Workstation
- Ubuntu Server
- KVM / QEMU
- OpenStack / DevStack
- Apache CloudStack
- OpenNebula / miniONE

### Tests et performances

- Sysbench
- Fio
- iPerf3
- Nginx
- Curl

### Analyse des données

- Python
- Pandas
- NumPy
- Matplotlib
- Microsoft Excel

### Gestion du projet

- Git
- GitHub
- Visual Studio Code
- Draw.io
- LaTeX

## 7. Architecture du laboratoire

```mermaid
flowchart TD
    A[Machine physique Windows 11]
    A --> B[VMware Workstation]
    B --> C[Ubuntu - OpenStack]
    B --> D[Ubuntu - CloudStack]
    B --> E[Ubuntu - OpenNebula]
    C --> F[Instance de test]
    D --> G[Instance de test]
    E --> H[Instance de test]
    F --> I[Collecte des résultats]
    G --> I
    H --> I
    I --> J[Analyse comparative Python]
    J --> K[Matrice de décision]
    K --> L[Recommandation finale]
```

## 8. Structure du repository

```text
private-cloud-comparative-study/
│
├── 01_Analyse_Besoins/
├── 02_Etude_Theorique/
├── 03_Installations/
│   ├── OpenStack/
│   ├── CloudStack/
│   ├── OpenNebula/
│   ├── VMware/
│   └── Azure_Stack_Hub/
├── 04_Tests/
│   ├── CPU/
│   ├── Memoire/
│   ├── Stockage/
│   ├── Reseau/
│   ├── Securite/
│   └── Deploiement/
├── 05_Resultats/
├── 06_Architecture/
├── 07_Rapport/
├── 08_Presentation/
├── 09_Captures_Ecran/
├── .gitignore
└── README.md
```

## 9. Critères de comparaison

| Critère | Pondération proposée |
|---|---:|
| Coût total de possession (TCO) | 30 % |
| Sécurité | 25 % |
| Facilité de gestion | 20 % |
| Fonctionnalités | 15 % |
| Écosystème et support | 10 % |
| **Total** | **100 %** |

## 10. Méthodologie des tests

| ID | Test | Indicateur |
|---|---|---|
| T01 | Installation | Durée d'installation |
| T02 | Déploiement VM | Temps de création |
| T03 | CPU | Événements par seconde |
| T04 | Mémoire | Débit mémoire |
| T05 | Stockage | IOPS et débit |
| T06 | Réseau | Bande passante et latence |
| T07 | Sécurité | Contrôle des accès |
| T08 | Pare-feu | Filtrage réseau |
| T09 | Snapshot | Temps de restauration |
| T10 | Administration | Facilité de gestion |

Les benchmarks locaux seront réalisés dans des conditions
matérielles comparables, avec trois répétitions par test.

Les résultats expérimentaux seront distingués des
informations documentaires et des estimations financières.

## 11. Roadmap

- [x] Création du repository GitHub
- [x] Initialisation de la structure du projet
- [x] Rédaction du README
- [ ] Analyse des besoins de l'ONG
- [ ] Vérification de l'environnement matériel
- [ ] Installation de VMware Workstation
- [ ] Installation Ubuntu Server
- [ ] Déploiement OpenStack
- [ ] Déploiement CloudStack
- [ ] Déploiement OpenNebula
- [ ] Étude VMware et Azure Stack Hub
- [ ] Réalisation des tests pratiques
- [ ] Analyse comparative des résultats
- [ ] Finalisation du rapport

## 12. Planning

| Période | Activité |
|---|---|
| 5-6 décembre | Initialisation et préparation |
| 7-8 décembre | OpenStack |
| 9-10 décembre | CloudStack |
| 11-12 décembre | OpenNebula |
| 13-14 décembre | Solutions commerciales |
| 15-17 décembre | Tests et benchmarks |
| 18-19 décembre | Analyse comparative |
| 20-21 décembre | Rapport final |
| 22 décembre | Remise du projet |

## 13. Livrables

- Repository GitHub documenté.
- Environnements cloud de laboratoire.
- Scripts de tests reproductibles.
- Captures d'écran des installations.
- Données expérimentales au format CSV.
- Graphiques comparatifs.
- Matrice de décision multicritère.
- Rapport académique de 20 à 30 pages.

## 14. Documentation officielle

- OpenStack : https://docs.openstack.org/
- CloudStack : https://docs.cloudstack.apache.org/
- OpenNebula : https://docs.opennebula.io/
- VMware : https://www.vmware.com/
- Azure Stack Hub : https://learn.microsoft.com/azure-stack/

---

Projet académique n°11 — EMSI Marrakech  
Année universitaire 2026-2027.
