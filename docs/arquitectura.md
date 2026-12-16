# Arquitectura y funcionamiento interno

Este documento describe cómo está construido el Monitor de Seguridad de Redes
IoT: el arranque, los módulos, las reglas de detección y el esquema de la base
de datos. Para instalar y ejecutar el sistema consulta el [README](../README.md).

## 1. Arranque

`src/monitor.py` es el único punto de entrada:

1. Valida la versión de Python, las dependencias y si se ejecuta como root
   (sin root pide confirmación).
2. Carga `config/config.yaml` (o el archivo indicado con `-c`) mediante
   `src/config.py`, que lo convierte en dataclasses (`Config`, `NetworkConfig`, …).
   Las claves ausentes toman valores por defecto.
3. Configura el *logging* (consola y archivo rotativo).
4. Crea el esquema SQLite y, con `-d`, inserta datos de demostración.
5. Inicializa la aplicación Flask (`web.init_web_app`).
6. Lanza el hilo **AppScheduler**, que ejecuta `app.init_app()`, registra las
   tareas periódicas y hace un primer descubrimiento de dispositivos.
7. En el hilo principal arranca el servidor Flask, salvo con `--no-web`.

Con `Ctrl+C` se llama a `app.shutdown()`, que detiene el planificador, la
captura y, si existe, el spoofer (restaurando las tablas ARP).

## 2. Tareas periódicas (`src/app.py`)

| Tarea | Intervalo (config) | Qué hace |
|---|---|---|
| `task_discover_devices` | `scan.discovery_interval_sec` (300 s) | Escaneo ARP y alta o actualización de dispositivos. |
| `task_capture_traffic` | `scan.capture_interval_sec` (600 s) | Captura durante `capture_duration_sec`, guarda las conexiones, ejecuta el analizador y envía alertas. |
| `task_update_threat_intel` | `threat_intel.update_interval_sec` (24 h) | Descarga todas las fuentes. Sólo se programa si `auto_update: true`. |
| `task_cleanup` | 1 h | Marcador de posición: actualmente no hace nada. |

Las tareas usan un `BackgroundScheduler` de APScheduler y comparten los
componentes a través de variables globales del módulo `src.app`.

## 3. Módulos

### `core/scanner.py`: descubrimiento
- `arp_scan(interface, subnet)` envía un ARP *broadcast* con Scapy (`srp`) y
  devuelve tuplas `(ip, mac, fabricante)`. El fabricante sale de la base OUI de Scapy.
- `resolve_hostname(ip)` hace una resolución DNS inversa.
- `Scanner.run_discovery()` guarda cada dispositivo y genera un evento
  `new_device` la primera vez que lo ve (si `thresholds.new_device_alert`).
- `Scanner.get_target_ips()` devuelve todos los dispositivos conocidos o la
  lista de `scan.targets`.

### `core/capture.py`: captura
- `PacketCapture` ejecuta `scapy.sniff` en modo promiscuo dentro de un hilo,
  durante el tiempo configurado.
- Por cada paquete IP extrae: IP de origen y destino, protocolo (TCP/UDP/OTHER),
  puerto de destino, tamaño en bytes, consulta DNS (si es una petición DNS) y
  marca de tiempo. **No se guarda el contenido (payload).**
- `save_packets_to_db()` guarda los paquetes en `connections`; para IPs
  públicas añade país e ISP con la función de geolocalización.
- En modo `active` reenvía los paquetes y descarta los dirigidos a IPs
  bloqueadas (ver limitaciones en el README).

### `core/threat_intel.py`: inteligencia de amenazas
- `update_all()` descarga cada fuente de `threat_intel.sources`. Acepta listas
  de texto plano y archivos tipo *hosts*, ignora comentarios, valida si cada
  línea es IP o dominio y hace un *upsert* en la tabla `threat_intel`. Al
  terminar registra un evento `intel_updated`.
- `check_ip()` y `check_domain()` consultan la tabla local.
- `geo_lookup(ip)` consulta `geo_api_url` (ip-api.com) para IPs públicas,
  respeta una pausa mínima entre peticiones y guarda el resultado en
  `geo_cache` durante `geo_cache_hours`.

Fuentes configuradas por defecto:

| Nombre | Tipo | URL |
|---|---|---|
| `feodo_tracker` | ip | https://feodotracker.abuse.ch/downloads/ipblocklist.txt |
| `urlhaus_hosts` | domain | https://urlhaus.abuse.ch/downloads/hostfile/ |
| `dan_tor_exit` | ip | https://www.dan.me.uk/torlist/?exit |

### `core/analyzer.py`: motor de detección
`Analyzer.analyze(packets)` agrupa los paquetes por IP de origen y analiza sólo
los dispositivos ya registrados. Para cada uno aplica las cinco reglas de la
sección 4 y devuelve la lista de eventos creados. La severidad de cada evento
sale de `EVENT_SEVERITY` en `src/constants.py`.

### `core/alerter.py`: alertas por correo
- `should_alert(severity)` comprueba si la severidad está en
  `email.alert_on_severity` y si el correo está habilitado.
