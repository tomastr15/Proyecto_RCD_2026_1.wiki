## Diseño de la arquitectura
Se diseñó una infraestructura de red que implementa una arquitectura perimetral segmentada con un modelo jerárquico de dos capas, combinando el modelo de seguridad por zonas (LAN, Zona Interna, DMZ, WAN) con una jerarquía funcional donde pfSense actúa como capa de distribución y los switches virtuales como capa de acceso.

En esta topología se combinan tres modelos:

**Modelo de Seguridad:** Los mecanismos de NAT, firewall y proxy actúan de forma independiente complementándose entre ellos.  
**Modelo de red (Arquitectura de estrella):** pfSense funciona como nodo central, no hay rutas directas entre las zonas.  
**Modelo Jerárquico:** pfSense colapsa la distribución, los switches operan en la capa de acceso.

### Diagrama de Red:
<img width="694" height="464" alt="diagramaRed" src="https://github.com/user-attachments/assets/a5bdffa0-b1a7-4ca7-b28f-5820ec3672b0" />


## Esquema de direccionamiento IP
### Hosts requeridos por zona:
Se parte del bloque inicial 10.10.0.0/16, con una cantidad total de 65534 hosts utilizables. Se aplica la proyección de crecimiento de la empresa sobre los empleados actuales (+/- 9000) de un 30% y se tiene en cuenta la posibilidad de escalabilidad de la red para la zona interna y DMZ. Así, se presenta la siguiente tabla: 
| Zona | Hosts Requeridos | Prefijo | Máscara | Hosts Útiles |
|---|---|---|---|---|
| LAN | 11700 | /18 | 255.255.192.0 | 16382 |
| Zona Interna | ~20 (Por escalabilidad) | /27 | 255.255.255.224 | 30 |
| DMZ | ~20 (Por escalabilidad) | /27 | 255.255.255.224 | 30 |
| WAN | 2 | /30 | 255.255.255.252 | 2 |

### Tabla de Subnetting:
| Zona | Red | Puerta de Enlace | Rango | Broadcast |
|---|---|---|---|---|
| LAN | 10.10.0.0 | 10.10.0.1 | 10.10.0.2 – 10.10.63.254 | 10.10.63.255 |
| Zona Interna | 10.10.64.0 | 10.10.64.1 | 10.10.64.2 – 10.10.64.30 | 10.10.64.31 |
| DMZ | 10.10.64.32 | 10.10.64.33 | 10.10.64.34 – 10.10.64.62 | 10.10.64.63 |
| WAN | 10.10.64.64 | 10.10.64.65 | 10.10.64.66 | 10.10.64.67 |

### Tabla de Direccionamiento:
| Dispositivo | Interfaz | Dirección IP | Máscara | Puerta de Enlace | Zona |
|---|---|---|---|---|---|
| pfSense | WAN | 10.10.64.66 | /30 | 10.10.64.65 | WAN |
| pfSense | LAN | 10.10.0.1 | /18 | — | LAN |
| pfSense | OPT1 | 10.10.64.1 | /27 | — | Zona Interna |
| pfSense | OPT2 | 10.10.64.33 | /27 | — | DMZ |
| Router ISP | — | 10.10.64.65 | /30 | — | WAN |
| Windows Server 2022 | Eth0 | 10.10.64.2 | /27 | 10.10.64.1 | Zona Interna |
| Linux Debian (Archivos) | Eth0 | 10.10.64.3 | /27 | 10.10.64.1 | Zona Interna |
| Linux Debian (Nginx) | Eth0 | 10.10.64.34 | /27 | 10.10.64.33 | DMZ |
| PC Empleados | Eth0 | 10.10.0.x (DHCP) | /18 | 10.10.0.1 | LAN |
| PC Soporte | Eth0 | 10.10.0.x (DHCP) | /18 | 10.10.0.1 | LAN |

## Listado de Equipos y Servidores:

### 1. pfSense
- **Zona:** Nodo Central (entre Internet y todas las zonas internas)
- **Sistema operativo:** FreeBSD (pfSense Community Edition)
- **Interfaces:** WAN, LAN, OPT1 (Zona Interna), OPT2 (DMZ)
- **Servicios:** Firewall stateful, Router inter-zona, NAT, Squid Proxy, SquidGuard, NTP

