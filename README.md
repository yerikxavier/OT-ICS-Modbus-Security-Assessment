# Evaluación de Seguridad TCP OT/ICS Modbus

![OT Security](https://img.shields.io/badge/Dominio-Seguridad%20OT%20%2F%20ICS-blue)
![Protocol](https://img.shields.io/badge/Protocolo-Modbus%20TCP-orange)
![Tools](https://img.shields.io/badge/Herramientas-Metasploit%20%7C%20Wireshark%20%7C%20ModbusPal-green)

## 📌 Resumen del proyecto

Este repositorio documenta una evaluación controlada de seguridad del protocolo **Modbus TCP** dentro de un entorno simulado de Tecnología Operativa (OT) / Sistemas de Control Industrial (ICS). El objetivo principal es demostrar las vulnerabilidades de seguridad inherentes a los protocolos industriales heredados —específicamente la **falta de autenticación y cifrado nativos**— y evaluar cómo actores no autorizados pueden manipular procesos de capa física mediante registros de retención (*holding registers*) y bobinas (*coils*).

> **Aviso legal:** Esta evaluación se llevó a cabo estrictamente en un entorno de laboratorio virtual aislado con fines educativos y defensivos. No se atacó ningún sistema de producción ni infraestructura crítica real.

---

## 🏗️ Arquitectura y entorno del laboratorio

La simulación consiste en una máquina atacante interactuando con Controladores Lógicos Programables (PLC) simulados / esclavos Modbus a través de una red virtual local (`192.168.0.0/24`).

| Componente | Rol | IP / Puerto | Detalles |
| :--- | :--- | :--- | :--- |
| **Kali Linux** | Atacante / Analista | Subred de laboratorio local | Metasploit Framework y Wireshark |
| **ModbusPal (Objetivo 1)** | PLC / Esclavo simulado | `192.168.0.201:5678` | Registros de retención y bobinas |
| **ModbusPal (Objetivo 2)** | PLC / Esclavo simulado | `192.168.0.202:5678` | Registros de retención y bobinas |

*Nota: En esta simulación de laboratorio se utilizó el puerto no estándar `5678` en lugar del puerto TCP `502` de Modbus por defecto.*

---

## 🛠️ Herramientas y metodología

- **Herramientas ofensivas y de análisis:** Kali Linux, Metasploit Framework (`modbusclient`), Wireshark y pila de red Linux (`ifconfig`, `ip route`).
- **ModbusPal:** Utilizado para simular dispositivos esclavos industriales (PLC), registros de retención y estados de bobina.
- **Metasploit Framework:** Se utilizó el módulo `auxiliary/scanner/scada/modbusclient` para enumerar e inyectar comandos de lectura/escritura no autorizados.
- **Wireshark:** Desplegado para capturar paquetes de red, inspeccionar cabeceras Modbus TCP y verificar la inyección de comandos en texto claro.

### Fases de evaluación

1. **Reconocimiento y enumeración:** Identificación de servicios Modbus TCP activos y mapeo de registros de retención y bobinas accesibles.
2. **Operaciones de lectura/escritura no autorizadas:**
   - Lectura de registros de retención base (valores observados: `20`, `5`, `35`).
   - Ejecución de comandos no autorizados **Write Single Coil** (`Function Code 05`) para alterar estados simulados del dispositivo sin autenticación.
3. **Análisis de tráfico (Wireshark):** Interceptación y análisis de paquetes Modbus TCP para confirmar que todos los comandos, códigos de función y valores de registro viajan en **texto claro**.

### Comandos de ejemplo (Metasploit)

```text
use auxiliary/scanner/scada/modbusclient
set RHOSTS 192.168.0.201
set RPORT 5678
set ACTION READ_HOLDING_REGISTERS
run

set ACTION WRITE_COIL
set DATA_ADDRESS 0
set DATA 1
run
