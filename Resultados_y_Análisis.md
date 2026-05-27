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
> En la implementación de la red se reestructuró las VLANs a el mismo segmento de red para la LAN debido a que dividirla en 2 deja muchos hosts para Soporte y no suficientes para Empleados, asi que se reservaron espacios en el final del rango para Soporte, administrados con reglas de Firewall para acceso.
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

## 3. Montaje, configuración y validación de la topología virtualizada

Se implementó la infraestructura de red en VMware Workstation, utilizando LAN Segments 
como switches virtuales independientes por zona.

### 3.1 Entorno virtualizado

Se crearon cuatro redes virtuales en VMware:
- `lan_net` → LAN
- `internal_net` → Zona Interna
- `dmz_net` → DMZ
- Adaptador NAT de VMware → WAN


### 3.2 pfSense — Instalación y configuración

**Creación de la VM:**
- SO: FreeBSD 64-bit
- RAM: 1 GB, Disco: 20 GB
- 4 adaptadores de red:
  - Adaptador 1: NAT (WAN)
  - Adaptador 2: LAN Segment `lan_net`
  - Adaptador 3: LAN Segment `internal_net`
  - Adaptador 4: LAN Segment `dmz_net`

**Instalación:**
- Bootear desde ISO pfSense CE
- Seleccionar: Install → Auto (UFS) → Entire Disk → MBR → Finish → Commit
- Desconectar ISO antes de reiniciar

**Asignación de interfaces (consola):**
<img width="1289" height="747" alt="image" src="https://github.com/user-attachments/assets/2c9901fe-fcea-4aef-843e-e054c6adc8e6" />
```
VLANs: n
WAN: em0
LAN: em1
OPT1: em2
OPT2: em3
Confirmar: y
```

**Configuración de IPs:**
```
WAN: modo DHCP (para conectividad con NAT de VMware)
```

LAN:
```
IP: 10.10.0.1
Subnet: 18
DHCP: Start 10.10.0.2 — End 10.10.0.100
```

OPT1 (Zona Interna):
```
IP: 10.10.64.1
Subnet: 27
DHCP: no
```


OPT2 (DMZ):
```
IP: 10.10.64.33
Subnet: 27
DHCP: no
```

**Habilitación de OPT1 y OPT2 (GUI):**
- Interfaces → OPT1 → Enable, Description: Interna, IP: 10.10.64.1/27 → Save → Apply
- Interfaces → OPT2 → Enable, Description: DMZ, IP: 10.10.64.33/27 → Save → Apply

### 3.3 Reglas de Firewall

**Reglas LAN (Firewall → Rules → LAN):**

| Protocolo | Source | Destino | Puerto | Descripción |
|---|---|---|---|---|
| TCP/UDP | LAN subnets | 10.10.64.2 | 53 | DNS a Windows Server |
| TCP | LAN subnets | 10.10.64.2 | 3389 (MS RDP) | RDP Windows Server |
| TCP | LAN subnets | OPT1 subnets | 22 (SSH) | SSH administración servidores |
| TCP | Soporte | 10.10.64.3 | 21 (FTP) | Soporte a FTP servidor archivos |
| TCP | Soporte | 10.10.64.3 | 445 (MS DS) | Soporte a SMB servidor archivos |
| TCP/UDP | LAN subnets | 10.10.64.2 | 88 | Kerberos AD |
| TCP | LAN subnets | 10.10.64.34 | 443 (HTTPS) | LAN a DMZ HTTPS |
| TCP/UDP | LAN subnets | 10.10.64.2 | 389 (LDAP) | LDAP Active Directory |
| TCP/UDP | LAN subnets | 10.10.64.2 | 135 | RPC Active Directory |
| TCP/UDP | LAN subnets | 10.10.64.2 | 636 (LDAP/S) | LDAPS |
| TCP | LAN subnets | 10.10.64.2 | 464 | Kerberos password |
| TCP | LAN subnets | 10.10.64.2 | 3268 | Global Catalog |
| TCP | LAN subnets | 10.10.64.34 | 80 (HTTP) | Bloquear HTTP a DMZ |
| Block IPv4 | LAN subnets | OPT1 subnets | * | Bloquear LAN a Interna |

