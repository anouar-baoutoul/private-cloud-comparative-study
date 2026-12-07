# Résultats des benchmarks OpenStack

Auteur : Anouar Baoutoul
EMSI Marrakech - 4IIR
Projet : Etude comparative des clouds privés

## Résultats expérimentaux

| Indicateur | Test 1 | Test 2 | Test 3 | Moyenne |
|---|---:|---:|---:|---:|
| CPU (events/s) | 472.08 | 477.68 | 469.92 | 473.23 |
| RAM (MiB/s) | 6967.67 | 7211.60 | 7120.18 | 7099.82 |
| Lecture (MiB/s) | 1465 | 1798 | 1714 | 1659 |
| Ecriture (MiB/s) | 217 | 241 | 265 | 241 |
| Reseau (Gbit/s) | 2.50 | 2.37 | 2.36 | 2.41 |
| Latence (ms) | 0.949 | 0.790 | 0.875 | 0.871 |
| Deploiement (s) | 17.380 | 16.300 | 16.255 | 16.645 |

## Analyse

- Les mesures ont été répétées trois fois.
- Aucune perte de paquets lors des tests de latence.
- Les accès non autorisés à MariaDB et Samba ont échoué.
- Le temps de déploiement correspond à une instance CirrOS
  jusqu'au statut ACTIVE.

## Limites expérimentales

- Environnement virtualisé VMware Workstation.
- Emulation QEMU sans accélération KVM.
- Benchmarks réalisés avec 1 vCPU et 2 Go de RAM.
- Influence possible des caches sur les performances disque.
- Résultats non directement généralisables à un cloud de production.
