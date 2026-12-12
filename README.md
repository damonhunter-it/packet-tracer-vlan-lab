# 🌐 Small Office Network Lab: VLANs, Router-on-a-Stick, DHCP & SSH Hardening (Cisco Packet Tracer)

A small-office network built and tested in **Cisco Packet Tracer 9.0.1**: two VLANs (staff and guest Wi-Fi), inter-VLAN routing on a single router port, router-based DHCP, and a hardened SSH-only management plane.

> **Goal:** practice the core Network+ / CCNA skills behind a typical small-business network, on the path to a SOC / blue-team role.

---

## 🗺️ Topology

![topology](Screenshots/01-topology.png)

| Device | Model | Role |
|---|---|---|
| **R1** | Cisco 2901 router | Inter-VLAN routing (router-on-a-stick), DHCP server, SSH management |
| **Switch0** | Cisco 2960-24TT | Access ports for both VLANs, 802.1Q trunk to R1 |
| **Server0** | Server-PT | Static `192.168.1.5`, the DNS server handed out by DHCP |
| **PC0–PC3** | PC-PT | Staff workstations (VLAN 10) |
| **Printer0** | Printer-PT | Static `192.168.1.6` |
| **Access Point0** | AccessPoint-PT | Guest Wi-Fi, connected to a VLAN 20 port |
| **Laptop0** | Laptop-PT | Wireless guest client |

---

## 📋 Addressing Plan

| VLAN | Name | Subnet | Gateway | DHCP Range | Switch Ports |
|---|---|---|---|---|---|
| **10** | STAFF | `192.168.1.0/24` | `192.168.1.1` | `.10–.254` | Fa0/1–Fa0/6 |
| **20** | GUEST | `192.168.20.0/24` | `192.168.20.1` | `.10–.254` | Fa0/7 (access point) |

**Static / reserved addresses** (`.1–.9` are excluded from DHCP in both VLANs):

| Device | IP |
|---|---|
| R1 (VLAN 10 gateway) | `192.168.1.1` |
| PC0 (admin workstation) | `192.168.1.2` |
| Server0 (DNS) | `192.168.1.5` |
| Printer0 | `192.168.1.6` |
| R1 (VLAN 20 gateway) | `192.168.20.1` |

> Servers, printers, and gateways get **fixed addresses** so users, print queues, and ACLs can rely on them. That's why the DHCP pools exclude `.1–.9`.

---

## 🔧 1. Router (R1): Router-on-a-Stick, DHCP & Hardening

### Router-on-a-stick
One physical port (`G0/0`) carries both VLANs using **802.1Q subinterfaces**:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

### DHCP (one pool per VLAN)
```
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
!
ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.1.5
ip dhcp pool GUEST
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.1.5
```

### 🔐 Management-plane hardening
```
enable secret ...
username admin secret ...
ip domain-name lab.local
ip ssh version 2
!
ip access-list standard MGMT-ONLY
 permit host 192.168.1.2
 deny any
!
line vty 0 4
 access-class MGMT-ONLY in
 login local
 transport input ssh
```

| Control | What it does |
|---|---|
| `enable secret` / `username ... secret` | Passwords stored as hashes, not plain text |
| `ip ssh version 2` + `transport input ssh` | **SSH only**, so Telnet (clear text) is blocked |
| `login local` | Remote logins use a local user account |
| `access-class MGMT-ONLY in` | Only the admin workstation (`192.168.1.2`) can even reach the login prompt |
| `G0/1 shutdown` | Unused interface disabled |

![router-config-1](Screenshots/02a-router-config.png)
![router-config-2](Screenshots/02b-router-config.png)
![router-config-3](Screenshots/02c-router-config.png)

### Verification: `show ip interface brief`
Both subinterfaces are **up/up** with their gateway addresses:

![router-interfaces](Screenshots/03-router-interfaces.png)

---

## 🔀 2. Switch: VLANs & Trunk

```
interface range FastEthernet0/1 - 6
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/7
 switchport mode access
 switchport access vlan 20
```

`Gig0/1` (uplink to R1) is an **802.1Q trunk** carrying VLANs 1, 10, and 20.

![switch-config-1](Screenshots/04a-switch-config.png)
![switch-config-2](Screenshots/04b-switch-config.png)
![switch-config-3](Screenshots/04c-switch-config.png)

### Verification
**`show vlan brief`**: STAFF on Fa0/1–6, GUEST on Fa0/7:

![switch-vlans](Screenshots/04-switch-vlans.png)

