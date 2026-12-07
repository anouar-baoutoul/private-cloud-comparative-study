# Guide d'installation OpenStack

## 1. Présentation

Projet : Étude comparative des clouds privés
Auteur : Anouar Baoutoul
Établissement : EMSI Marrakech - 4IIR

L'objectif est de déployer un cloud privé open source
pour une organisation non gouvernementale fictive.

## 2. Environnement matériel

- Processeur : Intel Core i5-13600KF
- RAM physique : 32 Go
- Système hôte : Windows 11
- Hyperviseur : VMware Workstation

## 3. Machine virtuelle OpenStack

- Nom : OpenStack-EMSI
- Système : Ubuntu Server 24.04 LTS
- Processeur : 4 vCPU
- Mémoire : 12 Go
- Disque : 100 Go
- Réseau : NAT
- Adresse IP : 192.168.97.129

## 4. Installation DevStack

L'installation a été réalisée avec la branche stable/2026.1.

Préparation du système :

```bash
sudo apt update
sudo apt install -y git
```

Création de l'utilisateur stack avec les permissions sudo
nécessaires à DevStack.

Clonage du dépôt officiel depuis le compte stack :

```bash
cd /opt/stack
git clone -b stable/2026.1 https://opendev.org/openstack/devstack
cd devstack
```

## 5. Configuration local.conf

Exemple de configuration sans informations confidentielles :

```ini
[[local|localrc]]
HOST_IP=192.168.97.129
LIBVIRT_TYPE=qemu
ADMIN_PASSWORD=REMPLACER
DATABASE_PASSWORD=REMPLACER
RABBIT_PASSWORD=REMPLACER
SERVICE_PASSWORD=REMPLACER
LOGFILE=/opt/stack/logs/stack.sh.log
```

Les mots de passe réels ne sont pas publiés.

Pour une nouvelle installation uniquement :

```bash
chmod 600 local.conf
./stack.sh
```

## 6. Services OpenStack

| Service | Fonction |
|---|---|
| Nova | Gestion des instances |
| Neutron | Gestion des réseaux |
| Glance | Gestion des images |
| Keystone | Authentification |
| Horizon | Interface graphique |
| Cinder | Stockage bloc persistant |
| OVN | Virtualisation réseau |

## 7. Validation

```bash
source openrc admin ONG
openstack compute service list
openstack network agent list
openstack volume service list
openstack server list
openstack image list
openstack volume list
```

Dashboard : http://192.168.97.129/dashboard

## 8. Difficultés rencontrées

- Accélération KVM indisponible dans notre environnement.
- Utilisation de QEMU en mode émulation.
- Difficultés de téléchargement APT dans les instances.
- Utilisation temporaire d'un tunnel SSH SOCKS.
- Perte de la configuration IP du bridge br-ex après extinction.

## 9. Limites

DevStack est utilisé dans un environnement pédagogique.
Il ne constitue pas une architecture de production
hautement disponible.

## 10. Documentation officielle

- https://docs.openstack.org/devstack/2026.1/
- https://docs.openstack.org/devstack/2026.1/configuration.html
- https://docs.openstack.org/devstack/latest/networking.html
