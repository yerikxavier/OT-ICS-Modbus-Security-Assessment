# OT/ICS Modbus TCP Security Assessment

![OT Security](https://img.shields.io/badge/Domain-OT%20%2F%20ICS%20Security-blue)
![Protocol](https://img.shields.io/badge/Protocol-Modbus%20TCP-orange)
![Tools](https://img.shields.io/badge/Tools-Metasploit%20%7C%20Wireshark%20%7C%20ModbusPal-green)

## 📌 Project Overview

This repository documents a controlled security assessment of the **Modbus TCP** protocol within a simulated Operational Technology (OT) / Industrial Control Systems (ICS) environment. The primary objective is to demonstrate the inherent security vulnerabilities of legacy industrial protocols—specifically the **lack of native authentication and encryption**—and evaluate how unauthorized actors can manipulate physical-layer processes via holding registers and coils.

> **Disclaimer:** This assessment was conducted strictly in an isolated virtual lab environment for educational and defensive portfolio purposes. No production systems or real-world critical infrastructure were targeted.

---

## 🏗️ Lab Architecture & Environment

The simulation consists of an attacker machine interacting with simulated Programmable Logic Controllers (PLCs) / Modbus slaves over a local virtual network (`192.168.0.0/24`).

| Component | Role | IP / Port | Details |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | Attacker / Analyst | Local Lab Subnet | Metasploit Framework & Wireshark |
| **ModbusPal (Target 1)** | Simulated PLC / Slave | `192.168.0.201:5678` | Holding Registers & Coils |
| **ModbusPal (Target 2)** | Simulated PLC / Slave | `192.168.0.202:5678` | Holding Registers & Coils |

*Note: Non-standard port `5678` was used in this lab simulation instead of the default Modbus TCP port `502`.*

---

## 🛠️ Tools & Methodology

* **ModbusPal:** Used to simulate industrial slave devices (PLCs), holding registers, and coil states.
* **Metasploit Framework:** Utilized the `auxiliary/scanner/scada/modbusclient` module to enumerate and inject unauthorized read/write commands.
* **Wireshark:** Deployed to capture network packets, inspect Modbus TCP headers, and verify cleartext command injection.

### Assessment Phases

1. **Reconnaissance & Enumeration:** Identified active Modbus TCP services and mapped accessible holding registers and coils.
2. **Unauthorized Read/Write Operations:**
   * Read baseline **Holding Registers** (observed values: `20`, `5`, `35`).
   * Executed unauthorized **Write Single Coil** (`Function Code 05`) commands to alter simulated device states without authentication.
3. **Traffic Analysis (Wireshark):** Intercepted and analyzed the Modbus TCP packets to confirm that all commands, function codes, and register values travel in **cleartext**.

### Sample Commands (Metasploit)

```text
use auxiliary/scanner/scada/modbusclient
set RHOSTS 192.168.0.201
set RPORT 5678
set ACTION READ_HOLDING_REGISTERS
run

set ACTION WRITE_COIL
set DATA_ADDRESS 0
set DATA 1
runure
* **Offensive & Analysis Tools:** Kali Linux, Metasploit Framework (`modbusclient`), Wireshark, Linux Network Stack (`ifconfig`, `ip route`)
