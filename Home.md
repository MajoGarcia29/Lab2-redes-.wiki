# Wiki - Laboratorio de Redes SOHO y Servicios IPv4

## 1. Introducción
Este laboratorio tiene como objetivo reforzar conceptos sobre redes LAN, WLAN, VLAN, IPv4 y subneteo mediante la construcción y configuración de una red SOHO en Cisco Packet Tracer. A través de esta práctica, se implementarán servicios esenciales como DHCP, DNS y NAT, además de protocolos de enrutamiento como EIGRP y OSPF, permitiendo a los estudiantes comprender mejor la administración de redes en entornos reales.

## 2. Metodología

### 2.1. Esquema de Direccionamiento IPv4
<div align="center">
    <img src="https://github.com/user-attachments/assets/5503e32a-9375-4a03-8d6b-6965c097e645" width="600" height="250">
</div>

El esquema de direccionamiento se diseñó con base en los siguientes requerimientos de cada VLAN:

- **VLAN 30 y VLAN 50:** Deben soportar hasta 1022 clientes cada una.
- **VLAN 99 y VLAN 65:** Deben soportar hasta 254 clientes cada una.

Para la asignación de direcciones IP, se aplicaron las reglas de subneteo y direccionamiento establecidas en la guía de diseño estructurado. Se verificó la correcta asignación de direcciones y se implementaron máscaras de subred adecuadas para optimizar el uso de direcciones.


**Ejemplo de asignación de IP:**
```
ip address 172.21.0.0 255.255.252.0  
```

### 2.2. Montaje de la Topología
# *Topología de la Red*

Para la implementación de la red, se utilizó una **topología de red híbrida**, que proporciona una estructura organizada y eficiente para la distribución de la conexión.

### **Descripción de la topología híbrida**
La  *topología de red híbrida* que incluye una *topología en estrella* para la parte del entorno *SOHO (Small Office/Home Office)* y una *topología de bus o jerárquica* en la parte de los servidores e interconexiones a través de enlaces de Internet.
Se utilizó Cisco Packet Tracer para diseñar y simular la topología de red. Los dispositivos seleccionados incluyen:
- **Switches Cisco Serie 2960**, configurados con VLANs y conexiones Trunk.
- **Router Cisco Serie 2811 con módulo WIC-2T**, utilizado para el enrutamiento entre VLANs y la salida a Internet.
- **Wireless LAN Controller (WLC) 3504**, para gestionar los puntos de acceso inalámbricos.
- **Lightweight Access Point (LAP) 3702i**, para proporcionar conectividad WiFi a los clientes móviles.

**Pasos en Packet Tracer:**
1. Agregar los dispositivos y configurar sus interfaces.
2. Conectar los equipos utilizando los medios de transmisión adecuados (cables cruzados, directos o fibra óptica).
3. Configurar las VLANs y asignar los puertos de acceso y trunk en los switches.

### 2.3. Configuración de Equipos
Cada equipo de la red fue configurado siguiendo la documentación oficial de Cisco y mejores prácticas de redes.

**Ejemplo de configuración de VLAN en un switch:**
```
vlan 30
name Ventas
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 30
```

Se implementaron políticas de seguridad como contraseñas en las interfaces de administración y la restricción de acceso a Telnet y SSH.

### 2.4. Configuración de VLANs y Servicios
Se configuraron los siguientes servicios para garantizar la conectividad y el correcto funcionamiento de la red:
- **VLANs:** Segmentación de la red en diferentes dominios de broadcast.
- **DHCP:** Asignación automática de direcciones IP a los dispositivos dentro de cada VLAN.
- **NAT:** Traducción de direcciones privadas a una dirección pública para acceso a Internet.
- **DNS:** Resolución de nombres de dominio dentro de la red interna.
- **Enrutamiento OSPF/EIGRP:** Para garantizar la comunicación entre subredes.

### Evaluación de servicios de red requeridos
- Asignación estática para routers y switches.
- Asignación dinámica (DHCP) para clientes finales.
- NAT dinámico para comunicación externa.
- Servicios de DHCP, NAT y DNS configurados en el router principal.

### Asignación eficiente del esquema de direccionamiento
- Distribución eficiente de subredes según la tabla de direccionamiento.
- Uso de IP privadas dentro de la red y públicas para conexión externa.
- Comandos de verificación:
  - Windows: `ipconfig`
  - Linux: `ifconfig` / `ip addr show`

### Configuración de VLANs
## Verificación de VLANs Configuradas

