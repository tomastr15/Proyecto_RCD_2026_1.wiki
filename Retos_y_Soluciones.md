### Rediseño de las VLANs

**Causa:** Para implementar VLANs diferenciadas entre empleados y soporte técnico dentro del bloque `/18` asignado a la LAN, se requería dividir el rango en subredes. Sin embargo, dado que las subredes deben definirse en potencias de 2, la división más cercana resultaba en dos bloques de aproximadamente 8.190 hosts cada uno, lo cual era insuficiente para los ~9.000 empleados proyectados con crecimiento del 30%.

**Solución:** Se optó por no segmentar la LAN en subredes separadas por VLAN, manteniendo el bloque completo `10.10.0.0/18` como una sola red. En su lugar, se definió por convención que el rango `10.10.63.101–10.10.63.254` al final del bloque queda reservado para los equipos de soporte técnico con IPs estáticas, mientras que el rango `10.10.0.2–10.10.63.100` se asigna dinámicamente a empleados por DHCP. Esto también permite escalabilidad en caso de agregar más segmentos o requerir más empleados de un tipo u otro. El control de acceso diferenciado se implementa en pfSense mediante un alias que identifica el rango de soporte, permitiendo aplicar reglas de firewall específicas para ese grupo sin necesidad de reestructurar el direccionamiento.

### pfSense no conectaba a servidores Netgate (Capa de Red)

**Causa:** Durante la configuración inicial de pfSense, la interfaz WAN fue configurada con una dirección IP estática. Sin embargo, el rango de IPs asignado no era compatible con el rango NAT que VMware utiliza internamente para el adaptador NAT, lo que impedía que pfSense estableciera conectividad con el exterior y por tanto no podía acceder a los repositorios de Netgate para instalar paquetes.

**Solución:** Se cambió la configuración de la interfaz WAN de IP estática a modo DHCP, permitiendo que VMware asigne automáticamente una dirección IP dentro de su rango NAT. Con este cambio pfSense obtuvo conectividad a Internet correctamente y pudo acceder a los repositorios de Netgate sin problemas.

### DNS no respondía desde PC-Empleados (Capa de Aplicación)

**Causa:** Al configurar las reglas de firewall en pfSense, la regla "Bloquear LAN a Interna" fue colocada antes que las reglas que permiten tráfico específico hacia la Zona Interna, como DNS (puerto 53), Kerberos (puerto 88) y LDAP (puerto 389). Dado que pfSense evalúa las reglas en orden descendente y aplica la primera que coincide, todo el tráfico de la LAN hacia la Zona Interna era descartado por la regla de bloqueo antes de ser evaluado por las reglas de permiso. Esto causó que los equipos cliente no pudieran resolver nombres de dominio ni autenticarse en Active Directory.

**Solución:** Se movió la regla "Bloquear LAN a Interna" al final de la lista de reglas de la interfaz LAN, asegurando que pfSense evalúe primero todas las reglas de permiso específicas antes de aplicar el bloqueo general. Con este cambio el tráfico comenzó a fluir correctamente hacia el Windows Server y los equipos pudieron unirse al dominio.

### Kerberos fallaba en PC-Soporte (Capa de Aplicación)

**Causa:** Kerberos, el protocolo de autenticación de Active Directory, requiere que la diferencia de tiempo entre el controlador de dominio y los equipos cliente sea menor a 5 minutos. Las VMs tenían relojes desincronizados entre sí porque cada una tomaba la hora de forma independiente sin una fuente de tiempo común. Cuando PC-Soporte intentaba autenticarse contra el Windows Server, Kerberos detectaba la diferencia de tiempo y rechazaba la autenticación, impidiendo la unión al dominio.

**Solución:** Se configuró pfSense como servidor NTP central de la red, sincronizando su reloj con servidores externos (0.pool.ntp.org y 1.pool.ntp.org). Luego se configuró el Windows Server para sincronizar su hora con pfSense mediante el comando w32tm, y finalmente PC-Soporte fue configurado para sincronizar con pfSense mediante systemd-timesyncd apuntando a 10.10.0.1. Con todos los dispositivos sincronizados con la misma fuente de tiempo, Kerberos funcionó correctamente.

### Debian sin internet para instalar paquetes (Capa de Red)

**Causa:** Las VMs de Debian (servidor de archivos y servidor web) fueron creadas con sus interfaces de red conectadas únicamente a los LAN Segments de VMware correspondientes a su zona (internal_net y dmz_net respectivamente). Estas redes internas no tienen salida a Internet por diseño, ya que el tráfico hacia Internet debe pasar por pfSense. Sin embargo, durante la fase de instalación de paquetes como Samba, vsftpd y Nginx, las VMs necesitaban acceso temporal a Internet para descargar los paquetes desde los repositorios de Debian, acceso que no estaba disponible a través de pfSense en ese momento.

**Solución:** Se agregó temporalmente un segundo adaptador de red en modo NAT de VMware a cada VM de Debian durante la instalación de paquetes. Este adaptador proporcionó salida directa a Internet sin pasar por pfSense. Una vez instalados todos los paquetes necesarios, el adaptador NAT temporal fue desconectado y eliminado, dejando la VM únicamente con su interfaz de red en la zona correspondiente según el diseño de la arquitectura.

### SquidGuard no bloquea HTTPS (Capa de Aplicación)

**Causa:** SquidGuard opera inspeccionando las URLs y dominios de las solicitudes HTTP. Sin embargo, el tráfico HTTPS está cifrado mediante TLS, por lo que SquidGuard no puede inspeccionar el contenido ni la URL completa de las solicitudes HTTPS sin realizar una intercepción del cifrado. Esto significa que los sitios de categorías bloqueadas que usan HTTPS pueden ser accedidos aunque estén en la lista negra, ya que SquidGuard solo ve la dirección IP de destino pero no el dominio ni la URL.

**Solución:** Para el alcance del proyecto se dejó el filtrado a nivel de categorías HTTP, que sí funciona correctamente con SquidGuard. Para implementar el bloqueo completo de HTTPS se requeriría configurar SSL Bump en Squid, que realiza una intercepción del tráfico HTTPS generando certificados dinámicos. Sin embargo esto requiere instalar el certificado de la autoridad certificadora de Squid en cada equipo cliente para evitar advertencias de seguridad, lo cual está fuera del alcance de la implementación actual pero se propone como mejora futura.