**`show interfaces trunk`**: Gig0/1 trunking with VLANs 10 and 20 active and forwarding:

![switch-trunk](Screenshots/04-switch-trunk.png)

---

## 🖥️ 3. End Devices

**Server0**: static `192.168.1.5`, the DNS server that DHCP hands out to both VLANs:

![server-ip](Screenshots/05a-server-ip.png)

**PC0**: `192.168.1.2`, gateway `192.168.1.1`, DNS `192.168.1.5`:

![pc-ipconfig](Screenshots/06-pc-ipconfig.png)

**Printer0**: static `192.168.1.6`:

![printer-ip](Screenshots/07c-printer-ip.png)

---

## 🧪 4. Connectivity Testing

| Test | From | To | Result |
|---|---|---|---|
| Default gateway | PC0 | `192.168.1.1` | ✅ Reply |
| Self / local host | PC0 | `192.168.1.2` | ✅ Reply |
| **Inter-VLAN routing** | PC0 (VLAN 10) | `192.168.20.1` (VLAN 20 gateway) | ✅ Reply |
| Printer | PC0 | `192.168.1.6` | ✅ Reply |
| Wireless DHCP | Laptop0 | Received `192.168.20.10`, gateway `.20.1` | ✅ |
| Guest gateway | Laptop0 | `192.168.20.1` | ✅ Reply |
| Guest → staff network | Laptop0 | `192.168.1.1` | ✅ Reply (see Findings) |

![ping-tests-1](Screenshots/07a-ping-tests.png)
![ping-tests-2](Screenshots/07b-ping-tests.png)

*The failed ping in these shots is a typo (`192.169.20.1` instead of `192.168.20.1`). R1 replied "Destination host unreachable" because it has no route to `192.169.x.x`. The corrected ping succeeded.*

![ping-printer](Screenshots/07d-ping-printer.png)

### 📡 Wireless guest client
Laptop0 joined the access point and got its address from the **GUEST** DHCP pool:

![laptop-wireless-1](Screenshots/08a-laptop-wireless.png)
![laptop-wireless-2](Screenshots/08b-laptop-wireless.png)

### ✉️ Simulation mode
Following a ping from PC0 (VLAN 10) to the wireless laptop (VLAN 20). The packet goes **up the trunk to R1**, is routed between subinterfaces, comes **back down the trunk**, and goes out to the access point:

![simulation-1](Screenshots/09a-simulation.png)
![simulation-2](Screenshots/09b-simulation.png)

---

## 🛡️ Findings & Hardening Opportunities

Reviewing my own configs the way an auditor would:

| Finding | Risk | Fix |
|---|---|---|
| **Guest VLAN can reach the staff network** (Laptop0 → `192.168.1.1` replied) | Guest Wi-Fi users could reach internal devices | Extended ACL on `G0/0.20` denying `192.168.20.0/24` → `192.168.1.0/24` (allow DNS to `.5` if needed) |
| Unused switch ports (Fa0/8–24, Gig0/2) are **enabled and in VLAN 1** | Anyone can plug in and land on the network | `shutdown` unused ports, move them to an unused "parking" VLAN |
| **Native VLAN 1** on the trunk | VLAN-hopping risk | Change the native VLAN to an unused VLAN on both ends |
| No **port security** on access ports | MAC flooding / rogue devices | `switchport port-security` with a max MAC count |
| Switch has **default hostname** and no management settings | Harder to identify in logs/inventory | Set a hostname, banner, and SSH-only management like R1 |
| `enable secret 5` (MD5) | MD5 hashes are crackable offline | Use `algorithm-type scrypt` (type 9) on real IOS |

---

## 🧠 Key Concepts Practiced

- **VLANs** and **802.1Q trunking**
- **Router-on-a-stick** inter-VLAN routing with subinterfaces
- **DHCP** pools, excluded ranges, and static addressing for infrastructure
- **SSH-only** remote management with a **standard ACL** on the VTY lines
- **Wireless** client connectivity on a separate guest VLAN
- Verifying with `show running-config`, `show ip interface brief`, `show vlan brief`, `show interfaces trunk`, `ipconfig`, `ping`, and **Simulation mode**

---

## 🔜 Next Steps

- [ ] Isolate the guest VLAN with an extended ACL
- [ ] Shut down and park unused switch ports, change the native VLAN
- [ ] Add port security on access ports
- [ ] Add a second switch and practice STP / EtherChannel (also planned on real Cisco 2960 hardware in my home lab)
