## Conclusiones

El desarrollo del proyecto permitió diseñar e implementar una infraestructura de red empresarial segmentada que resuelve los cinco problemas identificados por el Gerente de TI de SurConnect IT Solutions. A través de la aplicación de conceptos de segmentación por zonas, control de acceso perimetral y autenticación centralizada, se logró construir una solución funcional que cumple con los requerimientos R1 a R7 establecidos en el enunciado.

El diseño de la zona LAN presentó un reto de direccionamiento que evidenció las limitaciones del subnetting clásico. Dividir la subred /18 en dos segmentos iguales mediante VLSM habría generado dos bloques de 8.190 hosts, insuficiente para los 9.000 empleados actuales con proyección de crecimiento del 30%. La solución adoptada fue mantener una única subred /18 y diferenciar los grupos por rango de IPs: los equipos de soporte técnico reciben IPs estáticas al final del rango, mientras que el resto queda disponible para los empleados vía DHCP. Este enfoque permite escalar ambos grupos sin reestructurar el esquema de direccionamiento, y pfSense aplica las políticas diferenciadas mediante un alias que identifica el rango de soporte técnico.

La implementación de pfSense como nodo central demostró ser una decisión acertada, ya que permitió consolidar las funciones de firewall, router, NAT y proxy de filtrado de contenido en una sola máquina virtual, reduciendo la complejidad del entorno virtualizado sin sacrificar funcionalidad. La integración de Active Directory con los equipos cliente Windows y Linux evidenció la importancia de una fuente de autenticación centralizada para gestionar políticas de acceso diferenciadas por rol de forma consistente y escalable.

Los retos encontrados durante la implementación, particularmente el orden de las reglas de firewall y la sincronización de tiempo para Kerberos, reforzaron la comprensión práctica de cómo los protocolos de red interactúan entre sí y la importancia de planificar el orden de configuración antes de implementar. Estos problemas también evidenciaron que el diseño teórico y la implementación práctica requieren ajustes iterativos basados en el comportamiento real de los sistemas.

## Roles

- Alejandro: Encargado de la implementación y el montaje de las máquinas virtuales
- Simón: Apoyo técnico para la implementación del proyecto y solución de errores
- Tomás: Documentación del proyecto y desarrollo de la wiki

## Referencias

[1] VMware. (2024). *VMware Workstation Pro Documentation*. VMware. https://docs.vmware.com/en/VMware-Workstation-Pro/index.html

[2] Oracle. (2024). *VirtualBox User Manual*. Oracle Corporation. https://www.virtualbox.org/manual/

[3] Netgate. (2024). *pfSense Documentation*. Netgate. https://docs.netgate.com/pfsense/en/latest/

[4] Microsoft. (2024). *Active Directory Domain Services*. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/

[5] OpenLDAP Foundation. (2024). *OpenLDAP Administrator's Guide*. OpenLDAP Foundation. https://www.openldap.org/doc/admin26/

[6] Postel, J., & Reynolds, J. (1985). *File Transfer Protocol (FTP)* (RFC 959). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc959

[7] Samba Team. (2024). *Samba Documentation*. Samba. https://www.samba.org/samba/docs/

[8] Squid Project. (2024). *Squid Proxy Cache Documentation*. Squid. http://www.squid-cache.org/Doc/

[9] Nginx Inc. (2024). *Nginx Documentation*. Nginx. https://nginx.org/en/docs/

[10] Rekhter, Y., Moskowitz, B., Karrenberg, D., de Groot, G. J., & Lear, E. (1996). *Address Allocation for Private Internets* (RFC 1918). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc1918

[11] Egevang, K., & Francis, P. (1994). *The IP Network Address Translator (NAT)* (RFC 1631). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc1631

[12] Kent, S., & Seo, K. (2005). *Security Architecture for the Internet Protocol* (RFC 4301). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc4301

[13] Ylonen, T., & Lonvick, C. (2006). *The Secure Shell (SSH) Protocol Architecture* (RFC 4251). Internet Engineering Task Force. https://datatracker.ietf.org/doc/html/rfc4251