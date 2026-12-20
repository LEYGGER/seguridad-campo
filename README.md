# Seguridad Campo

App web instalable (PWA) para el técnico en seguridad integral: estudio de seguridad en sitio, registro fotográfico codificado, matriz de riesgo P×I, peligros SST (GTC 45), plan de acción, informe imprimible a PDF y guía de seguridad (emergencias, riesgo público, primeros auxilios). Funciona sin internet una vez instalada.

**Abrir:** https://leygger.github.io/seguridad-campo/ (GitHub Pages, rama `main`, carpeta raíz)

## Instalar en el celular
1. Abre el enlace en Chrome con internet.
2. Menú ⋮ → "Instalar app" (o "Agregar a la pantalla principal").
3. Ábrela una vez desde el ícono con señal. Después funciona sin conexión.

## Datos
Los estudios y las fotos se guardan solo en el navegador del teléfono (IndexedDB). No se envían a ningún servidor. Exporta el paquete .zip de cada estudio como respaldo: trae `estudio.json` (formato de `generar_informe.py`) y la carpeta `fotos/`.

## Archivos
- `index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).
- `sw.js`: service worker para uso sin internet.
- `manifest.webmanifest` e íconos: instalación como app.
- `LEEME.md`: guía de uso.