<img width="954" height="619" alt="image" src="https://github.com/user-attachments/assets/7b7fbdbe-097a-465c-821d-1c97814e54ba" />

<img width="976" height="499" alt="image" src="https://github.com/user-attachments/assets/b089816d-72a5-4b4c-a4b5-b6b7b098da9a" />

**Alias Soporte:** Firewall → Aliases → Name: Soporte, Type: Host, Rango: 10.10.63.200–10.10.63.254

**Reglas OPT1 (Zona Interna):**

| Protocolo | Source | Destino | Puerto | Descripción |
|---|---|---|---|---|
| TCP/UDP | OPT1 subnet | LAN subnet | 53 | DNS a LAN |
| UDP | OPT1 subnet | any | 67 | DHCP |
| UDP | 10.10.64.2 | any | 53 | DNS Windows Server a internet |
| Block IPv4 | OPT1 subnet | any | * | Bloquear Interna a internet |

<img width="1050" height="395" alt="image" src="https://github.com/user-attachments/assets/69be29ea-277a-498e-a7ac-fe53e6d96902" />

**Reglas OPT2 (DMZ):**

| Protocolo | Source | Destino | Puerto | Descripción |
|---|---|---|---|---|
| TCP | OPT2 subnet | any | 443 | DMZ HTTPS a internet |
| Block IPv4 | OPT2 subnet | any | * | Bloquear resto DMZ |

<img width="866" height="151" alt="image" src="https://github.com/user-attachments/assets/87e6e9cc-dcf6-4c10-9506-8cdfbbf6d4c8" />

**Reglas WAN:**

| Protocolo | Source | Destino | Puerto | Descripción |
|---|---|---|---|---|
| TCP | any | 10.10.64.34 | 443 | Internet a DMZ HTTPS |

<img width="967" height="434" alt="image" src="https://github.com/user-attachments/assets/d5b52a3e-ee0d-40e5-a0f1-37ff382c2eb2" />

### 3.4 Squid Proxy y SquidGuard

**Instalación:**
- System → Package Manager → Available Packages
- Instalar: `squid` y `squidguard`

**Configuración Squid (Services → Squid Proxy Server → General):**
```
Enable Squid Proxy: ✓
Proxy Interface: LAN
Proxy Port: 3128
Allow Users on Interface: ✓
Transparent HTTP Proxy: ✓
Hard Disk Cache Size: 100
Memory Cache Size: 64
```

**Configuración SquidGuard**
```
Enable: ✓
Blacklist: ✓
Blacklist URL: http://dsi.ut-capitole.fr/blacklists/download/blacklists.tar.gz
```
<img width="1410" height="850" alt="image" src="https://github.com/user-attachments/assets/63ae2914-3eb3-418c-bd56-a432360cb3fb" />
<img width="1279" height="851" alt="image" src="https://github.com/user-attachments/assets/f85942a7-3083-4c96-b76f-50fda5f2b608" />

- Descargar blacklist: pestaña Blacklist → Download
- En Common ACL marcar como block:
  - blk_blacklists_adult
  - blk_blacklists_gambling
  - blk_blacklists_malware
  - blk_blacklists_remote-control
  - blk_blacklists_mixed_adult
  - blk_blacklists_phishing
  - blk_blacklists_warez
- Default access: allow → Save → Apply

**NTP (Services → NTP):**
```
Enable: ✓
Interfaces: LAN, OPT1, OPT2
Time Servers: 0.pool.ntp.org, 1.pool.ntp.org
Timezone: America/Bogota
```

### 3.5 Windows Server 2022

**Creación de la VM:**
- SO: Windows Server 2022
- RAM: 4 GB, Disco: 60 GB, 4 cores
- Network Adapter: LAN Segment `internal_net`
- Versión: Windows Server 2022 Standard Evaluation (Desktop Experience)
- Tipo instalación: Personalizada

<img width="1122" height="416" alt="image" src="https://github.com/user-attachments/assets/f0a26fac-4b86-4a56-b97a-80399d7182da" />

**IP estática:**
```
IP: 10.10.64.2
Mask: 255.255.255.224
Gateway: 10.10.64.1
DNS: 127.0.0.1
```

**Active Directory Domain Services:**
- Server Manager → Agregar roles → AD DS → Instalar
- Promover a controlador de dominio
- Nuevo bosque: `rrttsm.net`
- Functional level: Windows Server 2016
- DSRM Password: Chinche123

