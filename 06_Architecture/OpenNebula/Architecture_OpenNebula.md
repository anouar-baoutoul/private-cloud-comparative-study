# Architecture OpenNebula – ONG

## Vue d’ensemble

```mermaid
flowchart TD
    PC["Hôte Linux emsi<br/>ens33 : 192.168.97.131/24"]
    ONE["OpenNebula 7.4.1<br/>oned + FireEdge"]
    HV["Host 0 : localhost<br/>KVM / libvirt / QEMU"]

    PC --> ONE --> HV

    subgraph NET["Réseau virtuel OpenNebula"]
        VN["vnet<br/>Driver : fw<br/>Bridge : minonebr<br/>172.16.100.0/24<br/>GW/DNS : 172.16.100.1"]

        VM0["ONG-Web-0<br/>172.16.100.2<br/>1 vCPU · 1 GiB · 512 MiB"]
        VM1["ONG-Web-1<br/>172.16.100.3<br/>1 vCPU · 1 GiB · 512 MiB"]
        VM2["ONG-Web-2<br/>172.16.100.4<br/>1 vCPU · 1 GiB · 512 MiB"]

        VN --> VM0
        VN --> VM1
        VN --> VM2
    end

    subgraph STO["Stockage OpenNebula"]
        DS["Datastores<br/>files · default · system"]
        IMG["Images et modèles<br/>Alpine Linux 3.20<br/>OneKS Appliance"]
        PERSIST["ONG-Data-Persistent<br/>1 GiB · /dev/vdb<br/>ext4 · /mnt/data"]

        DS --> IMG
        DS --> PERSIST
    end

    NAT["Routage / NAT<br/>vers le réseau externe"]

    HV --> VN
    HV --> DS
    PC --> NAT --> VN

    classDef host fill:#334155,color:#fff,stroke:#94a3b8
    classDef cloud fill:#b91c1c,color:#fff,stroke:#ef4444
    classDef network fill:#2563eb,color:#fff,stroke:#60a5fa
    classDef vm fill:#166534,color:#fff,stroke:#4ade80
    classDef storage fill:#92400e,color:#fff,stroke:#f59e0b

    class PC,HV host
    class ONE cloud
    class VN,NAT network
    class VM0,VM1,VM2 vm
    class DS,IMG,PERSIST storage
```

## Composants principaux

| Composant | Configuration |
|---|---|
| Front-end | OpenNebula 7.4.1 |
| Hôte | `localhost` |
| Hyperviseur | KVM / QEMU |
| Gestion | libvirt |
| Réseau | `vnet`, bridge `minonebr` |
| Sous-réseau | `172.16.100.0/24` |
| Passerelle/DNS | `172.16.100.1` |
| Datastores | `files`, `default`, `system` |
