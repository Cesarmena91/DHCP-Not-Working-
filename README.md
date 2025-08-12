# DHCP-Not-Working-
LAb with client in VLAN 20 unable to receive IP address via DCHP

# 🛠️ Scenario 1 – DHCP Not Working in VLAN 20 (Troubleshooting Case Study)

## 📌 Overview
In this lab, I simulated a centralized DHCP setup serving multiple VLANs via a router-on-a-stick configuration.  
VLAN 10 clients were receiving IP addresses normally, but VLAN 20 clients could not obtain an IP lease from the DHCP server.

---

## 🖥️ Topology
- **Router:** R1 (Router-on-a-stick)
- **Switch:** SW1 (VLAN 10 & VLAN 20)
- **DHCP Server:** Located in VLAN 10 (192.168.10.0/24)
- **PC1:** VLAN 10 client (working)
- **PC2:** VLAN 20 client (not working)

![Topology Diagram](./images/topology.png)

---

## 🛑 Problem Statement
> *PC2 in VLAN 20 cannot receive an IP address via DHCP. PC1 in VLAN 10 is working as expected.*

---

## 🔍 Troubleshooting Steps

### 1. Verify IP Configuration on PC2
```plaintext
PC> ipconfig /renew
DHCP request timed out.
Confirmed no IP assigned.

2. Check Router Subinterface Config
bash
Copiar
Editar
R1# show running-config
G0/0.10 → Correct: encapsulation dot1Q 10, IP 192.168.10.1/24

G0/0.20 → Correct encapsulation, IP 192.168.20.1/24

3. Verify DHCP Relay Configuration
bash
Copiar
Editar
R1# show running-config | include helper
No ip helper-address present on VLAN 20 subinterface.

4. Test VLAN Trunking
Confirmed trunk between switch and router is up and passing VLANs.

✅ Root Cause
Missing ip helper-address on the VLAN 20 subinterface.
Without this command, DHCP requests from VLAN 20 were not being forwarded to the DHCP server in VLAN 10.

🔧 Resolution
Added the DHCP relay configuration on the VLAN 20 subinterface:

bash
Copiar
Editar
R1(config)# interface g0/0.20
R1(config-subif)# ip helper-address 192.168.10.2
(192.168.10.2 = DHCP Server IP)

🔄 Verification
plaintext
Copiar
Editar
PC2> ipconfig /renew
IP Address: 192.168.20.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.20.1
Ping from PC2 → DHCP Server: Success
Ping from PC2 → PC1: Success

📚 Lessons Learned
Always check for ip helper-address when troubleshooting centralized DHCP across VLANs.

Document relay addresses for all VLAN subinterfaces in the network diagram/config backup.

📂 Files in This Lab
Scenario1_Initial.pkt – Broken configuration

Scenario1_Fixed.pkt – Working configuration

/images/topology.png – Network diagram
