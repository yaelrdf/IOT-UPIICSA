# Monitor de Seguridad de Redes IoT

> **Estado: proyecto archivado (diciembre 2026).** El repositorio ya no recibe
> mantenimiento. El código se conserva como referencia académica; se verificó
> que arranca y que el panel web funciona con la configuración y las versiones
> listadas abajo. Consulta [Limitaciones conocidas](#limitaciones-conocidas)
> antes de reutilizarlo.

Sistema de monitoreo de seguridad para redes IoT domésticas, pensado para
ejecutarse en una Raspberry Pi (o cualquier equipo Linux) conectada a la misma
red que los dispositivos. Descubre los dispositivos conectados, captura
**metadatos** del tráfico (nunca el contenido), los compara contra fuentes
públicas de inteligencia de amenazas y aplica reglas de detección de
comportamiento anómalo. Los resultados se muestran en un panel web en español y,
opcionalmente, se envían por correo electrónico.

---

## Tabla de contenidos

- [Características](#características)
- [Tecnologías y frameworks](#tecnologías-y-frameworks)
- [Arquitectura](#arquitectura)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Ejecución](#ejecución)
- [Instalación como servicio (systemd)](#instalación-como-servicio-systemd)
- [Panel web y API REST](#panel-web-y-api-rest)
- [Datos generados](#datos-generados)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Aviso de uso responsable](#aviso-de-uso-responsable)
- [Documentación adicional](#documentación-adicional)
- [Autores](#autores)
- [Licencia](#licencia)

---

## Características

- **Descubrimiento de dispositivos** mediante escaneo ARP de la subred, con
  identificación del fabricante a partir de la MAC (base OUI de Scapy) y
  resolución inversa de nombre de host.
- **Captura de metadatos de tráfico** (IP origen/destino, puerto, protocolo,
  tamaño, consultas DNS) en sesiones periódicas.
- **Cinco reglas de detección:**

  | Regla | Evento | Severidad | Cómo funciona |
  |---|---|---|---|
  | Lista negra de IPs | `blacklist_ip` | crítica | La IP de destino aparece en una fuente de inteligencia descargada. |
  | Lista negra de dominios | `blacklist_domain` | alta | Una consulta DNS capturada coincide con un dominio malicioso conocido. |
  | *Beaconing* (C&C de botnet) | `beaconing` | alta | Conexiones repetidas al mismo `IP:puerto` con intervalos muy regulares (coeficiente de variación ≤ `beaconing_max_cv`, mínimo `beaconing_min_connections` conexiones). |
  | Anomalía geográfica | `geo_anomaly` | media | El país de la IP de destino (vía ip-api.com) está en `geo_alert_countries`. |
  | Alto volumen | `high_volume` | media | El dispositivo superó `volume_alert_kb_per_min` KB en el último minuto. |

- **Inteligencia de amenazas** descargada de fuentes públicas (abuse.ch Feodo
  Tracker, URLhaus, lista de nodos de salida Tor) y almacenada localmente.
- **Panel web** (Flask + Bootstrap) con resumen, dispositivos, registro de
  eventos con filtros e inteligencia de amenazas.
- **API REST** JSON para integraciones.
- **Alertas por correo** (SMTP) para eventos de severidad configurable.
- **Modo demostración** con datos de ejemplo, para probar el panel sin root ni red real.
- **Modo activo (experimental)** basado en ARP spoofing; ver
  [Limitaciones conocidas](#limitaciones-conocidas).

## Tecnologías y frameworks

| Componente | Tecnología | Uso en el proyecto |
|---|---|---|
| Lenguaje | **Python 3** (≥ 3.7; probado con 3.13) | Todo el backend. |
| Captura y red | **[Scapy](https://scapy.net/)** | Escaneo ARP, *sniffing* de paquetes, ARP spoofing, base OUI de fabricantes. |
| Servidor web | **[Flask](https://flask.palletsprojects.com/)** (+ Jinja2, Werkzeug) | Panel HTML y API REST. |
| Planificador | **[APScheduler](https://apscheduler.readthedocs.io/)** (`BackgroundScheduler`) | Tareas periódicas: descubrimiento, captura/análisis, actualización de inteligencia. |
| HTTP | **[Requests](https://requests.readthedocs.io/)** | Descarga de listas negras y consultas de geolocalización. |
| Configuración | **[PyYAML](https://pyyaml.org/)** + `dataclasses` | Lectura de `config/config.yaml` en objetos tipados. |
| Base de datos | **SQLite 3** (módulo estándar `sqlite3`, modo WAL) | Dispositivos, eventos, conexiones, inteligencia y caché geográfica. |
| Correo | `smtplib` (biblioteca estándar) | Alertas HTML por SMTP/SSL. |
| Frontend | **[Bootstrap 5.3](https://getbootstrap.com/)** (vía CDN jsDelivr) + JavaScript nativo | Interfaz del panel. |
| Geolocalización | **[ip-api.com](https://ip-api.com/)** (servicio externo, plan gratuito) | País/ISP de IPs públicas, con caché local. |
| Despliegue | **systemd** | Ejecución como servicio en la Raspberry Pi. |

`python-nmap` figura en `requirements.txt` pero el código actual no lo usa.

Versiones con las que se verificó el proyecto por última vez:
Flask 3.1.3, Scapy 2.8.0, APScheduler 3.11.3, Requests 2.34.2, PyYAML 6.0.5,
python-nmap 0.7.1 (Python 3.13.5, Debian 13).

## Arquitectura

```
                    ┌─────────────────────────────────────────────┐
                    │  src/monitor.py  (punto de entrada / CLI)   │
                    └───────────────┬─────────────────────┬───────┘
                                    │                     │
              hilo "AppScheduler"   │                     │  hilo principal
                                    ▼                     ▼
        ┌──────────────────────────────────┐   ┌──────────────────────────┐
        │ src/app.py  (APScheduler)        │   │ src/web.py  (Flask)      │
        │  • descubrimiento   c/ 5 min     │   │  • páginas HTML (Jinja2) │
        │  • captura+análisis c/10 min     │   │  • API REST /api/*       │
        │  • inteligencia     c/24 h       │   └────────────┬─────────────┘
        └──┬──────────┬──────────┬─────────┘                │
           ▼          ▼          ▼                          │
   core/scanner  core/capture  core/threat_intel            │
   (ARP, OUI)    (Scapy sniff) (listas, geo-IP)             │
           │          │          │                          │
           │          ▼          │                          │
           │    core/analyzer ◄──┘   core/alerter (SMTP)    │
           │     (5 reglas) ───────────────►                │
           ▼          ▼                                     ▼
        ┌───────────────────────────────────────────────────────┐
        │ src/database.py  →  SQLite (data/monitor.db)          │
        └───────────────────────────────────────────────────────┘
```

El detalle de cada módulo, el flujo de datos y el esquema de la base de datos
están en [docs/arquitectura.md](docs/arquitectura.md).

## Estructura del repositorio

```
IOT-UPIICSA/
├── src/                        Código fuente (paquete Python `src`)
│   ├── monitor.py              Punto de entrada: CLI, arranca planificador y web
│   ├── app.py                  Orquestador: inicializa componentes y tareas periódicas
│   ├── web.py                  Aplicación Flask: páginas y API REST
│   ├── config.py               Carga de config.yaml en dataclasses tipadas
│   ├── database.py             Capa de acceso a SQLite (esquema y consultas)
│   ├── constants.py            Tipos de evento, severidades y rangos privados
│   └── core/                   Lógica de monitoreo
│       ├── scanner.py          Descubrimiento ARP de dispositivos
│       ├── capture.py          Captura de paquetes y extracción de metadatos
│       ├── analyzer.py         Motor con las 5 reglas de detección
│       ├── threat_intel.py     Descarga de listas negras y geolocalización
│       ├── alerter.py          Alertas por correo electrónico
│       └── spoofer.py          ARP spoofing (modo activo, experimental)
├── templates/                  Plantillas Jinja2 del panel (en español)
├── config/
│   ├── config.yaml             Configuración (valores de ejemplo, sin credenciales)
│   └── iot-monitor.service     Plantilla de unidad systemd
├── scripts/
│   └── setup.sh                Instalación de dependencias, BD y servicio
├── docs/
│   ├── arquitectura.md         Guía técnica: módulos, flujo, reglas, esquema BD
│   └── api.md                  Referencia de la API REST
├── requirements.txt            Dependencias de Python
├── CHANGELOG.md                Historial de cambios
├── LICENSE                     GNU GPL v3
└── README.md
```

En tiempo de ejecución se crea `data/` (base de datos y logs); está excluida
de git.

## Requisitos

**Hardware**
- Raspberry Pi 3/4/5 o Zero 2 W (recomendado), o cualquier PC Linux x86/ARM.
- 512 MB de RAM como mínimo (1 GB o más recomendado).
- Conexión a la red que se quiere monitorear (Ethernet o Wi-Fi).

**Software**
- Linux (probado en Debian/Raspberry Pi OS).
- Python 3.7 o superior, con `venv` (`sudo apt install python3-venv`).
- Privilegios de **root**: el escaneo ARP y la captura de paquetes usan sockets
  *raw*. El modo demostración funciona sin root.
- Acceso a Internet para descargar las listas de amenazas y para la geolocalización.

## Instalación

```bash
git clone https://github.com/yaelrdf/IOT-UPIICSA.git
cd IOT-UPIICSA

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Como alternativa, `scripts/setup.sh` instala las dependencias, crea `data/`,
inicializa la base de datos y, si se ejecuta como root, instala la unidad systemd:

```bash
source venv/bin/activate
bash scripts/setup.sh          # sin root: sólo dependencias y BD
sudo -E bash scripts/setup.sh  # con root: además crea el servicio systemd
```

## Configuración

Toda la configuración está en [`config/config.yaml`](config/config.yaml). Para
una red real, ajusta al menos la sección `network`:

```bash
ip route | grep default      # → gateway_ip
ip -br addr                  # → interface y subnet
```

| Sección | Clave | Descripción | Valor por defecto |
|---|---|---|---|
| `network` | `interface` | Interfaz a monitorear (`eth0`, `wlan0`, …) | `eth0` |
| | `mode` | `passive` (sólo escucha) o `active` (ARP spoofing, experimental) | `passive` |
| | `gateway_ip` / `subnet` | Puerta de enlace y subred en notación CIDR | `192.168.1.1` / `192.168.1.0/24` |
| `scan` | `discovery_interval_sec` | Cada cuánto se escanea la red | `300` |
| | `capture_duration_sec` / `capture_interval_sec` | Duración y frecuencia de cada sesión de captura | `60` / `600` |
| | `targets` | `"all"` o lista de IPs a vigilar | `"all"` |
| `thresholds` | `beaconing_min_connections` / `beaconing_max_cv` | Parámetros de la detección de *beaconing* | `8` / `0.20` |
| | `volume_alert_kb_per_min` | Umbral de alto volumen (KB/min) | `2048` |
| | `geo_alert_countries` | Códigos ISO 3166-1 alfa-2 que generan alerta | `["KP", "IR"]` |
| | `geo_cache_hours` | Vigencia de la caché de geolocalización | `24` |
| `email` | `enabled`, `smtp_server`, `smtp_port`, `use_ssl`, `sender_email`, `sender_password`, `recipient_email`, `alert_on_severity` | Alertas por correo. En Gmail usa una *contraseña de aplicación*. | deshabilitado |
| `web` | `host` / `port` | Dirección del panel | `0.0.0.0` / `5000` |
| | `secret_key` | Clave de sesión de Flask; cámbiala | `change_me` |
| `threat_intel` | `auto_update`, `update_interval_sec`, `geo_api_url`, `sources[]` | Fuentes de listas negras (`name`, `url`, `type: ip\|domain`) | 3 fuentes, cada 24 h |
| `database` | `path` | Ruta del archivo SQLite | `data/monitor.db` |
| `logging` | `level`, `file`, `max_bytes`, `backup_count` | Log rotativo | `INFO`, `data/monitor.log` |

> **No subas credenciales.** Para valores reales copia el archivo a
> `config/config.local.yaml` (ignorado por git) y ejecútalo con
> `-c config/config.local.yaml`.

## Ejecución

Ejecuta siempre desde la raíz del repositorio:

```bash
# Prueba rápida con datos de ejemplo (no necesita root ni red real)
python3 src/monitor.py -d

# Monitoreo real
sudo venv/bin/python3 src/monitor.py

# Otra configuración / sin panel web
sudo venv/bin/python3 src/monitor.py -c config/config.local.yaml
sudo venv/bin/python3 src/monitor.py --no-web

python3 src/monitor.py --help
```

| Opción | Descripción |
|---|---|
| `-c`, `--config RUTA` | Archivo de configuración (por defecto `config/config.yaml`) |
| `-d`, `--demo` | Inserta 5 dispositivos y 5 eventos de ejemplo en la base de datos |
| `--no-web` | Ejecuta sólo el monitoreo, sin servidor web |

Sin root, el programa pregunta si quieres continuar; el panel funciona, pero el
escaneo y la captura fallan (aparece en el log). Después abre
**http://localhost:5000**. Detén el programa con `Ctrl+C`.

## Instalación como servicio (systemd)

`sudo -E bash scripts/setup.sh` genera `/etc/systemd/system/iot-monitor.service`
con las rutas correctas. Para hacerlo a mano, edita las rutas `/opt/iot-monitor`
de [`config/iot-monitor.service`](config/iot-monitor.service) y luego:

```bash
sudo cp config/iot-monitor.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now iot-monitor
sudo systemctl status iot-monitor
sudo journalctl -u iot-monitor -f
```

## Panel web y API REST

| Página | Ruta | Contenido |
|---|---|---|
| Panel de control | `/` | Estadísticas, eventos recientes y dispositivos |
| Dispositivos | `/devices` | Inventario con bloqueo y desbloqueo |
| Eventos | `/events` | Registro filtrable por severidad, dispositivo y estado; permite reconocer eventos |
| Inteligencia de amenazas | `/threat-intel` | Fuentes cargadas y actualización manual |

Endpoints principales (referencia completa en [docs/api.md](docs/api.md)):

```
GET  /api/health                     GET  /api/stats
GET  /api/devices                    GET  /api/devices/<id>
POST /api/devices/<id>/block         POST /api/devices/<id>/unblock
POST /api/devices/<id>/note          GET  /api/events
POST /api/events/<id>/acknowledge    GET  /api/connections
GET  /api/intel/sources              POST /api/intel/refresh
```

> El panel y la API **no tienen autenticación**. Expónlos sólo en una red de
> confianza o cambia `web.host` a `127.0.0.1`.

## Datos generados

| Ruta | Contenido |
|---|---|
| `data/monitor.db` | Base SQLite: `devices`, `events`, `connections`, `threat_intel`, `geo_cache` |
| `data/monitor.log` | Log rotativo (10 MB × 3 por defecto) |

Ambos están en `.gitignore`. Para reiniciar el sistema desde cero basta con
borrar `data/`.

## Limitaciones conocidas

Las limitaciones se documentan tal como quedaron al archivar el proyecto:

1. **El modo activo no está terminado.** `ARPSpoofer` se crea cuando
   `mode: active`, pero `start()` nunca se llama, así que no se envenena ninguna
   tabla ARP.
2. **"Bloquear" sólo marca el dispositivo** en la base de datos y registra un
   evento. El estado no se propaga ni al spoofer ni a la captura
   (`PacketCapture.sync_blocked_from_db()` existe, pero nadie la llama).
3. **Alertas por correo:** la tarea de captura envía el evento más reciente de
   la base de datos en lugar del evento que disparó la alerta. `send_digest()`
   no está programado.
4. **Tarea de limpieza vacía:** `task_cleanup` no purga datos y la tabla
   `connections` crece sin límite.
5. **Sin autenticación** en el panel ni en la API (`login_required` no hace nada).
6. **Fuentes externas:** las URLs de las listas negras y ip-api.com (plan
   gratuito, HTTP, ~45 consultas/min) pueden cambiar o dejar de estar disponibles.
7. **Sin pruebas automatizadas.** La verificación final fue manual: todas las
   páginas y endpoints responden correctamente en modo demostración, y las cinco
   reglas se dispararon con paquetes sintéticos. La captura real con root no se
   volvió a probar al archivar.
8. `src/app.py` conserva su propia función `main()` (no se usa; el punto de
   entrada es `src/monitor.py`).

## Aviso de uso responsable

Esta herramienta captura tráfico de red y su modo activo realiza ARP spoofing
(un ataque *man-in-the-middle*). Úsala **sólo en redes que administres o en las
que tengas autorización explícita**. Interceptar tráfico ajeno puede ser ilegal.

## Documentación adicional

- [docs/arquitectura.md](docs/arquitectura.md): módulos, flujo de datos,
  algoritmos de detección y esquema de la base de datos.
- [docs/api.md](docs/api.md): referencia de la API REST con ejemplos.
- [CHANGELOG.md](CHANGELOG.md): historial de cambios.

## Autores

- **Yael Saldaña Flores**
- **Emanuel Giovani Luna Ramos**

Proyecto académico de la UPIICSA (Instituto Politécnico Nacional).

## Licencia

Distribuido bajo la **GNU General Public License v3.0**. Consulta [LICENSE](LICENSE).
