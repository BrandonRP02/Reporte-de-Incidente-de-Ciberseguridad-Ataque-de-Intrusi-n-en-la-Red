# Reporte de Incidente de Ciberseguridad: Ataque de Intrusión en la Red

## Sección 1: Identificación del Ataque
* **Nombre del ataque:** Ataque de Inundación SYN (SYN Flood), el cual es una forma de ataque de Denegación de Servicio (DoS).

## Sección 2: Análisis del Incidente y Mecanismo del Ataque
* **Descripción del ataque:** Un ataque de inundación SYN explota el proceso normal de establecimiento de conexiones TCP, conocido como el "saludo de tres vías" (3-way handshake). El atacante envía intencionalmente un volumen masivo de paquetes de sincronización (SYN) al servidor objetivo, pero nunca responde con el paquete de confirmación final (ACK) necesario para establecer la conexión.
* **Impacto en la red y funcionamiento:** El servidor web de la organización procesa estas peticiones maliciosas reservando recursos de memoria para cada una y respondiendo con un SYN-ACK. Estas conexiones quedan en un estado "semi-abierto". Al recibir este tráfico de forma continua, la tabla de conexiones del servidor se llena por completo. Al agotar sus recursos, el servidor se vuelve incapaz de responder a las peticiones TCP legítimas, lo que provoca que la página web no cargue y devuelva el error de "tiempo de espera de conexión" que experimentaron los empleados.

## Sección 3: Consecuencias y Remediación Estratégica
* **Consecuencias del ataque:** La interrupción total del portal de ventas interno detiene la capacidad de los empleados para buscar paquetes vacacionales, generando una pérdida inmediata de productividad operativa y una potencial pérdida de ingresos. A nivel técnico, provoca una degradación severa en el rendimiento del hardware del servidor web.
* **Evaluación de la mitigación actual:** Bloquear la dirección IP de origen en el cortafuegos es una contención temporal ineficaz a largo plazo. Un actor malicioso puede utilizar la falsificación de IP (IP Spoofing) para enmascarar su origen y eludir fácilmente esta regla estática.
* **Recomendaciones de seguridad (Prevención futura):**
    * **Habilitar SYN Cookies:** Configurar el sistema operativo del servidor o el firewall para usar SYN Cookies, lo que permite diferir la asignación de recursos del sistema hasta que se verifique la legitimidad del apretón de manos TCP.
    * **Limitación de Tasa (Rate Limiting):** Configurar el cortafuegos perimetral para limitar el umbral de conexiones TCP semi-abiertas que se pueden mantener simultáneamente desde un mismo origen.
    * **Implementar IPS/IDS:** Desplegar un Sistema de Prevención de Intrusiones con capacidad para identificar y bloquear automáticamente patrones anómalos de tráfico TCP dirigidos a los servidores de la infraestructura.
