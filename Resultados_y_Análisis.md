## 1. Diseño del esquema de direccionamiento IP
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

## 2. Arquitectura de red propuesta

### Segmentación en zonas

La red se segmenta en cuatro zonas de seguridad separadas, controladas por el router con pfSense.
- **LAN:** Es la zona donde operan los equipos de los empleados, dividida en las VLANs 10 (Empleados generales) y 20 (Soporte técnico).
- **Zona Interna:** En esta zona se alojan los servidores internos que no son accesibles desde internet (Servidor Windows y Servidor de Distribución de Software).
- **DMZ:** Es la zona donde se aloja el servidor web corporativo, accesible de forma controlada desde la LAN e Internet únicamente por HTTPS en el puerto 443.
- **WAN:** Es el enlace punto a punto entre pfSense y el router ISP que establece la conexión a Internet. 

### Dispositivo de control de acceso
Se decidió usar un router con pfSense como dispositivo central de control de acceso por su capacidad de cumplir simultáneamente las funciones de firewall stateful, router inter-zona, NAT y proxy de filtrado de contenido en un solo dispositivo. No requiere dispositivos adicionales para cumplir con los requerimientos 1, 2 y 3 establecidos. 

### Cumplimiento de requerimientos
- **R1 (Segmentación de la red en zonas de seguridad diferenciadas):** La red se divide, como se mencionó anteriormente, en LAN, Zona Interna y DMZ, siendo el router con pfSense el único punto de comunicación entre zonas, garantizando que ninguna se pueda acceder desde otra sin una regla implementada.
- **R2 (Control de acceso a los recursos):** pfSense aplica reglas que permiten la administración de los servidores únicamente por SSH (puerto 22) para el servidor Linux y RDP (puerto 3389) para el servidor Windows, bloqueando explícitamente cualquier otro protocolo de administración remota.
- **R3 (Acceso restringido y filtrado a Internet desde la LAN):** El servicio de Squid Proxy configurado en modo transparente intercepta todo el tráfico HTTP y HTTPS de la zona LAN. SquidGuard aplica un filtro por categorías de contenido, bloqueando sitios no autorizados sin requerir configuración en los equipos cliente.
- **R4 (Plataforma de equipos clientes y servidores):** Los equipos cliente de empleados usan Windows 10/11 y los de soporte técnico usan Linux Debian. Los servidores usan Windows Server o Linux Debian, dependiendo de los servicios que cubran.
- **R5 (Autenticación centralizada y políticas de acceso por rol):** El servidor con Windows Server 2022, con AD DS centraliza la autenticación de todos los usuarios mediante Kerberos, unidades organizativas por rol y GPOs para políticas diferenciadas por rol (Los usuarios normales tienen restringido CMD, Panel de Control e instalación de software, mientras que el grupo de soporte técnico puede instalar software y desbloquear cuentas). 
- **R6 (Distribución de software autorizado):** El servidor de Distribución de Software con Linux Debian 12 expone el repositorio de software mediante Samba (SMB) y vsftpd (FTP), restringiendo el acceso al grupo de Soporte Técnico mediante integración con AD DS. pfSense bloquea los puertos 445 y 21 para la VLAN 10 (Empleados generales).
- **R7 (Servidor web corporativo en la DMZ):** El servidor Nginx en la zona DMZ aloja el portal rrttsm.net accesible por HTTPS puerto 443. El DNS del servidor con Windows Server resuelve el dominio internamente sin exponer ningún servicio DNS en la DMZ.

