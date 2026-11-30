# Laboratorio L4: Defensa contra Ataques de Capa 2

**Estudiante:** Manuel Alejandro Cruz Messón  
**Matrícula:** 2025-0689  
**Profesor:** Jonathan Rondón  
**Video de demostración en vivo:** https://youtu.be/HZZTPb_zxEE

---

## 1. Propósito del Laboratorio

El objetivo de esta práctica es simular un escenario real en el que un atacante conectado a una red de área local (LAN) intenta interceptar tráfico y degradar la disponibilidad de los servicios mediante ataques de capa 2. Para cada vector de ataque demostrado, se implementan y validan las mitigaciones correspondientes en el switch de acceso (`SW1-20250689`) utilizando mecanismos nativos de seguridad de Cisco IOS: **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, **Port-Security** y **Hardening de STP/DTP**.

---

## 2. Diagrama de la Topología

La infraestructura fue desplegada en **PNETLab** con un router Cisco (`R1-20250689`), un switch capa 2 (`SW1-20250689`), un equipo víctima (`PC-Usuario`) y un nodo atacante (`Kali-Atacante`).

![TOPOLOGIA](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/TOPOLOGIA.png)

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

![DHCLIENT](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/DHCLIENT.png)
![DHCLIENT](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/DHCBINDING.png)

---

### 4.2. DHCP Snooping (Mitigación de Servidor DHCP Falso)

* **Ataque demostrado:** Se levantó un servidor DHCP no autorizado desde `Kali-Atacante` (`10.25.68.50`) asignando direcciones en el rango `10.25.68.200–210` y secuestrando la puerta de enlace de `PC-Usuario`.

**ROUGE SERVER:**

![ROUGE](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ROGUESERVER.png)

**ENVENENAMIENTO:**

![ENVENENAMIENTO](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/DHCLIENT-ENVENENADO.png)

**DESCUBRIMIENTO:**

![ACK](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/DISCOVER-OFFER-RE-ACK.png)

* **Mitigación implementada:** Se habilitó `ip dhcp snooping` en la `VLAN 10`, se desactivó la inserción de la Opción 82 (`no ip dhcp snooping information option`), se configuró el puerto `Gi0/0` hacia el router como confiable (`ip dhcp snooping trust`) y se aplicó un límite de tasa (`ip dhcp snooping limit rate 15`) en los puertos de acceso `Gi0/1` y `Gi0/2`.

![MITI](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/DHCPSNOOPING-MITIGACION.png)

---

### 4.3. Dynamic ARP Inspection (Mitigación de ARP Spoofing)

* **Ataque demostrado:** Desde `Kali-Atacante` se ejecutó envenenamiento de caché ARP (*Man-in-the-Middle*) suplantando la dirección MAC del gateway (`10.25.68.1`) ante `PC-Usuario` e interceptando su tráfico ICMP.

 **ARP PC LEGITIMA ANTES:**

![ARP](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ARP-A-ANTES.png)

**ATAQUE:**

![AT](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ARPSPOOF.png)

**ARP PC LEGITIMA DESPUES:**

![ARP](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ARP-A-DESPUES.png)
 
* **Mitigación implementada:** Se activó `ip arp inspection vlan 10` validando los paquetes ARP contra la tabla de *DHCP Snooping Binding*. Se declaró únicamente `Gi0/0` como puerto confiable (`ip arp inspection trust`) y se aplicó control de tasa en los puertos de acceso.

![ARP](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ARPMITIGACION.png)

---

### 4.4. Port-Security (Mitigación de MAC Flooding)

* **Ataque demostrado:** Se inundó la tabla CAM del switch desde `Kali-Atacante` generando miles de direcciones MAC aleatorias para degradar el reenvío L2.
  
**ATAQUE:**

![ATAQUE](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/MACOF.png)

**TABLA DESPUES:**

![TABLA](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/MACADDRESSTABLECOUNT.png)


* **Mitigación implementada:** Se habilitó `switchport port-security` en el puerto de acceso con un límite estricto de 2 direcciones MAC (`switchport port-security maximum 2`) y acción de bloqueo inmediato (`switchport port-security violation shutdown`).

**TABLA DESPUES DE MITIGACION:**

![A](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/MACDESPUES.png)

**PORT-SECURITY:**

![PORT](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/PORTSECURITY.png)

---

### 4.5. Hardening de STP, Desactivación de DTP y Puertos sin Uso

* **Implementación:**
  * **PortFast y BPDU Guard:** Activados en los puertos de acceso (`Gi0/1 - 2`) para acelerar la convergencia y bloquear cualquier recepción de BPDUs no autorizados.
  * **Root Guard:** Habilitado en el uplink (`Gi0/0`) para proteger la elección del *Root Bridge*.
  * **Desactivación de DTP:** Aplicado `switchport nonegotiate` en todas las interfaces activas y en desuso.
  * **Aislamiento de puertos sin uso:** Los puertos libres (`Gi0/3`) fueron asignados a la `VLAN 99` (`BLACKHOLE_AISLADA`) y apagados administrativamente (`shutdown`).

**CONFIGURACION DE STP, DTP Y PUERTOS APAGADOS EN VLAN 99:**

![PORT](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/STP.png)

**BPDU GUARD ACTIVANDOSE Y PUERTO EN ERR-DISABLED:**

![BPDU](https://github.com/labcruzmesson-cyber/Practica-Final/blob/main/IMAGENES/ERR-DISABLE-SWITC.png)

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
