\# Enterprise Home Lab Setup \& Hardening Report

\*\*Author:\*\* Musie  

\*\*Date:\*\* December 2026  

\*\*Project Goal:\*\* Build, segment, and harden an enterprise-grade infrastructure.



\---



\## 1. Physical Topology \& Hardware

This portfolio project details the installation of a secure enterprise network. The architecture utilizes hardware-level routing, virtualized services, and edge firewall protections.



\### Physical Inventory

\*   \*\*Edge Firewall:\*\* StormShield SN210

\*   \*\*Core Router:\*\* Cisco 2811

\*   \*\*Access Switch:\*\* Cisco Catalyst 3560 Series PoE-48

\*   \*\*Hypervisor Server:\*\* HPE Server with Proxmox VE

\*   \*\*Wireless Access Point:\*\* Ruckus R610 AP

\*   \*\*Cabling:\*\* RJ45 Cat 6 Cables

\*   \*\*Admin Access:\*\* 3 Physical PCs



\---



\## 2. Logical Network Segmentation (VLANs)

The network is split into distinct virtual local area networks to limit exposure and contain threats.



| VLAN ID | Subnet | Gateway | Description |

| :--- | :--- | :--- | :--- |

| \*\*VLAN 10\*\* | 192.168.10.0/24 | 192.168.10.1 | Management (Hosts, AP, Cisco CLI) |

| \*\*VLAN 20\*\* | 192.168.20.0/24 | 192.168.20.1 | Production Servers (Web, Windows, Storage) |

| \*\*VLAN 30\*\* | 192.168.30.0/24 | 192.168.30.1 | Pen Testing Sandboxed Zone (Kali Linux) |

| \*\*VLAN 40\*\* | 192.168.40.0/24 | 192.168.40.1 | Wireless Users (Ruckus AP Clients) |

| \*\*VLAN 999\*\*| None | None | Blackhole Zone (Disabled unused ports) |



\---



\## 3. Switch \& Router Configuration



\### Phase A: Switch Configuration (Cisco 3560)

These commands define virtual networks on the switch and create the trunk uplink:

```text

enable

configure terminal



vlan 10

&#x20;name Management

exit

vlan 20

&#x20;name Servers

exit

vlan 30

&#x20;name Kali\_PenTest

exit

vlan 40

&#x20;name WiFi\_Clients

exit

vlan 999

&#x20;name Blackhole\_Unused

exit



interface fastethernet 0/1

&#x20;switchport mode access

&#x20;switchport access vlan 10

&#x20;exit



interface gigabitethernet 0/1

&#x20;switchport trunk encapsulation dot1q

&#x20;switchport mode trunk

&#x20;exit

```



\### Phase B: Router-on-a-Stick (Cisco 2811)

These commands build logical gateways and dynamic IP addressing pools:

```text

interface fastethernet 0/0

&#x20;no ip address

&#x20;no shutdown

&#x20;exit



interface fastethernet 0/0.10

&#x20;encapsulation dot1Q 10

&#x20;ip address 192.168.10.1 255.255.255.0

&#x20;exit



interface fastethernet 0/0.20

&#x20;encapsulation dot1Q 20

&#x20;ip address 192.168.20.1 255.255.255.0

&#x20;exit



interface fastethernet 0/0.30

&#x20;encapsulation dot1Q 30

&#x20;ip address 192.168.30.1 255.255.255.0

&#x20;exit



interface fastethernet 0/0.40

&#x20;encapsulation dot1Q 40

&#x20;ip address 192.168.40.1 255.255.255.0

&#x20;exit



ip dhcp excluded-address 192.168.10.1 192.168.10.10

ip dhcp pool VLAN10\_MGMT

&#x20;network 192.168.10.0 255.255.255.0

&#x20;default-router 192.168.10.1

&#x20;dns-server 8.8.8.8

&#x20;exit

```



\---



\## 4. Edge Security \& Gateway (StormShield SN210)

We configure static routing and network address translation to secure the boundary.



