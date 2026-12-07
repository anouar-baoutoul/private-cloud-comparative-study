# Configuration du cloud privé ONG

## 1. Projet OpenStack

- Projet : ONG
- Domaine : Default
- Utilisateur membre : ong-user
- Administration : Horizon et OpenStack CLI

## 2. Configuration réseau

| Paramètre | Valeur |
|---|---|
| Réseau privé | ONG-Network |
| Sous-réseau | ONG-Subnet |
| CIDR | 10.10.10.0/24 |
| Passerelle | 10.10.10.1 |
| Routeur | ONG-Router |
| Réseau externe | public |
| IP flottante | 172.24.4.59 |
| Technologie réseau | Neutron OVN |

## 3. Instances déployées

| Instance | IP privée | CPU | RAM | Disque |
|---|---|---|---|---|
| ONG-Web | 10.10.10.111 | 1 vCPU | 2 Go | 20 Go |
| ONG-DB | 10.10.10.71 | 1 vCPU | 2 Go | 20 Go |
| ONG-Files | 10.10.10.195 | 1 vCPU | 2 Go | 20 Go |

Image utilisée : Ubuntu 24.04 LTS.

## 4. Serveur ONG-Web

- Service : Nginx
- Port HTTP : 80
- Port SSH : 22
- IP flottante : 172.24.4.59

Vérification :

```bash
systemctl is-active nginx
```

## 5. Serveur ONG-DB

- SGBD : MariaDB
- Base de données : ong_db
- Table de démonstration : beneficiaires
- Utilisateur applicatif : ong_app
- Port : 3306
- Adresse d'écoute : 10.10.10.71

L'utilisateur applicatif dispose uniquement des droits
de lecture sur la base ong_db depuis ONG-Web.

## 6. Serveur ONG-Files

- Service : Samba
- Partage : ONG-Documents
- Port : 445
- Authentification obligatoire

## 7. Stockage Cinder

- Nom : ONG-Storage
- Capacité : 10 Gio
- Backend : LVM Thin Provisioning
- Périphérique : /dev/vdb
- Système de fichiers : EXT4
- Point de montage : /srv/ong-files
- Montage automatique configuré avec UUID dans /etc/fstab

## 8. Politique de sécurité

| Source | Destination | Port | Politique |
|---|---|---|---|
| ONG-Web | ONG-DB | 3306 | Autorisé |
| ONG-Web | ONG-Files | 445 | Autorisé |
| ONG-Web | ONG-DB | 22 | Autorisé |
| ONG-Web | ONG-Files | 22 | Autorisé |
| ONG-Files | ONG-DB | 3306 | Bloqué |
| ONG-DB | ONG-Files | 445 | Bloqué |

Les groupes ONG-DB-SG et ONG-Files-SG permettent
de restreindre les communications entrantes.

Les tests de blocage MariaDB et Samba ont produit
les délais d'expiration attendus.

## 9. Reprise après extinction

Vérifier les instances et les services avant toute action.

En cas de perte de configuration du bridge externe,
la réparation temporaire utilisée dans notre laboratoire est :

```bash
sudo ip link set br-ex up
sudo ip link set br-int up
sudo ip addr replace 172.24.4.1/24 dev br-ex
```

Cette adresse doit correspondre à la passerelle réelle
du réseau public.

Ne pas relancer stack.sh automatiquement.

La persistance de cette configuration réseau après
redémarrage reste à finaliser.

## 10. Validation et performances

Les mesures CPU, RAM, disque, réseau, latence et
temps de déploiement ont été répétées trois fois.

Les résultats sont disponibles dans 05_Resultats/OpenStack.
Les preuves expérimentales figurent dans 09_Captures_Ecran.

La validation finale des services et de la persistance
des fichiers doit être confirmée par les captures.