**DHCP — Ámbito LAN_Empleados:**
- Agregar rol: Servidor DHCP → Instalar → Completar configuración
- Herramientas → DHCP → IPv4 → Nuevo ámbito:
```
Nombre: LAN_Empleados
Start: 10.10.0.2
End: 10.10.0.100
Mask: 255.255.192.0
Gateway: 10.10.0.1
DNS: 10.10.64.2
```
<img width="1008" height="723" alt="image" src="https://github.com/user-attachments/assets/6eccafd1-f2a3-4246-910f-270c3032a487" />

**DNS:**
- Herramientas → DNS → Zonas de búsqueda directa → rrttsm.net
- Nuevo host (A): www → 10.10.64.34
- Nuevo host (A): (vacío) → 10.10.64.34
- Reenviadores: 8.8.8.8 y 8.8.4.4

<img width="851" height="527" alt="image" src="https://github.com/user-attachments/assets/6fe3a901-5bce-42a4-a328-69a9863aba25" />


<img width="428" height="195" alt="image" src="https://github.com/user-attachments/assets/dbfbb6e0-d632-44fd-b412-9497f0a11fcc" />


<img width="302" height="394" alt="image" src="https://github.com/user-attachments/assets/6b999b7a-a909-4a01-94cd-6dcdc5393ff7" />

**Sincronización NTP con pfSense:**
```cmd
w32tm /config /manualpeerlist:"10.10.0.1" /syncfromflags:manual /reliable:YES /update
net stop w32tm && net start w32tm
w32tm /resync
```

**Unidades organizativas y usuarios:**
- Herramientas → Usuarios y equipos de Active Directory → rrttsm.net
- Crear OU: Empleados
- Crear OU: Soporte
- Usuario en Empleados: SOQTomi (Tomás Trujillo) / Chinche123.
- Usuario en Soporte: Kuwu (Karolh Eskibidi) / Chinche123.

<img width="1026" height="730" alt="image" src="https://github.com/user-attachments/assets/22423268-9a2f-4956-ad32-55e3a0acb8a8" />

**GPO Empleados:**
- Herramientas → Administración de directivas de grupo
- Crear GPO en OU Empleados: GPO_Empleados
  - Deshabilitar CMD: Config. usuario → Plantillas admin. → Sistema → Impedir acceso al símbolo del sistema → Habilitada
  - Deshabilitar Panel de Control: Config. usuario → Plantillas admin. → Panel de control → Prohibir acceso → Habilitada
  - Restricción instalación: Config. equipo → Plantillas admin. → Componentes Windows → Windows Installer → Impedir instalación desde medios externos → Habilitada

<img width="1013" height="702" alt="image" src="https://github.com/user-attachments/assets/8cc37e39-9133-454a-91e7-2373e9b92d09" />

**GPO Seguridad Global:**
- Crear GPO en dominio rrttsm.net: GPO_Seguridad_Global
  - Longitud mínima contraseña: 10 caracteres
  - Complejidad: Habilitada
  - Bloqueo tras 3 intentos: Umbral = 3, Duración = 0 (desbloqueo manual)
  - Cuenta invitado: Deshabilitada

### 3.6 Linux Debian 12 — Servidor de Archivos

**Creación de la VM:**
- SO: Linux Debian 12 (netinst)
- RAM: 1 GB, Disco: 20 GB
- Network Adapter: LAN Segment `internal_net`
- Hostname: debian-archivos, Domain: rrttsm.net
- IP: 10.10.64.3/27, Gateway: 10.10.64.1, DNS: 10.10.64.2

<img width="513" height="356" alt="image" src="https://github.com/user-attachments/assets/675663d1-dba1-4cb9-9dc0-c97404fdff22" />

<img width="792" height="578" alt="image" src="https://github.com/user-attachments/assets/dd682d29-3620-4f6b-a1dd-d435264658a4" />

**Instalación Samba y vsftpd:**
Agregar repositorio y instalar:
```bash
echo "deb http://deb.debian.org/debian bookworm main" >> /etc/apt/sources.list
apt-get update
apt-get install samba vsftpd -y
```

**Configuración Samba (/etc/samba/smb.conf):**
[Software]
path = /srv/samba/software
browseable = yes
read only = no
valid users = @soporte