**Justificación:** Se decidió utilizar pfSense, basado en FreeBSD, debido a su capacidad para cumplir cuatro funciones en una sola máquina virtual. Actúa como firewall implementando inspección de paquetes stateful mediante Packet Filter, que mantiene un registro del estado de todas las conexiones activas y puede distinguir entre tráfico legítimo y conexiones no solicitadas. Como router, centraliza todo el control de acceso de las cuatro zonas en un único punto, lo que simplifica la auditoría y modificación de reglas desde una sola interfaz web. Como dispositivo NAT, oculta las direcciones IP privadas de la red interna, de modo que solo la IP pública de pfSense es visible desde Internet. Mediante Squid Proxy actúa como proxy de filtrado de contenido sin requerir configuración adicional en los equipos cliente, permitiendo bloquear categorías de sitios no autorizados mediante SquidGuard, que añade listas de control de acceso basadas en categorías de URLs. Adicionalmente, pfSense incluye un servicio NTP que sincroniza el reloj de todos los dispositivos de la red, garantizando que los registros de auditoría, los eventos de seguridad y los mecanismos de autenticación como Kerberos operen con una referencia temporal coherente. Se analizaron otras alternativas: un router Cisco con ACLs, descartado por no tener capacidad de filtrado de contenido integrada, y un firewall Cisco ASA, descartado por restricciones de licenciamiento académico y ausencia de proxy nativo.

### 2. PC Clientes Empleados
- **Zona:** LAN
- **Sistema operativo:** Windows 10/11
- **VLAN:** VLAN 10 — Empleados Generales
- **Servicios:** Equipo cliente unido al dominio Active Directory. Recibe GPOs automáticamente: restricción de CMD, Panel de Control e instalación de software. Acceso a Internet filtrado por Squid.

**Justificación:** Se seleccionó Windows 10/11 porque es el sistema dominante en entornos empresariales y ofrece integración nativa con Active Directory. Al unirse al dominio, cada equipo recibe automáticamente todas las GPOs definidas en el servidor sin configuración manual por máquina, garantizando la aplicación uniforme de restricciones de acceso, políticas de contraseña y bloqueo de cuenta en los 9.000 equipos de la organización.

### 3. PC Clientes Soporte Técnico
- **Zona:** LAN
- **Sistema operativo:** Linux — Debian
- **VLAN:** VLAN 20 — Soporte Técnico
- **Servicios:** Equipo cliente unido al dominio AD con privilegios diferenciados. GPOs que permiten instalación de software y desbloqueo de cuentas. Acceso exclusivo al repositorio por SMB 445 y FTP 21.

**Justificación:** Los equipos de soporte técnico utilizan Linux Debian y se ubican en una VLAN separada para permitir la aplicación de políticas diferenciadas. La separación de VLAN permite aplicar en pfSense una regla específica que habilita SMB 445 y FTP 21 únicamente para este grupo, mientras que los equipos de VLAN 10 no tienen esa regla. Linux es adecuado para perfiles técnicos que trabajan con herramientas de administración de red de forma nativa.

### 4. Windows Server 2022 — Directorio, DNS y DHCP
- **Zona:** Servidores Internos
- **Sistema operativo:** Windows Server 2022
- **Servicios:** AD DS, GPO, DNS Interno, DHCP, Kerberos (Puerto 88)

**Justificación:** Se seleccionó Windows Server 2022 por ser la plataforma más madura para la gestión centralizada de identidades empresariales. AD DS provee autenticación mediante Kerberos, unidades organizativas por rol y GPOs para políticas diferenciadas. El DNS interno resuelve rrttsm.net apuntando a la IP del servidor Nginx en la DMZ sin exponer el servidor DNS a Internet, evitando ataques de transferencia de zona o envenenamiento de caché. El DHCP asigna automáticamente dirección IP y servidor DNS a todos los equipos cliente. La apertura del puerto 88 de Kerberos en pfSense es indispensable: sin ella los equipos no pueden unirse al dominio aunque las credenciales sean correctas.

### 5. Linux Debian 12 — Servidor de Distribución de Software
- **Zona:** Servidores Internos
- **Sistema operativo:** Linux — Debian 12
- **Servicios:** Samba (SMB — puerto 445), vsftpd (FTP — puerto 21)

