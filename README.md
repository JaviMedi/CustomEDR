# CustomEDR

Sistema de monitorización de seguridad para Linux desarrollado en Bash. Permite detectar cambios en servicios del sistema, conexiones entrantes y modificaciones en las cuentas de usuario, enviando notificaciones automáticas mediante un bot de Telegram.

## Características

- **Monitorización de servicios:** Detecta cambios en el estado de los servicios gestionados por systemd (activación, detención, fallos, etc.).
- **Monitorización de conexiones:** Detecta nuevas conexiones entrantes en los puertos configurados.
- **Integridad de usuarios:** Detecta modificaciones en `/etc/passwd` y `/etc/shadow`.
- **Notificaciones Telegram:** Envía alertas automáticamente cuando se detectan cambios.
- **Exclusión de servicios:** Permite excluir servicios concretos de la monitorización.
- **Ejecución continua:** Realiza comprobaciones periódicas mediante un bucle de monitorización.

## Requisitos

- Sistema operativo Linux.
- Bash.
- systemd.
- curl.
- net-tools.
- Permisos de administrador (root).
- Bot de Telegram y Chat ID para las notificaciones.

## Instalación

Clonar el repositorio:

```bash
git clone git@github.com:JaviMedi/Monitor-Servicios.git
cd Monitor-Servicios
```

Dar permisos de ejecución:

```bash
chmod +x monitor_servicios.sh
```

Instalar el script:

```bash
sudo cp monitor_servicios.sh /usr/local/bin/
```

Configurar el token del bot de Telegram y el Chat ID antes de ejecutarlo.

## Configuración

El fichero de exclusiones se encuentra en:

```text
/etc/monitor_servicios.exclude
```

Para excluir un servicio de la monitorización:

```bash
sudo bash /usr/local/bin/monitor_servicios.sh --exclude nombre_servicio.service
```

Los datos de referencia utilizados para detectar cambios se almacenan en:

```text
/var/lib/monitor/
```

## Ejecución

Ejecutar manualmente:

```bash
sudo /usr/local/bin/monitor_servicios.sh
```

El script está preparado para ejecutarse continuamente y puede integrarse con systemd para iniciarse automáticamente durante el arranque del sistema.
Vincularlo a un daemon es la forma recomendada de utilización

## Notificaciones

Las alertas se envían mediante Telegram cuando se detectan:

- Cambios en el estado de los servicios.
- Nuevas conexiones entrantes.
- Modificaciones en las cuentas de usuario.
- Cambios en los ficheros de contraseñas del sistema.

## Tecnologías

- GNU/Linux
- Bash Scripting
- systemd
- Telegram Bot API
- curl
- netstat
- diff

## Estado del proyecto

En desarrollo. Se contemplan futuras mejoras, entre ellas:

- Monitorización de cambios en reglas de iptables y ebtables.
- Detección de modificaciones relevantes en los registros de SSH.
- Ampliación de los mecanismos de detección y notificación.

## Autor

**Javier Medina**

Proyecto personal de monitorización y detección de cambios en sistemas Linux.
