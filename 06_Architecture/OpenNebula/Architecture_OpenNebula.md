\# Architecture OpenNebula – ONG



\## 1. Vue d’ensemble



L’environnement OpenNebula est déployé sur un hôte Linux nommé `emsi`.  

La virtualisation utilise KVM/QEMU avec libvirt. OpenNebula assure la gestion des hôtes, des images, des réseaux virtuels, des modèles et des machines virtuelles.



```mermaid

flowchart TB

&#x20;   PC\["Hôte Linux emsi<br/>ens33 : 192.168.97.131/24"]



&#x20;   ONE\["OpenNebula 7.4.1<br/>oned + FireEdge"]

&#x20;   HOST\["Host 0 : localhost<br/>KVM / libvirt / QEMU"]



&#x20;   DS\["Datastores<br/>files · default · system"]

&#x20;   IMG\["Images et modèles<br/>Alpine Linux 3.20<br/>OneKS Appliance"]



&#x20;   NAT\["Routage / NAT<br/>vers le réseau externe"]

&#x20;   VNET\["Réseau virtuel vnet<br/>driver fw<br/>bridge minonebr<br/>172.16.100.0/24<br/>gateway/DNS : 172.16.100.1"]



&#x20;   VM0\["ONG-Web-0<br/>172.16.100.2<br/>1 vCPU · 1 GiB"]

&#x20;   VM1\["ONG-Web-1<br/>172.16.100.3<br/>1 vCPU · 1 GiB"]

&#x20;   VM2\["ONG-Web-2<br/>172.16.100.4<br/>1 vCPU · 1 GiB"]



&#x20;   PERSIST\["ONG-Data-Persistent<br/>1 GiB · /dev/vdb<br/>ext4 · /mnt/data"]



&#x20;   PC --> ONE

&#x20;   ONE --> HOST

&#x20;   HOST --> DS

&#x20;   DS --> IMG

&#x20;   PC --> NAT

&#x20;   NAT --> VNET

&#x20;   HOST --> VNET

&#x20;   VNET --> VM0

&#x20;   VNET --> VM1

&#x20;   VNET --> VM2

&#x20;   DS --> PERSIST

```



\## 2. Composants principaux



| Composant | Configuration |

|---|---|

| Front-end OpenNebula | OpenNebula 7.4.1 |

| Hôte de virtualisation | `localhost` |

| Hyperviseur | KVM/QEMU |

| Gestion des machines | libvirt |

| Réseau virtuel | `vnet` |

| Bridge Linux | `minonebr` |

| Sous-réseau | `172.16.100.0/24` |

| Passerelle et DNS | `172.16.100.1` |

| Datastores | `files`, `default`, `system` |



\## 3. Machines virtuelles



Trois machines virtuelles ont été déployées à partir du modèle Alpine Linux 3.20 :



| VM | Adresse IP | CPU | Mémoire | Disque |

|---|---|---:|---:|---:|

| ONG-Web-0 | 172.16.100.2 | 1 vCPU | 1 GiB | 512 MiB |

| ONG-Web-1 | 172.16.100.3 | 1 vCPU | 1 GiB | 512 MiB |

| ONG-Web-2 | 172.16.100.4 | 1 vCPU | 1 GiB | 512 MiB |



Les trois machines sont hébergées sur `localhost` et exécutées avec QEMU/KVM.



\## 4. Stockage



Les images suivantes sont disponibles dans OpenNebula :



\- Alpine Linux 3.20 : 512 MiB ;

\- OneKS Appliance : 4 GiB.



Un volume persistant `ONG-Data-Persistent` est utilisé avec :



\- taille : 1 GiB ;

\- périphérique : `/dev/vdb` ;

\- système de fichiers : ext4 ;

\- point de montage : `/mnt/data`.



\## 5. Réseau et connectivité



Le réseau virtuel `vnet` est attaché au bridge Linux `minonebr`.  

Les machines virtuelles communiquent entre elles sur le réseau privé `172.16.100.0/24`.



Le routage et le NAT configurés sur l’hôte permettent également aux machines virtuelles d’accéder au réseau externe.



\## 6. Limites de l’architecture



\- un seul hôte OpenNebula est utilisé ;

\- aucune haute disponibilité n’est configurée ;

\- la migration entre plusieurs hôtes n’a pas été testée ;

\- les performances présentées correspondent à l’environnement de laboratoire utilisé.

