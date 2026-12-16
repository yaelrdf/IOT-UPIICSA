# Referencia de la API REST

URL base: `http://<host>:5000` (configurable en `web.host` / `web.port`).

- Todas las respuestas son JSON (`Content-Type: application/json`).
- **No hay autenticación.**
- Las rutas desconocidas devuelven `404 {"error": "Not found"}`.
- Las marcas de tiempo son ISO 8601 en UTC.

## Resumen

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/health` | Estado del servicio |
| GET | `/api/stats` | Estadísticas generales |
| GET | `/api/devices` | Lista de dispositivos |
| GET | `/api/devices/<id>` | Detalle de un dispositivo con sus eventos y conexiones |
| POST | `/api/devices/<id>/block` | Marca un dispositivo como bloqueado |
| POST | `/api/devices/<id>/unblock` | Quita la marca de bloqueo |
| POST | `/api/devices/<id>/note` | Guarda una nota sobre el dispositivo |
| GET | `/api/events` | Lista de eventos (con filtros) |
| POST | `/api/events/<id>/acknowledge` | Marca un evento como reconocido |
| GET | `/api/connections` | Conexiones recientes |
| GET | `/api/intel/sources` | Fuentes de inteligencia y totales |
| POST | `/api/intel/refresh` | Descarga de nuevo todas las fuentes |

`<id>` es el identificador numérico del dispositivo o evento, no su IP.

---

### `GET /api/health`

```json
{ "status": "ok", "timestamp": "2026-12-16T06:56:14.123456", "stats": { "...": "igual que /api/stats" } }
```
Si la base de datos falla: `500 {"status": "error", "message": "..."}`.

### `GET /api/stats`

```json
{
  "total_devices": 5,
  "blocked_devices": 0,
  "events_today": 5,
  "unacknowledged": 5,
  "critical_today": 1,
  "intel_ips": 0,
  "intel_domains": 0
}
```

### `GET /api/devices`

Devuelve un arreglo ordenado por `last_seen` descendente:

```json
[
  {
    "id": 1, "ip": "192.168.1.101", "mac": "aa:bb:cc:dd:ee:01",
    "vendor": "Samsung Electronics", "hostname": "smart-tv",
    "is_blocked": 0, "notes": null,
    "first_seen": "2026-12-16T06:56:14", "last_seen": "2026-12-16T06:56:14",
    "events_today": 2, "total_events": 2
  }
]
```

### `GET /api/devices/<id>`

```json
{ "device": { "...": "..." }, "events": [ "... últimos 50 ..." ], "connections": [ "... últimos 60 min, máx. 100 ..." ] }
```
`404 {"error": "Device not found"}` si no existe.

### `POST /api/devices/<id>/block` · `POST /api/devices/<id>/unblock`

Cambia `is_blocked` y registra un evento `device_blocked` o `device_unblocked`.

```json
{ "ok": true, "success": true, "message": "Device 192.168.1.101 blocked" }
```

> Sólo cambia el estado en la base de datos; no corta el tráfico (ver
> *Limitaciones conocidas* en el README).

### `POST /api/devices/<id>/note`

Cuerpo: `{"note": "texto"}` → `{"ok": true, "success": true}`

### `GET /api/events`

| Parámetro | Tipo | Descripción |
|---|---|---|
| `severity` | `low` \| `medium` \| `high` \| `critical` | Filtra por severidad |
| `device_id` | entero | Filtra por dispositivo |
| `acknowledged` | `true` \| `false` | Filtra por estado de reconocimiento |

Devuelve como máximo 500 eventos, del más reciente al más antiguo:

```json
[
  {
    "id": 2, "device_id": 3, "device_ip": "192.168.1.103",
    "event_type": "blacklist_ip", "severity": "critical",
    "description": "Connection to known C2 server",
    "details": "{\"dst_ip\": \"91.108.56.77\", \"source\": \"feodo_tracker\"}",
    "acknowledged": 0, "timestamp": "2026-12-16T06:56:14.000000"
  }
]
```
`details` es una cadena JSON.

### `POST /api/events/<id>/acknowledge`

→ `{"ok": true, "success": true}`

### `GET /api/connections`

| Parámetro | Por defecto | Descripción |
|---|---|---|
| `device_id` | — | Filtra por dispositivo |
| `minutes` | `30` | Ventana de tiempo hacia atrás |
| `limit` | `200` | Máximo de filas |

Cada fila tiene las columnas de la tabla `connections` (`src_ip`, `dst_ip`,
`dst_port`, `protocol`, `bytes`, `country`, `country_code`, `isp`, `dns_query`,
`timestamp`).

### `GET /api/intel/sources`

```json
{
  "sources": [ { "source": "feodo_tracker", "type": "ip", "cnt": 312, "updated": "2026-12-16T06:00:00" } ],
  "counts":  { "ip": 1450, "domain": 2890 }
}
```

### `POST /api/intel/refresh`

Descarga todas las fuentes de forma síncrona (puede tardar).

```json
{ "success": true, "message": "Actualización iniciada - Fuentes de inteligencia actualizadas" }
```
Devuelve `500` si el módulo de inteligencia no está inicializado o si la descarga falla.

---

## Valores de referencia

**Tipos de evento:** `new_device`, `blacklist_ip`, `blacklist_domain`,
`beaconing`, `geo_anomaly`, `high_volume`, `port_scan` (reservado),
`device_blocked`, `device_unblocked`, `intel_updated`.

**Severidades:** `low` < `medium` < `high` < `critical`.

## Ejemplos

```bash
curl -s http://localhost:5000/api/stats
curl -s "http://localhost:5000/api/events?severity=critical&acknowledged=false"
curl -s -X POST http://localhost:5000/api/devices/3/block
curl -s -X POST -H 'Content-Type: application/json' \
     -d '{"note":"cámara del pasillo"}' http://localhost:5000/api/devices/3/note
```

```python
import requests

BASE = "http://localhost:5000/api"
for ev in requests.get(f"{BASE}/events", params={"severity": "critical"}).json():
    print(ev["timestamp"], ev["device_ip"], ev["description"])
```