Para verificar que las VLANs han sido creadas y configuradas correctamente en el switch, se utilizó el siguiente comando:

- Verificación:
```cisco
show vlan brief
```
<div align="center">
    <img src="https://github.com/user-attachments/assets/cdfb6e5a-29d4-4f8a-b30b-8cb95df65b2a" width="600" height="250">
</div>

Este resultado muestra las VLANs creadas en el switch y los puertos asignados a cada una de ellas, también permite comprobar que los puertos están correctamente asignados a cada VLAN, asegurando una segmentación adecuada del tráfico de red.

### Verificación de conectividad
- Comprobación con `ping` dentro de la VLAN.
- Uso de `tracert` / `traceroute` para verificar rutas de conexión.
- Verificación de conexión con la puerta de enlace.

## Solución de problemas de conectividad

### Habilitación de enrutamiento entre VLANs:
```cisco
ip routing
```

### Configuración de interfaces VLAN:
```cisco
interface vlan 30
ip address 172.21.0.0 255.255.252.0  
no shutdown
```


### Verificación del protocolo STP
```cisco
show spanning-tree
```

- Identificación del switch puente raíz mediante prioridad y costo.

## Configuración de acceso por Telnet
Para verificar la conectividad mediante **Telnet** desde un PC hacia los switches y el router **R_SOHO**, se debe utilizar el siguiente comando en la línea de comandos:  

```bash
telnet 172.21.0.1
```

Si la conexión es exitosa, el sistema pedirá autenticación con usuario y contraseña, como se muestra en la siguiente captura:

<div align="center">
    <img src="https://github.com/user-attachments/assets/5702177b-4f49-42f1-a7cc-b816e35172e6" width="600" height="250">
</div>
En este caso, al intentar ejecutar login sin haber ingresado un usuario válido previamente, el sistema devuelve un error, ya que el comando no es reconocido en este contexto.


# Verificación de Conectividad y Enrutamiento con OSPF  

##  Descripción  
Esta sección muestra la verificación de conectividad y enrutamiento en una red con el protocolo OSPF (Open Shortest Path First). A través de los comandos `ping`, `show ip route ospf` y `traceroute`, se valida que las rutas están correctamente establecidas y operativas.  

## Captura de Pantalla  
<div align="center">
    <img src="https://github.com/user-attachments/assets/0780aa43-24a9-4348-bf35-84d0e42a9a72" width="600" height="250">
</div>


## Análisis de los Resultados  

###  Prueba de Conectividad (`ping 172.21.0.1`)  
El comando `ping` confirma que el router tiene conectividad con la dirección IP `172.21.0.1`.  
- La tasa de éxito del **100%** indica que no hay pérdida de paquetes.  
- La latencia promedio es de **8 a 14 ms**.  

###  Verificación de la Tabla de Rutas con OSPF (`show ip route ospf`)  
- Se observa que el prefijo `172.21.0.0/16` está dividido en subredes más pequeñas.  
- Todas las rutas están aprendidas a través de **OSPF** con el identificador `[110/65]`, donde `110` es la métrica administrativa de OSPF y `65` es el costo.  
- La interfaz de salida para todas las rutas es `Serial0/3/0`, utilizando la IP de siguiente salto `201.110.4.2`.  

###  Trazado de Ruta (`traceroute 172.21.0.1`)  
- Se comprueba el camino que siguen los paquetes hasta el destino.  
- El primer salto es `201.110.4.2`, lo que confirma que los paquetes están siendo enrutados correctamente.  
- Los tiempos de respuesta (**22 ms, 0 ms, 5 ms**) indican que no hay problemas significativos de latencia.  

## Conclusión  
La configuración de **OSPF** funciona correctamente, permitiendo la comunicación dentro de la red y asegurando el enrutamiento adecuado de los paquetes.  

#2.5 Configuración de Equipos de Red: WLC y LAP

## Configuración de WLC y LAP
Para la implementación de la red inalámbrica, se realizó la configuración de los equipos **Wireless LAN Controller (WLC)** y **Lightweight Access Point (LAP)** considerando los siguientes parámetros:

### Wireless LANs (WLANs) Configuradas:
- **SSID:** CLIENTES_WIFI1, CLIENTES_WIFI2, CLIENTES_WIFI3
- **Grupos de AP:** CLIENTES_WIFI1, CLIENTES_WIFI2, CLIENTES_WIFI3

### Access Points Configurados:
- **Nombre:** LAP1
- **MAC Address:** `00D0.9732.5001`
- **Estado:** *Online*
<div align="center">
    <img src="https://github.com/user-attachments/assets/55b926ba-7d4f-4602-9b51-1c8406a7ca64" width="600" height="250">
