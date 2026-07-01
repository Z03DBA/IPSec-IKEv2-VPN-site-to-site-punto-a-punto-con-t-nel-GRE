# 🔒 Site-to-Site VPN with GRE & IPsec (IKEv2) using Real Interfaces (No VLANs)

Este repositorio contiene la arquitectura de red, archivos de configuración limpia y documentación técnica para el despliegue de una **VPN de sitio a sitio** protegida con el estándar moderno **IKEv2** y un túnel **GRE**, simulado bajo Cisco IOS en entornos GNS3/PNETLab.

La topología prescinde del uso de subinterfaces lógicas para conectar hosts (VPCS) directamente a los segmentos LAN, utilizando un direccionamiento estructurado mediante **VLSM** basado en el bloque principal `192.8.39.0/24`.


## 🗺️ Diseño de la Topología y Direccionamiento IP

La infraestructura de tránsito está controlada por un nodo central (**R1**) que actúa como el proveedor de servicios WAN (ISP). Los routers locales (**R2** y **R3**) levantan un canal cifrado punto a punto aislando el tráfico privado de las computadoras terminales.

| Equipo / Interfaz | Segmento IP | Máscara de Red | Tipo / Rol de la Interfaz |
| :--- | :--- | :--- | :--- |
| **R1 - G0/0** | 192.8.39.1 | 255.255.255.252 (/30) | WAN Transit (Hacia Sitio A) |
| **R1 - G0/1** | 192.8.39.5 | 255.255.255.252 (/30) | WAN Transit (Hacia Sitio B) |
| **R2 - G0/0** | 192.8.39.2 | 255.255.255.252 (/30) | IP Pública WAN - Sitio A |
| **R2 - G0/1** | 192.8.39.17 | 255.255.255.240 (/28) | Gateway LAN - Sitio A |
| **R3 - G0/0** | 192.8.39.6 | 255.255.255.252 (/30) | IP Pública WAN - Sitio B |
| **R3 - G0/1** | 192.8.39.33 | 255.255.255.240 (/28) | Gateway LAN - Sitio B |
| **R2 - Tunnel0** | 192.8.39.9 | 255.255.255.252 (/30) | Extremo Origen Túnel GRE |
| **R3 - Tunnel0** | 192.8.39.10 | 255.255.255.252 (/30) | Extremo Destino Túnel GRE |


## 🛡️ Especificaciones de la Suite Criptográfica (IKEv2)

* **Fase 1 (IKEv2 Proposal & Policy):**
    * **Cifrado Simétrico:** `aes-cbc-256`
    * **Algoritmo de Integridad:** `integrity sha256` *(Corregido de la sintaxis obsoleta 'hash')*
    * **Grupo Diffie-Hellman:** `group 14` (Modulus de 2048-bit)
    * **Autenticación:** Clave precompartida mutua (PSK) acoplada a validación estricta de identidades locales/remotas.
* **Fase 2 (IPsec Transform-Set):**
    * **Seguridad de Flujo:** Encapsulating Security Payload (`esp-aes 256` y `esp-sha256-hmac`)
    * **Modo de Operación:** Modo Transporte (`mode transport`) para optimizar el MTU ante la doble cabecera de GRE.


## ⚙️ Scripts de Configuración de Equipos (Copiar y Pegar)

```text
configure terminal
interface GigabitEthernet0/0
 ip address 192.8.39.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.8.39.5 255.255.255.252
 no shutdown
exit

```

```text
configure terminal
interface GigabitEthernet0/0
 ip address 192.8.39.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.8.39.17 255.255.255.240
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.8.39.1

crypto ikev2 proposal PROPUESTA-IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14
exit
crypto ikev2 policy POLITICA-IKEv2
 proposal PROPUESTA-IKEv2
exit
crypto ikev2 keyring LLAVERO-VPN
 peer Router3
  address 192.8.39.6
  pre-shared-key ClaveSecreta123
 exit
exit
crypto ikev2 profile PERFIL-IKEv2
 match identity remote address 192.8.39.6 255.255.255.255
 identity local address 192.8.39.2
 authentication local pre-share
 authentication remote pre-share
 keyring local LLAVERO-VPN
exit

crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
exit
crypto ipsec profile PERFIL-VPN
 set transform-set TS-GRE
 set ikev2-profile PERFIL-IKEv2
exit

interface Tunnel0
 ip address 192.8.39.9 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 192.8.39.6
 tunnel protection ipsec profile PERFIL-VPN
exit
ip route 192.8.39.32 255.255.255.240 192.8.39.10

```

```text
configure terminal
interface GigabitEthernet0/0
 ip address 192.8.39.6 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 192.8.39.33 255.255.255.240
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.8.39.5

crypto ikev2 proposal PROPUESTA-IKEv2
 encryption aes-cbc-256
 integrity sha256
 group 14
exit
crypto ikev2 policy POLITICA-IKEv2
 proposal PROPUESTA-IKEv2
exit
crypto ikev2 keyring LLAVERO-VPN
 peer Router2
  address 192.8.39.2
  pre-shared-key ClaveSecreta123
 exit
exit
crypto ikev2 profile PERFIL-IKEv2
 match identity remote address 192.8.39.2 255.255.255.255
 identity local address 192.8.39.6
 authentication local pre-share
 authentication remote pre-share
 keyring local LLAVERO-VPN
exit

crypto ipsec transform-set TS-GRE esp-aes 256 esp-sha256-hmac
 mode transport
exit
crypto ipsec profile PERFIL-VPN
 set transform-set TS-GRE
 set ikev2-profile PERFIL-IKEv2
exit

interface Tunnel0
 ip address 192.8.39.10 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 192.8.39.2
 tunnel protection ipsec profile PERFIL-VPN
exit
ip route 192.8.39.16 255.255.255.240 192.8.39.9

```

```text
# Ejecutar en la consola de PC1
ip 192.8.39.18 255.255.255.240 192.8.39.17
save

# Ejecutar en la consola de PC2
ip 192.8.39.34 255.255.255.240 192.8.39.33
save

```

---

## 🔍 Comandos de Validación de Infraestructura

```text
Router# show crypto ikev2 sa      ---> El estado debe reportar "READY"
Router# show interfaces tunnel 0  ---> Line protocol debe reportar "up"
Router# show crypto ipsec sa      ---> Verificar incremento en contador '#pkts encrypt'

```

---

**Desarrollado por Zoe Daniela Bobonagua Acevedo** 🚀