**Justificación:** Se eligió Debian 12 en lugar de Windows Server por eficiencia de recursos en el entorno virtualizado y por su compatibilidad con Active Directory mediante Samba y Winbind/SSSD sin licencias adicionales. Samba expone recursos compartidos SMB compatibles con clientes Windows integrando la autenticación directamente contra AD DS, permitiendo restringir el acceso al grupo de Soporte Técnico sin duplicar la gestión de identidades: un usuario con rol de empleado recibe acceso denegado. vsftpd se agrega como alternativa FTP para clientes Linux del grupo de soporte. La ubicación en la Zona Interna responde al principio de mínimo privilegio: este recurso no requiere accesibilidad desde Internet.

### 6. Linux Debian 12 — Servidor Web Corporativo (DMZ)
- **Zona:** DMZ
- **Sistema operativo:** Linux — Debian 12
- **Servicios:** Nginx, HTTPS (puerto 443), Portal rrttsm.net

**Justificación:** Se eligió Debian 12 porque al ser la DMZ la zona más expuesta de la red, el sistema operativo debe tener la menor superficie de ataque posible. Debian en instalación mínima sin entorno gráfico instala únicamente los paquetes estrictamente necesarios, reduciendo el software que podría contener vulnerabilidades explotables. Nginx fue seleccionado por su modelo asíncrono orientado a eventos, más eficiente que Apache en el manejo de conexiones concurrentes con menor consumo de recursos. El acceso se configura exclusivamente por HTTPS en el puerto 443 con cifrado TLS. El dominio rrttsm.net es resuelto por el DNS del Windows Server en la Zona Interna, de modo que ningún DNS queda expuesto en la DMZ.

### Tabla de Servidores:
| Nombre Servidor | Dirección IP | Funcionalidad | Ubicación |
|---|---|---|---|
| Windows Server 2022 | 10.10.64.2 | Permite la centralización de autenticación de todos los empleados mediante Active Directory, aplicación de políticas dependiendo del rol mediante GPOs, asignación de IPs mediante DHCP y resolución de los nombres de dominio internos por DNS. | Zona Interna |
| Linux Debian (Archivos) | 10.10.64.3 | Permite que los analistas de soporte técnico accedan al software aprobado mediante SMB o FTP, restringiendo el acceso a solamente ese grupo por Active Directory. | Zona Interna |
| Linux Debian (Nginx) | 10.10.64.34 | Es donde se encuentra alojado el sitio web de SurConnect IT Solutions mediante HTTPS, que se puede acceder tanto desde la LAN como   desde internet únicamente por el puerto 443.  | DMZ |

## Montaje

La infraestructura fue montada en VMware Workstation como hipervisor, seleccionado por su capacidad de crear redes internas independientes (LAN Segments) que permiten aislar cada zona a nivel de hipervisor sin depender de configuración de VLANs. Se crearon seis máquinas virtuales: pfSense (FreeBSD), Windows Server 2022, dos VMs con Debian 12 para los servidores internos, una VM con Debian 12 para la DMZ, una VM con Windows 11 para los equipos cliente de empleados y una VM con Debian 12 para el equipo de soporte técnico. Cada VM fue conectada a la red interna correspondiente a su zona según el diseño de arquitectura propuesto.

## Configuración

La configuración siguió un orden lógico de dependencias: primero pfSense como nodo central, luego el Windows Server como fuente de autenticación y DNS, después los servidores de archivos y web, y finalmente los equipos cliente. Este orden fue necesario porque cada componente depende del anterior para funcionar correctamente: los equipos cliente necesitan el DNS del Windows Server para unirse al dominio, y el Windows Server necesita las reglas de pfSense para ser accesible desde la LAN. En pfSense se configuraron las interfaces, las reglas de firewall por zona, Squid con SquidGuard para el filtrado web y NTP para la sincronización de hora. En Windows Server se configuraron AD DS, DHCP, DNS y las GPOs diferenciadas por rol. En los servidores Debian se configuraron Samba, vsftpd y Nginx con certificado TLS autofirmado.

## Verificación

La verificación se realizó mediante pruebas funcionales en cada componente de la infraestructura. Se verificó la conectividad entre zonas mediante ping y tracert, la resolución de nombres mediante nslookup, la autenticación en el dominio desde ambos equipos cliente, la aplicación correcta de GPOs mediante gpresult, el acceso al repositorio de software desde el equipo de soporte mediante smbclient, y el acceso al portal corporativo desde la LAN mediante navegador web. Adicionalmente se verificó el comportamiento del firewall ante tráfico no autorizado, confirmando que las reglas de bloqueo funcionan según el diseño de mínimo privilegio.