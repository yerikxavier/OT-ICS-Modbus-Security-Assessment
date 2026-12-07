# OT-ICS-Modbus-Security-Assessment
Simulated OT/ICS security assessment of Modbus TCP using Kali Linux, Metasploit, and Wireshark, covering enumeration, unauthorized state manipulation, cleartext traffic analysis, and IT/OT remediation.
# OT/ICS Security Assessment: Modbus TCP Enumeration, Exploitation & Traffic Analysis

## Executive Summary
This project demonstrates a simulated security assessment of an Industrial Control System (ICS) environment utilizing the **Modbus TCP** protocol. The objective was to evaluate the security posture of simulated Programmable Logic Controllers (PLCs) managing industrial thermostats, identify vulnerabilities inherent to unauthenticated OT protocols, demonstrate unauthorized state manipulation, and define defense-in-depth remediation strategies aligned with industrial security standards (IEC 62443 / NIST SP 800-82).

> **Disclaimer:** All testing was performed in an isolated, virtualized laboratory environment for educational and defensive research purposes.

---

## Architecture & Lab Environment
The assessment was conducted within an isolated internal network (`192.168.0.0/24`) simulating a segmented Operational Technology (OT) environment:

* **Target ICS Environment:** Ubuntu Linux running **ModbusPal** (Java-based Modbus slave simulator) emulating two industrial thermostats (`192.168.0.201` and `192.168.0.202`) listening on non-standard TCP port `5678`.
  * *Holding Registers (0–2):* Current temperature (`20°C`), minimum threshold (`5°C`), and maximum threshold (`35°C`).
  * *Coils (Address 0):* Boolean actuator controlling the system's On/Off state.
* **Assessment Node:** Kali Linux equipped with **Metasploit Framework** and **Wireshark**.

---

## Methodology & Technical Execution

### 1. Initial Reconnaissance & IP-Based Access Control Analysis
Using Metasploit's `auxiliary/scanner/scada/modbusclient` module, initial enumeration against target `192.168.0.201:5678` resulted in a connection rejection (`Not authorized / Connection failed`). Analysis of the simulator's configuration revealed basic IP whitelisting restricting communication solely to recognized PLC/HMI endpoints.

* `[INSERTAR CAPTURA: Fallo de conexión inicial en Metasploit por IP no autorizada]`

### 2. Network Spoofing & Unauthorized Telemetry Reading (Function Code 0x03)
Because Modbus TCP lacks cryptographic authentication, IP-based access control was bypassed by reconfiguring the assessment node's network interface to impersonate an authorized endpoint (`192.168.0.201`) and updating the local routing table (`ip route add 192.168.0.0/24 dev eth0`).

Once authorized on the subnet, a batch read operation (`ACTION = READ_HOLDING_REGISTERS`, `DATA_ADDRESS = 0`, `NUMBER = 3`) extracted real-time operational parameters from Thermostat-1:
* **Register 0 (Current Temp):** `20`
* **Register 1 (Min Threshold):** `5`
* **Register 2 (Max Threshold):** `35`

* `[INSERTAR CAPTURA: Lectura exitosa de los 3 registros en Metasploit]`

Subsequently, executing `READ_COILS` confirmed the operational status of the actuator (`Coil 0 = 1`).

### 3. Unauthorized Actuator Manipulation (Function Code 0x05)
To assess the impact of unauthorized write access, the assessment node assumed the identity of the second controller (`192.168.0.202`) and executed a state-altering payload (`ACTION = WRITE_COIL`, `DATA_ADDRESS = 0`, `DATA = 1`). 

The command succeeded, remotely toggling the industrial actuator's operational state—a vulnerability class that, in production environments, can lead to physical equipment damage or safety hazards (analogous to historical ICS attacks such as Stuxnet).

* `[INSERTAR CAPTURA: Ejecución de WRITE_COIL y verificación en la interfaz de ModbusPal]`

### 4. Deep Packet Inspection & Protocol Analysis
Network traffic was captured via **Wireshark** (filtered by `modbus`) during payload execution. Inspection immediately following the TCP 3-way handshake revealed:
* **Cleartext Transmission:** All Function Codes (e.g., `Function Code 05: Write Single Coil`), register addresses, and payload values (`0xFF00`) are transmitted completely unencrypted.
* **Lack of Integrity/Authentication:** Any node capable of routing packets on the OT subnet can sniff telemetry or inject valid Modbus frames without credentials.

* `[INSERTAR CAPTURA: Análisis de paquetes Modbus TCP en Wireshark]`

---

## Risk Mitigation & Remediation Architecture
To secure legacy Modbus TCP deployments against lateral movement and unauthorized command injection, the following controls are recommended:

1. **IT/OT Network Segmentation (Purdue Model):** Enforce strict physical and logical isolation between corporate IT networks and OT/ICS zones using industrial next-generation firewalls (NGFW) and dedicated VLANs.
2. **Secure Remote Access:** Eliminate direct internet-facing ICS ports. Require administrators to authenticate via an encrypted **VPN** enforced with **Multi-Factor Authentication (MFA)** and digital certificates, routing traffic exclusively through hardened **Jump Hosts / Bastion Servers**.
3. **Zero-Trust & Protocol Filtering:** Implement Deep Packet Inspection (DPI) on industrial firewalls to restrict Modbus Function Codes (e.g., permitting read-only `0x03` while blocking write codes like `0x05` or `0x06` from unauthorized subnets) and bind MAC-to-IP addresses (Dynamic ARP Inspection) to prevent IP spoofing.

---

## Skills & Tools Demonstrated
* **Protocols & Standards:** Modbus TCP, TCP/IP Routing, OT/ICS Architecture
* **Offensive & Analysis Tools:** Kali Linux, Metasploit Framework (`modbusclient`), Wireshark, Linux Network Stack (`ifconfig`, `ip route`)
