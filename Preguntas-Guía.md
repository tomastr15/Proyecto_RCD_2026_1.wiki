## Preguntas Guía — Sección de Procedimiento

### 5.1 ¿Cuántos hosts requiere cada zona considerando el crecimiento proyectado del 30%?

La LAN requiere 11.700 hosts, resultado de aplicar el 30% de crecimiento sobre los 9.000 empleados actuales. La Zona Interna y la DMZ no tienen un crecimiento directamente derivado del número de empleados sino de la cantidad de servicios que la organización necesite agregar, por lo que se dimensionaron con criterio de escalabilidad: ~20 hosts para la Zona Interna y ~20 hosts para la DMZ. El enlace WAN requiere exactamente 2 hosts por ser un enlace punto a punto.

### 5.1 ¿Qué prefijo de subred es el más eficiente para cada zona?

Se selecciona el prefijo más pequeño que cubra los hosts requeridos sin desperdiciar espacio innecesariamente:

- LAN: /18 — entrega 16.382 hosts útiles, suficiente para los 11.700 requeridos con margen de crecimiento adicional.
- Zona Interna: /27 — entrega 30 hosts útiles, suficiente para los ~20 requeridos.
- DMZ: /27 — entrega 30 hosts útiles, suficiente para los ~20 requeridos con margen para servicios adicionales.
- WAN: /30 — entrega exactamente 2 hosts útiles, estándar para enlaces punto a punto.

### 5.2 ¿Qué hipervisor se utilizó y por qué?

Se utilizó VirtualBox por ser una herramienta de virtualización de código abierto, gratuita y multiplataforma, referenciada directamente en las lecturas recomendadas del enunciado. Su funcionalidad de redes internas (Internal Network) permite crear switches virtuales independientes por zona, garantizando el aislamiento entre ellas a nivel de hipervisor sin depender de configuración de VLANs.

### 5.2 ¿Cómo se configuraron las redes virtuales para aislar cada zona?

Se crearon tres redes internas independientes en VirtualBox, una por cada zona: vlan-lan para la LAN, vlan-int para la Zona Interna y vlan-dmz para la DMZ. Cada red interna actúa como un switch de capa 2 puro. pfSense tiene una interfaz conectada a cada red interna, siendo el único punto de comunicación entre zonas. La interfaz WAN de pfSense se conecta a un adaptador NAT de VirtualBox que simula el Router ISP.

### 5.3 ¿En qué interfaz de pfSense se aplican las reglas para el tráfico originado en la LAN?

Las reglas para el tráfico originado en la LAN se aplican en la interfaz LAN de pfSense. En pfSense las reglas se aplican en la interfaz de entrada del tráfico, es decir, donde el paquete entra al firewall. Si el tráfico viene de un equipo de la LAN, entra por la interfaz LAN y las reglas de esa interfaz son las que lo controlan.

### 5.3 ¿En qué interfaz se aplican las reglas para el tráfico entrante desde Internet hacia la DMZ?

En la interfaz WAN de pfSense. El tráfico que llega desde Internet entra por la WAN, y las reglas de esa interfaz determinan qué puede pasar hacia la DMZ. Solo se permite tráfico entrante por el puerto 443 hacia la IP del servidor Nginx.

### 5.4 ¿Cómo se verifica que una GPO se está aplicando correctamente en un equipo cliente Windows?

Mediante el comando `gpresult /r` ejecutado en el equipo cliente, que muestra las políticas de grupo aplicadas al usuario y al equipo. También se puede usar `gpresult /h reporte.html` para generar un reporte detallado. Adicionalmente, el comando `gpupdate /force` fuerza la aplicación inmediata de las políticas sin esperar el ciclo automático.

### 5.6 ¿Debe el servidor DNS estar en la DMZ o en la Zona Interna?

En la Zona Interna. Si el servidor DNS estuviera en la DMZ quedaría expuesto a Internet, lo que lo haría vulnerable a ataques de transferencia de zona, envenenamiento de caché y reconocimiento de la infraestructura interna. Al ubicarlo en la Zona Interna solo es accesible desde la LAN y la Zona Interna, y pfSense controla explícitamente qué tráfico puede llegar a él.

### 5.6 ¿Qué implicaciones de seguridad tiene esta decisión?

Al mantener el DNS en la Zona Interna, la estructura de nombres de la red interna nunca es visible desde Internet. Un atacante externo no puede consultar el servidor DNS para descubrir qué hosts existen en la red ni sus direcciones IP. Adicionalmente, si el servidor web en la DMZ fuera comprometido, el atacante no tendría acceso directo al servidor DNS porque están en zonas separadas con reglas de firewall independientes.