</div>



## Acceso a la página web personalizada
## Problema de Conectividad con el Servidor DNS

En la configuración de la red, se presentó un problema con la conectividad hacia el servidor DNS. Aunque el router lograba alcanzar el segmento de **R Servers**, la conexión no se establecía correctamente con el **DNS Server**, impidiendo la resolución de nombres de dominio.

Sin embargo, al realizar pruebas de **ping** desde el router, se comprobó que este sí podía comunicarse con el **DNS Server**, lo que indica que el problema radicaba en la propagación del tráfico más allá del router o en una configuración incorrecta de los parámetros DNS en los dispositivos de la red SOHO.

### **Posibles Causas**
- Falta de enrutamiento adecuado hacia el DNS Server.
- Configuración incorrecta de las direcciones DNS en los clientes.
- Restricciones en el firewall que bloquean las consultas DNS.

### **Pruebas Realizadas**
- Se verificó la conectividad con **ping** desde el router al DNS Server (exitoso).
- Se intentó resolver nombres de dominio desde los clientes de la red SOHO (fallido).
- Se revisó la configuración de red en los clientes y el router.

Este problema impidió que los usuarios accedieran a la página web personalizada mediante el dominio configurado.

## Documentación de configuraciones
```cisco
show running-config
```

## Resultados y Verificación

### Asignación de Direcciones IP
Se verificó que las direcciones IP fueran asignadas correctamente utilizando el siguiente comando en los routers y switches:
```cisco
show ip interface brief
```
- Se revisó que todas las interfaces estuvieran operativas y que no hubiera conflictos de direccionamiento.

### 3. Pruebas de Conectividad
-Se realizaron pruebas de conectividad entre dispositivos dentro de la misma VLAN y entre VLANs diferentes mediante comandos como `ping` y `traceroute`.
-Se registraron los tiempos de respuesta y se resolvieron problemas de conectividad mediante el análisis de la tabla de rutas y las configuraciones de VLANs.

### 4. Configuración y Pruebas de Telnet
Se habilitó el acceso remoto a los switches y routers utilizando Telnet para facilitar la administración remota.

**Configuración:**
```cisco
line vty 0 4
password cisco
login
```
Se realizaron pruebas de acceso remoto desde distintas estaciones de trabajo para verificar la seguridad del acceso.

### 5. Configuración de Enrutamiento
Se implementó y probó el protocolo de enrutamiento OSPF/EIGRP, asegurando la comunicación eficiente entre redes separadas.

Verificación de enrutamiento:
```cisco
show ip route
```

### 6. Pruebas de Acceso a la Página Web
Se configuró un servidor web y un servidor DNS con un dominio personalizado (`iniciales_nombres_estudiantes.net`). Se verificó que todos los usuarios pudieran acceder al sitio web mediante pruebas en navegadores web.

## Problemas Encontrados y Soluciones  

Durante la implementación de la red, se enfrentaron varios desafíos:  

-**Problema con OSPF:** Inicialmente, algunas rutas no se propagaban correctamente. Se solucionó verificando la configuración de las interfaces y asegurando que todas estuvieran en la misma área de OSPF.  

-**Error en Telnet:** Se presentó un problema con la autenticación al intentar acceder por Telnet. Se corrigió configurando usuarios y privilegios adecuados en el router.  

-**Latencia en la conexión:** Se observaron tiempos de respuesta elevados en `ping` y `traceroute`. Se optimizó ajustando los timers de OSPF y validando que no hubiera enlaces saturados.  


## 7. Conclusiones y Recomendaciones
- Se reforzaron conocimientos en la configuración de redes SOHO y en el uso de servicios IPv4.
- Se validó la importancia del subneteo y las VLANs para la optimización de redes empresariales.
- Se recomienda revisar la documentación de Cisco antes de realizar cambios en la configuración final.
- Se deben realizar más pruebas de seguridad para evitar accesos no autorizados en la red.
## 6. Referencias
[1] Juan M. Aranda, "Cisco Switch - Basic Configuration," Slides, disponible en OneNote.
[2] IEEE 802.11, "Wireless LAN Standard," IEEE, 2021.
[3] Cisco Networking Academy, "Introduction to Networks," Cisco Press, 2023.
[4] Cisco Systems, "Packet Tracer User Guide," Cisco, 2022.

## 8. Autores
*María José García Castañeda*  
*Juan Diego Rojas Espitia*  
*Santiago Torres Porras* 