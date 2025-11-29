# CCNA Multi-VLAN Network Lab

A complete CCNA-level project implemented in Cisco Packet Tracer demonstrating VLANs, trunking, inter-VLAN routing, static routing, and STP root bridge configuration.

---

## 🚀 Project Overview

This project simulates a small enterprise network consisting of:

- 3 Layer 2 switches (SW1, SW2, SW3)
- 2 Routers (R1 for inter-VLAN routing, R2 for WAN/remote network)
- 6 end hosts across 3 VLANs

The primary goal is to strengthen CCNA foundations through hands-on practice:

- VLAN creation
- Trunk configuration (802.1Q)
- Router-on-a-stick inter-VLAN routing
- Static routing between routers
- STP root bridge selection
- End-to-end connectivity testing

---

## 🖥️ Topology Diagram

_(See `screenshots/01-topology-diagram.png`)_

Topology includes:

- VLAN 10: Engineering
- VLAN 20: HR
- VLAN 30: Management
- WAN link connecting R1 and R2
- Remote network simulated via loopback on R2

---

## 🧰 Technologies & Features

### ✔ VLANs

- VLAN 10 (Engineering)
- VLAN 20 (HR)
- VLAN 30 (Management)

### ✔ Trunking

- 802.1Q trunk links between switches
- Trunk link between SW1 and R1 (router-on-a-stick)

### ✔ Inter-VLAN Routing

- R1 subinterfaces:
  - `g0/0.10` – 192.168.10.1/24
  - `g0/0.20` – 192.168.20.1/24
  - `g0/0.30` – 192.168.30.1/24

### ✔ Static Routing

- Between R1 and R2 over `10.0.0.0/30` WAN link
- Loopback network `172.16.0.0/24` on R2

### ✔ STP

- SW1 configured as the STP root bridge for all VLANs

---

## 🧪 Testing & Validation

Successful tests include:

- Ping within the same VLAN
- Ping between VLANs (inter-VLAN routing)
- Ping remote network (R2 loopback)
- Trunk operation (`show interfaces trunk`)
- VLAN status (`show vlan brief`)
- STP root bridge (`show spanning-tree`)

Screenshots available in `/screenshots`.

---

## 🎯 Learning Outcomes

- Understanding enterprise switching fundamentals
- Mastery of VLAN design and segmentation
- Practical experience with trunking and subinterfaces
- Routing and WAN connectivity basics
- Troubleshooting using Cisco IOS commands

---

## 📜 Author

Malik Shahzad — Electrical (Telecommunications) Engineer