- `send_event_email()` y `send_digest()` generan correos HTML y los envían por
  `SMTP_SSL` (`use_ssl: true`) o por SMTP con STARTTLS.

### `core/spoofer.py`: ARP spoofing (experimental)
`ARPSpoofer` resuelve la MAC de la puerta de enlace, activa
`net.ipv4.ip_forward` y envía periódicamente respuestas ARP falsas a cada
objetivo y a la puerta de enlace, para situarse como intermediario. Al detenerse
restaura las tablas ARP y desactiva el reenvío. **En la versión archivada el
orquestador nunca llama a `start()`.**

### `web.py`: panel y API
Aplicación Flask con plantillas Jinja2 en `templates/` (Bootstrap 5 por CDN).
Las páginas HTML y la API JSON se documentan en [api.md](api.md). No hay
autenticación.

### `database.py`: persistencia
Envoltorio sobre `sqlite3` con una conexión por hilo (`threading.local`), modo
WAL y claves foráneas activadas. Así el planificador y Flask pueden usar la base
de datos a la vez.

## 4. Reglas de detección

Todas se aplican por dispositivo de origen, sobre los paquetes de una sesión de
captura. Los destinos privados (RFC 1918, *loopback*, *link-local*) se ignoran
en las reglas basadas en IP.

| # | Regla | Lógica | Parámetros |
|---|---|---|---|
| 1 | **Lista negra de IPs** (`blacklist_ip`, crítica) | Cada IP de destino pública única se busca en `threat_intel` (tipo `ip`). | Fuentes en `threat_intel.sources` |
| 2 | **Lista negra de dominios** (`blacklist_domain`, alta) | Cada consulta DNS única se busca en `threat_intel` (tipo `domain`). | Fuentes en `threat_intel.sources` |
| 3 | **Anomalía geográfica** (`geo_anomaly`, media) | Se geolocaliza cada IP de destino pública; si el código de país está en la lista, se genera un evento. | `geo_alert_countries` |
| 4 | **Beaconing** (`beaconing`, alta) | Agrupa por `(ip_destino, puerto)`. Si hay al menos N conexiones, calcula los intervalos entre ellas y su coeficiente de variación CV = desviación estándar / media. Si CV ≤ umbral, la comunicación es sospechosamente periódica. | `beaconing_min_connections` (8), `beaconing_max_cv` (0.20) |
| 5 | **Alto volumen** (`high_volume`, media) | Suma los bytes del dispositivo en `connections` durante el último minuto y los compara con el umbral. | `volume_alert_kb_per_min` (2048) |

Ejemplo de *beaconing*: un dispositivo que contacta `198.51.100.7:8080` cada
30 s exactos tiene intervalos `[30, 30, 30, …]`, CV = 0 → alerta. Un usuario
navegando produce intervalos irregulares (CV ≫ 0.2) → sin alerta.

Otros tipos de evento: `new_device` (baja), `device_blocked` y
`device_unblocked` (baja, generados desde el panel) e `intel_updated` (baja).
`port_scan` está definido en las constantes, pero ninguna regla lo genera.

## 5. Esquema de la base de datos (`data/monitor.db`)

```
devices       id PK, ip UNIQUE, mac, vendor, hostname, is_blocked, notes,
              first_seen, last_seen
events        id PK, device_id → devices.id, device_ip, event_type, severity,
              description, details (JSON), acknowledged, timestamp
connections   id PK, device_id → devices.id, src_ip, dst_ip, dst_port, protocol,
              bytes, country, country_code, isp, dns_query, timestamp
threat_intel  id PK, source, type ('ip'|'domain'), value, description,
              last_updated, UNIQUE(source, value)
geo_cache     ip PK, country, country_code, isp, org, cached_at
```

Índices: `events(timestamp)`, `events(severity)`, `connections(device_id)`,
`connections(timestamp)` y `threat_intel(value)`. Las marcas de tiempo se
guardan en UTC en formato ISO 8601.

Consultas útiles:

```bash
sqlite3 data/monitor.db ".tables"
sqlite3 data/monitor.db "SELECT severity, COUNT(*) FROM events GROUP BY severity;"
sqlite3 data/monitor.db "SELECT source, type, COUNT(*) FROM threat_intel GROUP BY 1,2;"
```

## 6. Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `ARP scan error: Interface 'eth0' not found` | Ajusta `network.interface` (consulta `ip -br link`). |
| `Packet capture failed: permission denied` | Ejecuta con `sudo`. |
| `Missing required packages` | Activa el `venv` e instala `pip install -r requirements.txt`. |
| `externally-managed-environment` al usar pip | Debian 12+ bloquea pip global: usa un `venv`. |
| El panel no carga | Comprueba que el puerto esté libre (`sudo lsof -i :5000`) o cambia `web.port`. |
| No llegan correos | `email.enabled: true`, contraseña de aplicación (Gmail) y puerto acorde a `use_ssl` (465 SSL / 587 STARTTLS). |
| La inteligencia muestra 0 entradas | Pulsa «Actualizar» en `/threat-intel` o llama a `POST /api/intel/refresh` (necesita Internet). |