```text

CONFIG NETWORK INTERFACE UPDATE name=out addressby=dhcp state=on

CONFIG NETWORK INTERFACE UPDATE name=in ip=192.168.1.1 mask=255.255.255.0 state=on

CONFIG NETWORK INTERFACE ACTIVATE



CONFIG NETWORK ROUTE ADD State=1 Remote=192.168.0.0/16 Interface=in Gateway=192.168.1.2

CONFIG NETWORK ROUTE ACTIVATE



CONFIG FILTER RULE INSERT index=1 type=nat state=on action=nat srctarget=192.168.0.0/16 dsttarget=any natasq=out position=1

CONFIG FILTER ACTIVATE

```



\---



\## 5. Hypervisor (Proxmox VE) \& VM Networking

We enable the Proxmox bridge to securely parse VLAN tags directly to virtual workloads.



\### Host Network file (`/etc/network/interfaces`):

```text

auto vmbr0

iface vmbr0 inet manual

&#x20;       bridge-ports eno1

&#x20;       bridge-stp off

&#x20;       bridge-fd 0

&#x20;       bridge-vlan-aware yes

&#x20;       bridge-vids 2-4094

```



\### Applying VM Tags:

```bash

\# Tag Production Windows Server VM

qm set 100 --net0 virtio,bridge=vmbr0,tag=20



\# Tag Kali Linux PenTesting VM

qm set 103 --net0 virtio,bridge=vmbr0,tag=30

```



\---



\## 6. Security Hardening Measures



\### Switch Port Security \& Spoofing Prevention

We shut down all unused switch interfaces and lock dynamic ARP bindings.

```text

interface range fastethernet 0/2 - 47

&#x20;switchport mode access

&#x20;switchport access vlan 999

&#x20;shutdown

&#x20;exit



ip dhcp snooping

ip dhcp snooping vlan 10,20,30,40



interface gigabitethernet 0/1

&#x20;ip dhcp snooping trust

&#x20;ip arp inspection trust

&#x20;exit



ip arp inspection vlan 10,20,30,40

```



\### Secure SSH \& Console Access

Enforce credential updates and disable plaintext communication protocols.

```text

\# Cisco IOS SSH Setup

ip domain-name homelab.local

crypto key generate rsa modulus 2048

ip ssh version 2

username admin privilege 15 secret StrongAdminPassword123!

enable secret StrongEnablePassword123!



\# Disable Proxmox Password Logins (/etc/ssh/sshd\_config)

PasswordAuthentication no

PermitRootLogin prohibit-password

```



\### NFS Storage Hardening

Configure the file system to downgrade client root actions using squash configurations.

```text

\# /etc/exports

/mnt/shared\_storage 192.168.20.0/24(rw,sync,root\_squash,no\_all\_squash)

```



\## 7. Device Access \& Password Configurations



We configure strong administrative passwords across all physical and virtual assets to secure access.



\### A. Cisco Switch \& Router (Cisco IOS)

Secure privileged execution, physical console access, and remote SSH lines:

```text

enable

configure terminal



\# 1. Privileged Mode Password

enable secret MyStrongSecretPass123!



\# 2. Console Port Password

line console 0

&#x20;password MyConsolePass123!

&#x20;login

exit



\# 3. Remote VTY Lines Password

line vty 0 15

&#x20;password MyVirtualPass123!

&#x20;login local

exit

```



\### B. Stormshield SN210 Firewall

Change the default factory administrative account password:

```text

CONFIG ADMIN PASSWORD admin password=MyNewFirewallPass123!

CONFIG ADMIN ACTIVATE

```



\### C. Proxmox VE Host (HPE Server)

Secure the hypervisor root system account:

```bash

passwd root

```



\### D. Ruckus R610 Access Point

Override default wireless controller credentials:

```text

enable

config

system admin-name NewAdminName

system admin-password MyStrongWifiAdmin123!

end

```



\### E. Linux Virtual Machines (Ubuntu Web \& Storage)

Update the active local user and administrative root passwords:

```bash

\# Update current active user

passwd



\# Update root account

sudo passwd root

```



\### F. Windows Server VM

Reset the built-in local administrator credentials using Command Prompt:

```cmd

net user Administrator MyStrongWindowsPass123!

```

