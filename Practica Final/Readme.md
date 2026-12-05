# Laboratorio Final: Red Corporativa con Invitados Aislados

* **Estudiante:** Jean Heriberto Alvarez Sierra
* **Matrícula:** 2024-2412
* **Asignatura:** Seguridad de Redes
* **Video de demostración en vivo:**  https://youtu.be/4kqThB5mTNU

---

## 1. Propósito del Laboratorio

Diseñar e implementar una arquitectura de red corporativa segmentada en PNETLab utilizando un firewall perimetral **FortiGate (FortiOS 7.0.9)** y un switch de capa 2 **Cisco IOSvL2**, permitiendo ofrecer acceso a Internet controlado para visitantes sin comprometer la confidencialidad ni la disponibilidad de la red interna. La solución integra segmentación por VLANs (802.1Q), enrutamiento inter-VLAN con NAT y DHCP centralizado, aislamiento en capa 2 mediante puertos protegidos (*protected ports*), filtrado estricto de servicios salientes (`DNS`, `HTTP` y `HTTPS`), control de ancho de banda (*traffic shaping*), restricciones horarias y endurecimiento del plano de gestión exclusivo para la red administrativa.

---

## 2. Diagrama de la Topología

La topología implementada en PNETLab sigue un diseño jerárquico que conecta la salida perimetral (`FG-JeanAlvarez-20242412`) con la capa de acceso conmutada (`SW-JeanAlvarez-20242412`), segmentando el tráfico hacia las estaciones finales mediante enlaces troncales y puertos de acceso aislados:

