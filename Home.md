# Wiki - Laboratorio de Redes SOHO y Servicios IPv4

## 1. Introducción
Este laboratorio tiene como objetivo reforzar conceptos sobre redes LAN, WLAN, VLAN, IPv4 y subneteo mediante la construcción y configuración de una red SOHO en Cisco Packet Tracer. Se implementarán servicios como DHCP, DNS y NAT, además de protocolos de enrutamiento como EIGRP/OSPF. 

**Referencias:**
- IEEE 802.3 - Estándar de Ethernet.
- IEEE 802.11 - Estándar de redes inalámbricas.
- Cisco Networking Academy, "Introduction to Networks," Cisco Press, 2023.

## 2. Metodología

### 2.1. Esquema de Direccionamiento IPv4
Se diseñó un esquema de subneteo basado en los siguientes requerimientos:
- VLAN 30 y VLAN 50: 1022 clientes cada una.
- VLAN 99 y VLAN 65: 254 clientes cada una.

Se asignaron direcciones IP siguiendo las reglas de subneteo y direccionamiento establecidas en la guía de diseño estructurado. 

**Ejemplo de asignación de IP:**
```
ip address 192.168.1.1 255.255.255.0
```

### 2.2. Montaje de la Topología
Se utilizó Cisco Packet Tracer para la simulación, incluyendo los siguientes dispositivos:
- Switches Cisco Serie 2960
- Router Cisco Serie 2811 con módulo WIC-2T
- Wireless LAN Controller (WLC) 3504
- Lightweight Access Point (LAP) 3702i

**Configuración en Packet Tracer:**
1. Añadir los dispositivos.
2. Conectar con cables adecuados (cobre cruzado, fibra, etc.).
3. Configurar interfaces y VLANs en switches.

### 2.3. Configuración de Equipos
Se configuraron los switches y routers siguiendo la documentación de Cisco y las lecturas recomendadas.

**Ejemplo de configuración de VLAN en un switch:**
```
vlan 30
name Ventas
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 30
```

### 2.4. Configuración de VLANs y Servicios
- Creación y configuración de VLANs según el esquema de direccionamiento.
- Configuración de servicios como DHCP, NAT y DNS.
- Configuración de protocolos de enrutamiento (EIGRP/OSPF).

**Ejemplo de configuración OSPF:**
```
router ospf 1
network 192.168.1.0 0.0.0.255 area 0
```

## 3. Resultados y Verificación

### 3.1. Asignación de Direcciones IP
Se verificó la correcta asignación de direcciones IP en los dispositivos terminales e intermedios utilizando los comandos de Cisco Packet Tracer.

**Verificación:**
```
show ip interface brief
```

### 3.2. Pruebas de Conectividad
Se realizaron pruebas de conectividad entre los PCs y dispositivos móviles dentro de la misma VLAN y entre VLANs diferentes. 

**Comando de prueba:**
```
ping 192.168.1.10
```

### 3.3. Configuración y Pruebas de Telnet
Se verificó el acceso remoto a los switches y routers mediante Telnet. 

**Configuración:**
```
line vty 0 4
password cisco
login
```

### 3.4. Configuración de Enrutamiento
Se implementó OSPF/EIGRP en las interfaces requeridas y se validó la conectividad entre subredes.

### 3.5. Pruebas de Acceso a la Página Web
Se configuró un servidor web y un servidor DNS con el dominio personalizado `iniciales_nombres_estudiantes.net`. Se validó que todos los usuarios pudieran acceder al sitio web desde cualquier nodo de la red.

## 4. Retos y Soluciones
Se documentaron los problemas encontrados durante la configuración y las soluciones aplicadas para garantizar el correcto funcionamiento de la red. 

**Ejemplo de error:** No había acceso a Internet debido a la falta de configuración NAT.
**Solución:** Configurar NAT:
```
ip nat inside source list 1 interface serial0/0/0 overload
```

## 5. Conclusiones y Recomendaciones
- Se reforzaron los conocimientos sobre configuración de redes SOHO y servicios IPv4.
- La simulación permitió validar conceptos de subneteo, VLANs, enrutamiento y servicios de red.
- Se recomienda revisar configuraciones antes de la prueba final para evitar errores de conectividad.
