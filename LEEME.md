# Seguridad Campo · app del técnico en seguridad integral

App para el celular, **solo de seguridad integral**. Funciona **sin internet** y guarda todo **solo en el teléfono**.

## Pantalla inicial
- **Nuevo estudio**: levantamiento en sitio con datos del cliente y del entorno, recorrido de 14 aspectos, 10 anillos de protección, fotos codificadas (G-P-A-T-E-N-S-F), hallazgos, riesgos de la Ley 599 con P×I y mapa de calor, peligros SST (GTC 45), plan de acción y cierre con revisión de pendientes.
- **Guía de seguridad**: líneas de emergencia con llamada directa; qué hacer en caso de atraco, fleteo, extorsión, artefacto sospechoso, asonada, saqueo, retén ilegal o minas; autoprotección del técnico en la visita; primeros auxilios; escala de riesgo y jerarquía de controles; verificación de documentos; anillos de protección.
- **Emergencias** y **Primeros auxilios**: accesos directos.

## Entregables
- **Informe PDF** desde el celular (Cierre e informe → Ver informe → Guardar PDF).
- **Paquete .zip** (estudio.json + fotos) para Drive o correo. Sirve como respaldo y para generar el informe oficial con `generar_informe.py`.
- Las fotos aéreas que tomes con tu app UAS se pueden agregar desde la galería marcándolas como "Aérea (importada)".

## Cómo actualizar la app que ya tienes en Netlify
1. Descomprime `seguridad-campo.zip` en el computador.
2. En app.netlify.com abre el sitio donde la publicaste → pestaña **Deploys** → arrastra la carpeta nueva a la zona "Drag and drop". Queda en la misma dirección.
3. En el celular abre la app una vez **con internet**, ciérrala y ábrela de nuevo.
4. Si el nombre o el ícono no cambian, desinstala el ícono viejo y vuelve a tocar "Instalar app" en Chrome.

Si aún no la tenías publicada: arrastra la carpeta en app.netlify.com/drop, crea la cuenta gratis, abre la dirección .netlify.app en Chrome y toca "Instalar app".
