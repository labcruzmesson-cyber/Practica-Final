# Laboratorio L4: Defensa contra Ataques de Capa 2

**Estudiante:** Manuel Alejandro Cruz Messón  
**Matrícula:** 2025-0689  
**Profesor:** Jonathan Rondón  
**Video de demostración en vivo:** [Ver video en YouTube](https://youtu.be/TU_ENLACE_AQUI)

---

## 1. Propósito del Laboratorio

El objetivo de esta práctica es simular un escenario real en el que un atacante conectado a una red de área local (LAN) intenta interceptar tráfico y degradar la disponibilidad de los servicios mediante ataques de capa 2. Para cada vector de ataque demostrado, se implementan y validan las mitigaciones correspondientes en el switch de acceso (`SW1-20250689`) utilizando mecanismos nativos de seguridad de Cisco IOS: **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, **Port-Security** y **Hardening de STP/DTP**.

---

## 2. Diagrama de la Topología

La infraestructura fue desplegada en **PNETLab** con un router Cisco (`R1-20250689`), un switch capa 2 (`SW1-20250689`), un equipo víctima (`PC-Usuario`) y un nodo atacante (`Kali-Atacante`).

AQUI VA FOTO DE: DIAGRAMA DE LA TOPOLOGIA EN PNETLAB CON TU NOMBRE Y MATRICULA VISIBLES

---

## 3. Tabla de Direccionamiento

El esquema de direccionamiento IP está basado en la matrícula **2025-0689** utilizando la subred `10.25.68.0/24` para la VLAN de datos (`VLAN 10`) y la `VLAN 99` como VLAN aislada (*blackhole*) para los puertos sin uso.

| Equipo | Interfaz | Dirección IP / Máscara | Gateway | VLAN / Rol |
| :--- | :--- | :--- | :--- | :--- |
| **R1-20250689** | `Gi0/0` | `10.25.68.1/24` | N/A | VLAN 10 — Gateway y Servidor DHCP legítimo |
| **SW1-20250689** | `SVI VLAN 10` | `10.25.68.2/24` | `10.25.68.1` | Gestión L2 (`Gi0/0` a R1, `Gi0/1` a PC, `Gi0/2` a Kali) |
| **PC-Usuario** | `eth0` | `10.25.68.10/24` (DHCP) | `10.25.68.1` | VLAN 10 — Estación de trabajo víctima |
| **Kali-Atacante** | `eth0` | `10.25.68.50/24` (Estática) | `10.25.68.1` | VLAN 10 — Equipo atacante |

---

## 4. Descripción de lo Implementado y Evidencias

### 4.1. Direccionamiento y Conectividad Base

Se configuraron los hostnames personalizados (`R1-20250689` y `SW1-20250689`), el pool DHCP legítimo en el router (`LAN_20250689`) y las VLANs `10` (`LAN_USUARIOS`) y `99` (`BLACKHOLE_AISLADA`) en el switch. Se verificó conectividad ICMP exitosa entre los hosts y la puerta de enlace.

AQUI VA FOTO DE: CONECTIVIDAD BASE (PING EXITOSO Y ASIGNACION DHCP LEGITIMA EN PC-USUARIO)

---

### 4.2. DHCP Snooping (Mitigación de Servidor DHCP Falso)

* **Ataque demostrado:** Se levantó un servidor DHCP no autorizado desde `Kali-Atacante` (`10.25.68.50`) asignando direcciones en el rango `10.25.68.200–210` y secuestrando la puerta de enlace de `PC-Usuario`.
* **Mitigación implementada:** Se habilitó `ip dhcp snooping` en la `VLAN 10`, se desactivó la inserción de la Opción 82 (`no ip dhcp snooping information option`), se configuró el puerto `Gi0/0` hacia el router como confiable (`ip dhcp snooping trust`) y se aplicó un límite de tasa (`ip dhcp snooping limit rate 15`) en los puertos de acceso `Gi0/1` y `Gi0/2`.

AQUI VA FOTO DE: ATAQUE DHCP ROGUE EXITOSO (PC-USUARIO RECIBIENDO IP FALSA .200 Y GATEWAY .50)

AQUI VA FOTO DE: TABLA DE BINDINGS (show ip dhcp snooping binding) DEMOSTRANDO LA MITIGACION Y ASIGNACION LEGITIMA

---

### 4.3. Dynamic ARP Inspection (Mitigación de ARP Spoofing)

* **Ataque demostrado:** Desde `Kali-Atacante` se ejecutó envenenamiento de caché ARP (*Man-in-the-Middle*) suplantando la dirección MAC del gateway (`10.25.68.1`) ante `PC-Usuario` e interceptando su tráfico ICMP.
* **Mitigación implementada:** Se activó `ip arp inspection vlan 10` validando los paquetes ARP contra la tabla de *DHCP Snooping Binding*. Se declaró únicamente `Gi0/0` como puerto confiable (`ip arp inspection trust`) y se aplicó control de tasa en los puertos de acceso.

AQUI VA FOTO DE: ATAQUE ARP SPOOFING EXITOSO (TABLA ARP ENVENENADA EN PC-USUARIO Y CAPTURA DE TRAFICO EN KALI)

AQUI VA FOTO DE: ESTADISTICAS DE DAI (show ip arp inspection statistics vlan 10) MOSTRANDO PAQUETES DESCARTADOS (DROPPED)

---

### 4.4. Port-Security (Mitigación de MAC Flooding)

* **Ataque demostrado:** Se inundó la tabla CAM del switch desde `Kali-Atacante` generando miles de direcciones MAC aleatorias para degradar el reenvío L2.
* **Mitigación implementada:** Se habilitó `switchport port-security` en el puerto de acceso con un límite estricto de 2 direcciones MAC (`switchport port-security maximum 2`) y acción de bloqueo inmediato (`switchport port-security violation shutdown`).

AQUI VA FOTO DE: ATAQUE MAC FLOODING EXITOSO (show mac address-table count DESBORDADA)

AQUI VA FOTO DE: PUERTO EN ESTADO ERR-DISABLED (show interfaces Gi0/2 status Y show port-security interface Gi0/2)

---

### 4.5. Hardening de STP, Desactivación de DTP y Puertos sin Uso

* **Implementación:**
  * **PortFast y BPDU Guard:** Activados en los puertos de acceso (`Gi0/1 - 2`) para acelerar la convergencia y bloquear cualquier recepción de BPDUs no autorizados.
  * **Root Guard:** Habilitado en el uplink (`Gi0/0`) para proteger la elección del *Root Bridge*.
  * **Desactivación de DTP:** Aplicado `switchport nonegotiate` en todas las interfaces activas y en desuso.
  * **Aislamiento de puertos sin uso:** Los puertos libres (`Gi0/3`) fueron asignados a la `VLAN 99` (`BLACKHOLE_AISLADA`) y apagados administrativamente (`shutdown`).

AQUI VA FOTO DE: CONFIGURACION DE STP, DTP Y PUERTOS APAGADOS EN VLAN 99 (show vlan brief Y show spanning-tree summary)

AQUI VA FOTO DE: BPDU GUARD ACTIVANDOSE Y PUERTO EN ERR-DISABLED (show interfaces status err-disabled Y show spanning-tree interface detail)

---

## 5. Estructura del Repositorio

```text
.
├── README.md
├── configs/
│   ├── R1-20250689.cfg
│   └── SW1-20250689.cfg
└── imagenes/
    └── (capturas de evidencia incrustadas en este documento)
```
