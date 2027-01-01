# CustomEDR

Sistema de monitorización y respuesta ante eventos de seguridad para sistemas Linux, desarrollado en Bash.

CustomEDR permite supervisar servicios del sistema, detectar determinados cambios en la configuración y controlar conexiones de red. Además, incorpora un sistema de notificaciones y respuesta remota mediante Telegram.

## Características

### Monitorización del sistema
- Supervisión del estado de los servicios gestionados por systemd.
- Detección de altas, bajas y cambios de estado en los servicios.
- Exclusión de servicios mediante un fichero de configuración.
- Detección de cambios en los archivos `/etc/passwd` y `/etc/shadow`.
- Monitorización de conexiones TCP establecidas en los puertos configurados.

### Integración con Telegram
- Notificaciones automáticas ante eventos detectados.
- Recepción de comandos remotos.
- Restricción de comandos mediante identificación del usuario administrador.
- Comunicación mediante la API de Telegram, sin necesidad de abrir puertos entrantes.

### Gestión del firewall
CustomEDR incorpora un sistema de respuesta activa mediante `iptables`.

Permite:
- Bloquear direcciones IPv4 de forma remota.
- Desbloquear direcciones previamente bloqueadas.
- Consultar las direcciones IP bloqueadas.
- Mantener un registro persistente de los bloqueos.
- Restaurar automáticamente las reglas al iniciar el servicio.
- Evitar duplicar reglas cuando se reinicia CustomEDR sin reiniciar el equipo.

Los bloqueos se gestionan mediante una cadena específica de iptables:

`CUSTOMEDR_BLOCK`

Las reglas se aplican al tráfico entrante dirigido al propio equipo mediante la cadena INPUT.

## Requisitos

- Sistema operativo Linux.
- Bash.
- systemd.
- curl.
- jq.
- iptables.
- net-tools.
- Permisos de root.
- Bot de Telegram y grupo de administración.

Instalación de dependencias:

```bash
sudo apt update
sudo apt install curl jq iptables net-tools
```

## Instalación

Clonar el repositorio:

```bash
git clone git@github.com:JaviMedi/CustomEDR.git
cd CustomEDR
```

Instalar el script:

```bash
sudo cp monitor_servicios.sh /usr/local/bin/
sudo chmod +x /usr/local/bin/monitor_servicios.sh
```

Configurar las credenciales de Telegram y los parámetros del sistema antes de iniciar el servicio.

## Configuración

### Telegram

El sistema utiliza los siguientes parámetros:

- `TOKEN`: token del bot de Telegram.
- `CHAT_ID`: identificador del grupo de administración.
- `ADMIN_ID`: identificador numérico del administrador autorizado.

El token debe mantenerse protegido y fuera del repositorio.

### Exclusión de servicios

Los servicios que no deben supervisarse se almacenan en:

```text
/etc/monitor_servicios.exclude
```

Se pueden añadir exclusiones mediante el parámetro:

```bash
monitor_servicios.sh --exclude nombre_servicio
```

### Datos persistentes

CustomEDR utiliza el directorio:

```text
/var/lib/monitor/
```

Entre sus archivos de estado se encuentran:

| Archivo | Función |
|---|---|
| `passwd.old` | Referencia anterior de `/etc/passwd`. |
| `shadow.old` | Referencia anterior de `/etc/shadow`. |
| `telegram.offset` | Control de actualizaciones recibidas desde Telegram. |
| `ips_bloqueadas.txt` | Registro persistente de direcciones IPv4 bloqueadas. |

El fichero `ips_bloqueadas.txt` permite conservar los bloqueos entre reinicios del servicio y del equipo.

## Comandos de Telegram

CustomEDR permite ejecutar acciones remotas mediante comandos enviados al bot.

| Comando | Descripción |
|---|---|
| `/estado` | Consulta el estado de CustomEDR. |
| `/bloquear IP` | Bloquea una dirección IPv4. |
| `/desbloquear IP` | Elimina el bloqueo de una dirección IPv4. |
| `/bloqueadas` | Muestra las direcciones IP bloqueadas. |

Ejemplos:

```text
/bloquear 192.168.1.100
/desbloquear 192.168.1.100
/bloqueadas
/estado
```

Los comandos están restringidos al usuario administrador configurado.

## Persistencia del firewall

Los bloqueos se almacenan en:

```text
/var/lib/monitor/ips_bloqueadas.txt
```

Durante el arranque, CustomEDR ejecuta un procedimiento de restauración:

1. Inicializa la cadena `CUSTOMEDR_BLOCK`.
2. Lee el fichero de direcciones IP bloqueadas.
3. Valida cada dirección IPv4.
4. Comprueba si la regla ya existe mediante `iptables -C`.
5. Añade únicamente las reglas que no estén presentes.

De esta forma se evitan duplicidades al reiniciar el servicio sin apagar el equipo.

Cuando se desbloquea una dirección IP, se elimina tanto la regla correspondiente de iptables como su entrada del fichero persistente.

## Ejecución

El servicio se gestiona mediante systemd.

Consultar su estado:

```bash
sudo systemctl status monitor-servicios
```

Iniciar:

```bash
sudo systemctl start monitor-servicios
```

Detener:

```bash
sudo systemctl stop monitor-servicios
```

Reiniciar:

```bash
sudo systemctl restart monitor-servicios
```

Consultar registros:

```bash
sudo journalctl -u monitor-servicios -f
```

## Tecnologías utilizadas

- Bash.
- systemd.
- iptables.
- Telegram Bot API.
- curl.
- jq.
- Linux.

## Limitaciones actuales

- La gestión del firewall se realiza sobre IPv4.
- Los bloqueos afectan al tráfico entrante dirigido al propio equipo, no al tráfico reenviado.
- La persistencia de los bloqueos depende del fichero de estado de CustomEDR.
- Se requiere acceso privilegiado para modificar las reglas del firewall.

## Estado del proyecto

Proyecto en desarrollo.

Se están incorporando progresivamente nuevas capacidades de detección, monitorización y respuesta activa ante eventos de seguridad.

## Autor

**Javier Medina Alguacil**