# 🛡️ Home Network Setup & Security Hardening Lab


## 📌 Project Overview
This project demonstrates the design, configuration, and basic security hardening of a simulated home network using Cisco Packet Tracer. 

The lab focuses not only on establishing connectivity between devices, but also on applying foundational security practices from a Security Operations Center (SOC) perspective.

---

## 🧱 Network Topology

The network consists of:

- Cable Splitter
- Cable Modem
- Home Wireless Router
- TV (for connectivity verification)
- Office PC (Wired)
- Bedroom PC (Wired)
- Laptop (Wireless)

---

## ⚙️ Configuration Steps

### 1. Initial Connectivity Setup
- Connected **Cable Modem** and **TV** to the **Cable Splitter** using coaxial cables
- Verified connectivity by turning on the TV

### 2. Router Integration
- Connected the **Home Wireless Router** to the **Cable Modem**

### 3. Wired Device Connections
- Connected:
  - Office PC → Router (Copper Straight-Through Cable)
  - Bedroom PC → Router (Copper Straight-Through Cable)

### 4. IP Addressing (DHCP)
- Accessed router GUI via default gateway
- Enabled **DHCP service**
- Verified automatic IP assignment to connected devices

### 5. Router Configuration via Web Interface
- Logged into router admin panel
- Navigated through configuration settings

### 6. Security Hardening
- Changed default **SSID** (to avoid easy identification)
- Updated **default password** (to prevent unauthorized access)
- Enabled **WPA2-Personal (2.4 GHz)** for secure wireless communication
- Limited maximum connected users to **10 devices**

### 7. Wireless Connectivity
- Connected laptop to the configured wireless network

### 8. Connectivity Testing
- Verified connectivity across all devices by accessing:
  - `skillsforall.srv` via web browser
- Confirmed:
  - Laptop (Wireless) ✅
  - Office PC (Wired) ✅
  - Bedroom PC (Wired) ✅

---

## 🔍 SOC Analyst Perspective

From a security monitoring standpoint, this lab highlights:

- Importance of changing default credentials
- Network exposure risks via default SSID
- Role of WPA2 encryption in protecting wireless traffic
- DHCP visibility for endpoint tracking
- Need for:
  - Logging mechanisms
  - Intrusion Detection Systems (IDS)
  - Network monitoring tools (SIEM)

---

## 🚨 Potential Security Risks Identified

- No firewall rules configured
- No logging or alerting system
- No IDS/IPS in place
- WPA2 is secure but not the latest (WPA3 recommended)

---

## 📊 Key Learnings

- Built and configured a functional home network
- Implemented basic wireless security controls
- Understood DHCP-based network management
- Applied SOC-level thinking to a simple network setup

---

## 🛠️ Tools Used

- Cisco Packet Tracer

---

## 📈 Future Improvements

- Integrate **SIEM (e.g., Splunk)** for log analysis
- Simulate attack scenarios (brute force, DoS)
- Upgrade to **WPA3 security**
- Implement firewall rules and traffic filtering

---


## 👤 Author

**Faraz Kachelo**

---

## 🔗 Connect With Me

- 🔗 LinkedIn: https://linkedin.com/in/faraz-kachelo-b180267a  
- 💻 GitHub: https://github.com/10987325
