# Architecture OpenStack - ONG

```mermaid
flowchart TD
    A[PC Windows 11] --> B[VMware Workstation]
    B --> C[Ubuntu Server 24.04]
    C --> D[OpenStack 2026.1 - DevStack]

    D --> H[Horizon et Keystone]
    D --> N[Nova - QEMU]
    D --> G[Glance]
    D --> R[Neutron - OVN]
    D --> S[Cinder - LVM]

    R --> P[ONG-Router]
    P --> L[ONG-Network 10.10.10.0/24]

    L --> W[ONG-Web - Nginx - 10.10.10.111]
    L --> DB[ONG-DB - MariaDB - 10.10.10.71]
    L --> F[ONG-Files - Samba - 10.10.10.195]

    W -->|TCP 3306| DB
    W -->|TCP 445| F

    S --> V[ONG-Storage 10 Gio]
    V --> F

    E[IP flottante 172.24.4.59] --> W

    classDef cloud fill:#b91c1c,color:#fff
    classDef server fill:#166534,color:#fff
    classDef network fill:#2563eb,color:#fff

    class D cloud
    class W,DB,F server
    class R,P,L network
```
