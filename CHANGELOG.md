# Historial de cambios

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [1.0.1] - 2026-12-16 (archivado)

Limpieza y documentación final antes de archivar el repositorio.

### Corregido
- El panel web devolvía error 500 en todas las páginas: las plantillas se
  renombraron sin el sufijo `_es`, pero `web.py` y los `{% extends %}` seguían
  usando los nombres antiguos. Flask tampoco encontraba la carpeta `templates/`
  tras mover el código a `src/`.
- Los botones Bloquear/Desbloquear enviaban la IP en lugar del `id` del
  dispositivo, y el JavaScript esperaba `success` mientras la API devolvía `ok`
  (ahora la API devuelve ambos).
- «Actualizar inteligencia» fallaba por un `import app` sin el prefijo del paquete.
- La página de inteligencia mostraba siempre 0 IPs y 0 dominios.
- `scanner.py` importaba `constants` sin el prefijo del paquete, lo que
  rompía el descubrimiento al encontrar dispositivos.
- El filtro de plantilla `severity_badge` importaba `constants` sin el prefijo
  del paquete.
- El menú de navegación no resaltaba la página activa.
- `config.yaml` tenía la sección `threat_intel` duplicada; se conserva la que
  se usaba realmente.
- `scripts/setup.sh` y `config/iot-monitor.service` apuntaban a rutas
  anteriores a la reorganización. Además, el script se saltaba la creación del
  servicio precisamente cuando se ejecutaba como root.

### Cambiado
- README reescrito: tecnologías, arquitectura, configuración, API, limitaciones
  conocidas y aviso de uso responsable.
- Documentación consolidada en `docs/arquitectura.md` y `docs/api.md`, revisada
  contra el código.
- Licencia unificada como GPL-3.0 (el README y `src/__init__.py` decían MIT).

### Eliminado
- Documentos redundantes o desactualizados: `CLEANUP_SUMMARY.md`,
  `docs/EJECUTAR_ESPANOL.md`, `docs/IMPLEMENTACION_COMPLETA.md`,
  `docs/QUICKSTART_ES.md`, `docs/GUIA_SISTEMA_ES.md` y `docs/API_ES.md`.
- Paquete vacío `src/utils/`.
- Rutas locales y datos personales de los documentos y del historial de git.

## [1.0.0] - 2026-05-13

- Primera versión: descubrimiento ARP, captura de metadatos, cinco reglas de
  detección, inteligencia de amenazas, alertas por correo, panel web en español
  y API REST.
- Reorganización del código en `src/`, `config/`, `docs/`, `scripts/` y
  `templates/`.
