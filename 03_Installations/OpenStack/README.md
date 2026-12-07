# OpenStack - Private Cloud Comparative Study

## Responsable

Anouar Baoutoul - EMSI Marrakech - 4IIR

## Objectif

Déployer et évaluer une infrastructure de cloud privé
OpenStack pour une ONG fictive.

## Technologies

OpenStack, DevStack, Ubuntu, VMware, QEMU, Neutron,
OVN, Nova, Cinder, Nginx, MariaDB et Samba.

## Documentation

- [Guide d'installation](Guide_Installation.md)
- [Configuration ONG](Configuration_ONG.md)
- [Architecture](../../06_Architecture/OpenStack/Architecture_OpenStack.md)
- [Résultats des benchmarks](../../05_Resultats/OpenStack/Synthese_Resultats.md)
- [Captures d'écran](../../09_Captures_Ecran/OpenStack)

## Résultats moyens

| Indicateur | Performance |
|---|---:|
| CPU | 473.23 events/s |
| RAM | 7099.82 MiB/s |
| Lecture disque | 1659 MiB/s |
| Écriture disque | 241 MiB/s |
| Réseau | 2.41 Gbit/s |
| Latence | 0.871 ms |
| Déploiement CirrOS | 16.645 s |

## Sécurité

Aucun mot de passe ni aucune clé SSH privée
ne doit être publié dans le dépôt.

## Limites expérimentales

Environnement pédagogique sous QEMU sans accélération
KVM. Les résultats ne représentent pas directement
les performances d'un cloud de production.
