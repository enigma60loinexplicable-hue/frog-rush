FROG RUSH 4.2 — MOBILE LOADER FIX

Para actualizar: reemplaza el index.html en la raíz del repositorio GitHub y confirma con Commit changes.

Cambios:
- Carga Three.js desde jsDelivr, Unpkg y esm.sh en orden, con tiempo máximo por servidor.
- Muestra un error claro y un botón para reintentar si no puede cargar el motor.
- Detecta WebGL 2 y explica si el navegador no lo ofrece.
- Reduce resolución, sombras, geometría del agua y partículas en dispositivos móviles.
- Mantiene créditos ficticios; no procesa apuestas ni premios reales.

Requiere conexión a Internet para descargar Three.js desde los CDN.