**Configuración vsftpd (/etc/vsftpd.conf):**
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES

<img width="1186" height="857" alt="image" src="https://github.com/user-attachments/assets/d3182323-801a-46a0-9e27-88770e56a5fb" />

**Creación de carpeta, usuario y permisos:**
```bash
mkdir -p /srv/samba/software
groupadd soporte
useradd -m Kuwu
usermod -aG soporte Kuwu
smbpasswd -a Kuwu
chown -R Kuwu:soporte /srv/samba/software/
chmod -R 770 /srv/samba/software/
systemctl restart smbd
systemctl restart vsftpd
```

**Instalador de prueba:**
```bash
dd if=/dev/zero of=/srv/samba/software/software-prueba.exe bs=1M count=10
```

### 3.7 Linux Debian 12 — Servidor Web (DMZ)

**Creación de la VM:**
- SO: Linux Debian 12 (netinst)
- RAM: 1 GB, Disco: 20 GB
- Network Adapter 1: LAN Segment `dmz_net`
- Network Adapter 2: NAT (temporal para instalación, retirar después)
- Hostname: debian-nginx, Domain: rrttsm.net
- IP ens33: 10.10.64.34/27, Gateway: 10.10.64.33, DNS: 10.10.64.2

<img width="792" height="578" alt="image" src="https://github.com/user-attachments/assets/0c05a4e7-397a-4e8e-a221-04d0047e5977" />

**Instalación de Nginx:**
```bash
echo "deb http://deb.debian.org/debian bookworm main" >> /etc/apt/sources.list
# Activar ruta internet por adaptador NAT temporal:
dhclient ens34
ip route del default
ip route add default via 192.168.216.2 dev ens34
apt-get update
apt-get install nginx -y
```

**Página Corporativa:**
```bash
mkdir -p /var/www/rrttsm
echo "<html><body><h1>SurConnect IT Solutions</h1><p>Portal Corporativo rrttsm.net</p></body></html>" > /var/www/rrttsm/index.html
```

**Certificado SSL autofirmado:**
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/rrttsm.key \
  -out /etc/nginx/ssl/rrttsm.crt
```

**Configuración del sitio (/etc/nginx/sites-available/rrttsm):**
```nginx
server {
    listen 443 ssl;
    server_name rrttsm.net www.rrttsm.net;
    root /var/www/rrttsm;
    index index.html;
    ssl_certificate /etc/nginx/ssl/rrttsm.crt;
    ssl_certificate_key /etc/nginx/ssl/rrttsm.key;
}
```

<img width="1355" height="125" alt="image" src="https://github.com/user-attachments/assets/a152202a-7145-4681-b2cd-2be578f0e3b2" />

```bash
ln -s /etc/nginx/sites-available/rrttsm /etc/nginx/sites-enabled/rrttsm
nginx -t
systemctl restart nginx
```

### 3.8 PC Empleados — Windows 11

**Creación de la VM:**
- SO: Windows 11 Pro
- RAM: 4 GB, Disco: 64 GB, 2 cores
- Network Adapter: LAN Segment `lan_net`
- Tipo: Uso profesional, sin cuenta Microsoft

<img width="615" height="490" alt="image" src="https://github.com/user-attachments/assets/31debfb8-3310-43f6-a71a-da64e5fd138e" />

<img width="1040" height="775" alt="image" src="https://github.com/user-attachments/assets/5d417b75-33b8-44d4-a910-530330ba4ffe" />

<img width="379" height="425" alt="image" src="https://github.com/user-attachments/assets/518e2273-7249-4057-b713-999ad026986a" />

<img width="691" height="497" alt="image" src="https://github.com/user-attachments/assets/d8a701e3-cd08-491e-a7c8-166eb420e5bb" />

**Unión al Dominio:**
- Sistema → Dominio o grupo de trabajo → Cambiar → Dominio: rrttsm.net
- Credenciales: Administrator / Chinche123.
- DNS configurado: 10.10.64.2 (manual)
- Reiniciar y entrar como RRTTSM\SOQTomi

<img width="725" height="529" alt="image" src="https://github.com/user-attachments/assets/87076267-d6a0-4226-95cf-bd88c64689d7" />

<img width="297" height="345" alt="image" src="https://github.com/user-attachments/assets/6d6fcc2e-91cd-490a-9476-cb9b1c4496b5" />

**Verificación de GPOs:**
```cmd
gpresult /r
```
- CMD bloqueado ✓
- Panel de Control bloqueado ✓

### 3.9 PC Soporte — Debian 12

**Creación de la VM:**
- SO: Linux Debian 12
- RAM: 2 GB, Disco: 20 GB
- Network Adapter: LAN Segment `lan_net`
- Hostname: pc-soporte, Domain: rrttsm.net
- IP estática: 10.10.63.254/18, Gateway: 10.10.0.1

<img width="805" height="614" alt="image" src="https://github.com/user-attachments/assets/2f14334a-56ab-47fb-a409-353a2915fab0" />

**Instalación Entorno Gráfico:**
```bash
echo "deb http://deb.debian.org/debian bookworm main" >> /etc/apt/sources.list
apt-get update
apt-get install gnome-core -y
systemctl start gdm3
```

**Unión al dominio AD:**

```bash
apt-get install realmd sssd sssd-tools adcli packagekit krb5-user -y
# Realm: RRTTSM.NET, KDC: 10.10.64.2
realm join rrttsm.net -U Administrator  # Contraseña: Chinche123.
```

<img width="899" height="432" alt="image" src="https://github.com/user-attachments/assets/ccc5625e-04c8-4bc3-94df-93d09ca90e1a" />

<img width="748" height="263" alt="image" src="https://github.com/user-attachments/assets/e44fd75e-8ecd-4c47-b396-9d5cd0bff5c8" />

**Configuración /etc/sssd/sssd.conf:**
```ini
[sssd]
domains = rrttsm.net