```text
+---------------------------------------------------+
|                Internet / Web Cloud               |
|             (Salida WAN y Acceso NAT)             |
|                 Red: 192.168.141.0/24             |
+---------------------------------------------------+
                          |
                          | (port1 - WAN/NAT: 192.168.141.157)
                          v
+---------------------------------------------------+
|       Fortinet FortiGate 7.0.9                    |
|       Hostname: FG-JeanAlvarez-20242412           |
|       (Subinterfaces 802.1Q / DHCP / NAT /        |
|        Firewall / Traffic Shaping / Schedules)    |
+---------------------------------------------------+
                          |
                          | (port2 - Trunk 802.1Q)
                          | (Gi0/0)
                          v
+---------------------------------------------------+
|       Switch Cisco IOSvL2                         |
|       Hostname: SW-JeanAlvarez-20242412           |
|       (VLANs 50, 60, 99 / Protected Ports / SSH)  |
|       SVI VLAN 99: 10.24.99.2/24                  |
+---------------------------------------------------+
       |             |             |             |
    (Gi0/1)       (Gi0/2)       (Gi0/3)       (Gi1/0)
    VLAN 50       VLAN 60       VLAN 60       VLAN 99
       |        [Protected]   [Protected]        |
       v             v             v             v
+-------------+ +-------------+ +-------------+ +-------------+
|   Ubuntu    | |   Ubuntu    | |   Ubuntu    | |   Ubuntu    |
|  Desktop 1  | |  Desktop 2  | |  Desktop 3  | |  Desktop 4  |
| (Empleados) | | (Invitado 1)| | (Invitado 2)| |   (Admin)   |
| 10.24.50.10 | | 10.24.60.10 | | 10.24.60.11 | | 10.24.99.10 |
|   (DHCP)    | |   (DHCP)    | |   (DHCP)    | |   (DHCP)    |
+-------------+ +-------------+ +-------------+ +-------------+

## 3. Tabla de Direccionamiento IP

El esquema de direccionamiento IPv4 está basado en la matrícula **2024-2412** (`10.24.X.0/24`):

| Dispositivo / Red | Interfaz / VLAN | Dirección IP | Máscara de Subred | Gateway | Rol / Función |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FortiGate** (`FG-JeanAlvarez-20242412`) | `port1` (WAN) | `192.168.141.157` | `255.255.255.0` | `192.168.141.2` | Salida a Internet y NAT |
| **FortiGate** (`VLAN50Empleados`) | `port2.50` (VLAN 50) | `10.24.50.1` | `255.255.255.0` | N/A | Gateway y DHCP Empleados |
| **FortiGate** (`VLAN60Invitados`) | `port2.60` (VLAN 60) | `10.24.60.1` | `255.255.255.0` | N/A | Gateway y DHCP Invitados |
| **FortiGate** (`VLAN99-Admin`) | `port2.99` (VLAN 99) | `10.24.99.1` | `255.255.255.0` | N/A | Gateway, DHCP y Gestión GUI |
| **Switch** (`SW-JeanAlvarez-20242412`) | `Vlan 99` (SVI) | `10.24.99.2` | `255.255.255.0` | `10.24.99.1` | Interfaz de gestión por SSHv2 |
| **Ubuntu Desktop 1** (Empleados) | `ens37` (VLAN 50) | `10.24.50.10` | `255.255.255.0` | `10.24.50.1` | Estación corporativa (DHCP) |
| **Ubuntu Desktop 2** (Invitado 1) | `ens33` (VLAN 60) | `10.24.60.10` | `255.255.255.0` | `10.24.60.1` | Cliente visitante 1 (DHCP) |
| **Ubuntu Desktop 3** (Invitado 2) | `ens33` (VLAN 60) | `10.24.60.11` | `255.255.255.0` | `10.24.60.1` | Cliente visitante 2 (DHCP) |
| **Ubuntu Desktop 4** (Administración) | `ens33` (VLAN 99) | `10.24.99.10` | `255.255.255.0` | `10.24.99.1` | Estación de administración (DHCP) |

---

## 4. Descripción de lo Implementado

1. **Identidad y Direccionamiento Base (Objetivo 1):** Se configuró el esquema IP basado en `10.24.X.0/24`, asignando los *hostnames* `FG-JeanAlvarez-20242412` y `SW-JeanAlvarez-20242412` e identificando la topología en PNETLab con nombre completo y matrícula.
2. **Segmentación VLAN, Trunk, DHCP y NAT (Objetivo 2):** En el switch Cisco se crearon las VLANs `50` (Empleados), `60` (Invitados) y `99` (Administración), configurando el puerto `Gi0/0` en modo troncal 802.1Q hacia `port2` del FortiGate. En el firewall se levantaron las tres subinterfaces con servidores DHCP activos y políticas de salida a Internet con NAT habilitado.
3. **Aislamiento de Invitados en Capa 2 y Capa 3 (Objetivo 3):** En el FortiGate se restringió la política de salida de `VLAN60Invitados` exclusivamente a los servicios `DNS`, `HTTP` y `HTTPS`, bloqueando el tráfico ICMP y cualquier comunicación hacia las VLANs internas `50` y `99`. En el switch se aplicó `switchport protected` en las interfaces `Gi0/2` y `Gi0/3` para impedir el tráfico lateral entre visitantes dentro de la misma VLAN.
4. **Control de Ancho de Banda y Horario de Navegación (Objetivo 4):** Se creó un perfil de *Traffic Shaper* compartido (`Limite-Invitados-2Mbps`) limitado a 2000 Kbps y se vinculó mediante una *Traffic Shaping Policy* al tráfico saliente de la VLAN 60. Adicionalmente, se definió un objeto de horario recurrente (*Schedule*) asociado a la regla de firewall de invitados para bloquear la navegación fuera del horario laboral.
5. **Gestión Aislada y Endurecimiento Administrativo (Objetivo 5):** En el FortiGate se deshabilitó todo acceso administrativo en las VLANs `50` y `60`, habilitando `HTTPS` y `SSH` únicamente en `VLAN99-Admin` y restringiendo el usuario `admin` mediante *Trusted Hosts* exclusivamente a la subred `10.24.99.0/24`. En el switch se configuró la SVI en VLAN 99, acceso exclusivo por SSHv2 (`transport input ssh`) y una lista de control de acceso estándar (`access-list 99`) aplicada a las líneas VTY.

---

## 5. Evidencias de Implementación y Pruebas

### Objetivo 1: Topología e Identidad de Equipos

<img src="IMG/Topologia en Pnetlab.png" alt="Topología en PNETLab" width="800">

<img src="IMG/Status Fortigate.png" alt="Dashboard Status FortiGate" width="800">

### Objetivo 2: VLANs, Enlace Troncal, Subinterfaces y Concesiones DHCP

<img src="IMG/Network Interfaces Fortigate.png" alt="Subinterfaces VLAN en FortiGate" width="800">

<img src="IMG/Dashboard Network DHCP Fortigate.png" alt="Concesiones DHCP activas" width="800">

<img src="IMG/Vlan Brief, Interfaces Trunk, INterfaces Gi02 switchport y Gi03 Switch.png" alt="VLANs, Trunk y Puertos Protegidos en Switch" width="800">

### Objetivo 3: Políticas de Firewall y Aislamiento de Invitados

<img src="IMG/Policy & objects Firewall policy Fortigate.png" alt="Políticas de Firewall en FortiGate" width="800">

<img src="IMG/Ubuntu Desktop 1- Vlan 50- Empleados.png" alt="Pruebas en Ubuntu Desktop 1 VLAN 50" width="800">

<img src="IMG/Ubuntu Desktop 2 Vlan 60.png" alt="Pruebas de aislamiento en Ubuntu Desktop 2 VLAN 60" width="800">

<img src="IMG/Ubuntu Desktop 3 Vlan 60.png" alt="Pruebas de aislamiento en Ubuntu Desktop 3 VLAN 60" width="800">

### Objetivo 4: Límite de Ancho de Banda (Traffic Shaping) y Horario

<img src="IMG/Policy & Objects Trafic Shapers Fortigate.png" alt="Perfil Traffic Shaper 2 Mbps" width="800">

<img src="IMG/Traffic Shaping Policies.png" alt="Política Traffic Shaping aplicada a VLAN 60" width="800">

<img src="IMG/Policy & Objects Schedules Fortigate.png" alt="Horario recurrente en FortiGate" width="800">

### Objetivo 5: Gestión Aislada en VLAN 99 (Trusted Hosts y SSH con ACL)

<img src="IMG/System Administrators Fortigate.png" alt="Trusted Hosts en FortiGate" width="800">

<img src="IMG/Access-lists y transport input ssh Switch.png" alt="SSHv2 y ACL 99 en Switch" width="800">

<img src="IMG/Ubuntu Desktop 4 Vlan 99- Administracion.png" alt="Acceso administrativo exitoso desde VLAN 99" width="800">
````[cite: 33, 36]