<img width="689" height="272" alt="image" src="https://github.com/user-attachments/assets/8889c8a3-d667-4878-a435-22449bbf7e55" />

[domain/rrttsm.net]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = RRTTSM.NET
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/%u@%d
ad_domain = rrttsm.net
use_fully_qualified_names = False
ldap_id_mapping = True
access_provider = ad
```

```bash
echo "session required pam_mkhomedir.so" >> /etc/pam.d/common-session
systemctl restart sssd
```

**Sincronización de hora (crítico para Kerberos):**
```bash
timedatectl set-ntp false
timedatectl set-ntp true
nano /etc/systemd/timesyncd.conf
# Agregar: NTP=10.10.0.1
systemctl restart systemd-timesyncd
```

**Verificación acceso SMB:**
```bash
apt-get install smbclient -y
smbclient //10.10.64.3/Software -U Kuwu
# ls → muestra software-prueba.exe ✓
```

<img width="486" height="75" alt="image" src="https://github.com/user-attachments/assets/628ec2a0-1926-43e2-83fa-524a18d733e0" />

<img width="643" height="182" alt="image" src="https://github.com/user-attachments/assets/7163ffe9-3eee-4043-9b92-38d9fea6e242" />

### 3.10 Tabla de verificaciones

| Prueba | Resultado |
|---|---|
| Portal https://rrttsm.net desde LAN | ✓ |
| Portal https://www.rrttsm.net desde LAN | ✓ |
| CMD bloqueado para SOQTomi | ✓ |
| Panel de Control bloqueado para SOQTomi | ✓ |
| SMB desde PC-Soporte a servidor archivos | ✓ |
| Login dominio en PC-Soporte (Kuwu) | ✓ |
| Login dominio en PC-Empleados (SOQTomi) | ✓ |
| Ping de LAN a DMZ | ✓ |
| Ping de LAN a Zona Interna | ✓ |

Acceso Bloqueado a CMD para SOQTomi:

<img width="1004" height="715" alt="image" src="https://github.com/user-attachments/assets/215ae05a-da2f-4047-9867-48ca983c34a4" />

Panel de Control bloqueado para SOQTomi:

<img width="998" height="745" alt="image" src="https://github.com/user-attachments/assets/033eef55-ee3e-4e45-b680-7af0847f3bc9" />

Ping de LAN a DMZ:

<img width="1020" height="614" alt="image" src="https://github.com/user-attachments/assets/e01645b8-1663-4ae2-baf7-114527517bbc" />

Ping de LAN a Zona Interna:

<img width="954" height="262" alt="image" src="https://github.com/user-attachments/assets/62f7fb7d-c085-42e9-b29a-a4db70ede86c" />


## 4. Validación de políticas de acceso por rol (R5)

<img width="752" height="523" alt="image" src="https://github.com/user-attachments/assets/baed1873-39ae-45a0-aaed-c0676b5ac57a" />

Se verificó el correcto funcionamiento de cada política definida en R5 para un usuario 
normal (SOQTomi — OU Empleados) y un usuario de soporte técnico (Kuwu — OU Soporte).

### GPO_Empleados — Usuario normal (SOQTomi)

- **CMD deshabilitado:** Configuración de usuario → Plantillas administrativas → Sistema → 
Impedir acceso al símbolo del sistema → Habilitada
- **Panel de Control deshabilitado:** Configuración de usuario → Plantillas administrativas → 
Panel de control → Prohibir acceso → Habilitada
- **Restricción de instalación de software:** Configuración de equipo → Plantillas administrativas → 
Componentes Windows → Windows Installer → Impedir instalación desde medios externos → Habilitada

<img width="1004" height="715" alt="image" src="https://github.com/user-attachments/assets/215ae05a-da2f-4047-9867-48ca983c34a4" /> 

<img width="998" height="745" alt="image" src="https://github.com/user-attachments/assets/033eef55-ee3e-4e45-b680-7af0847f3bc9" />

### GPO_Seguridad_Global — Todos los usuarios

- **Longitud mínima de contraseña:** 10 caracteres
- **Complejidad habilitada:** mayúsculas, minúsculas, números y caracteres especiales
- **Bloqueo de cuenta:** umbral de 3 intentos fallidos, duración 0 (desbloqueo manual por soporte)
- **Cuenta de invitado:** deshabilitada

**Verificación mediante gpresult:**
```cmd
gpresult /r
```
<img width="664" height="435" alt="image" src="https://github.com/user-attachments/assets/1288c132-1667-4a14-8b76-e6fde8888bb1" />

## 5. Validación del acceso al servidor web (R7)

Se verificó el acceso al portal corporativo rrttsm.net desde equipos de la LAN y se 
documentaron los casos de acceso permitido y denegado según las reglas de pfSense.

### Acceso permitido
- Desde PC Empleados (LAN): https://rrttsm.net → portal carga correctamente ✓

<img width="784" height="220" alt="image" src="https://github.com/user-attachments/assets/4c09cfee-b0c3-4526-be58-902f542ec553" />

- Desde PC Empleados (LAN): https://www.rrttsm.net → portal carga correctamente ✓

### Acceso denegado
- Tráfico HTTP (puerto 80) hacia DMZ: bloqueado por pfSense ✓

<img width="807" height="459" alt="image" src="https://github.com/user-attachments/assets/97dad3d9-5fd0-4c05-a2fe-0dc830343d1a" />

---

## 6. Escenario de falla simulada

Se evaluó el comportamiento de la infraestructura ante el siguiente escenario: 
**reordenamiento incorrecto de reglas de firewall en pfSense**.

**Descripción del escenario:** Durante la configuración inicial, la regla 
"Bloquear LAN a Interna" se colocó antes que las reglas que permiten DNS (puerto 53), 
Kerberos (puerto 88) y LDAP (puerto 389). Esto causó que los equipos cliente no pudieran 
resolver nombres ni autenticarse en el dominio.

**Síntomas observados:**
- DNS no respondía desde PC Empleados
- Los equipos no podían unirse al dominio
- Kerberos fallaba con error de tiempo o de conectividad

**Causa raíz:** pfSense evalúa las reglas de firewall en orden descendente y aplica 
la primera que coincide. Al estar la regla de bloqueo antes que las reglas de permiso, 
todo el tráfico de LAN a Zona Interna era descartado antes de ser evaluado por las 
reglas específicas.

**Solución aplicada:** Mover la regla de bloqueo general al final de la lista de reglas 
de la interfaz LAN, asegurando que las reglas de permiso específicas sean evaluadas primero.

**Mejora propuesta:** Documentar el orden correcto de reglas antes de la implementación 
y verificar con capturas de paquetes en pfSense (Diagnostics → Packet Capture) que el 
tráfico fluye según el diseño antes de agregar la regla de bloqueo general.