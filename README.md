# Magnacel

Sitio web de Magnacel, venta de celulares. Es una página estática: no necesita instalación ni compilación.

## Ver el sitio

```
python3 -m http.server 8000
```

Abre http://localhost:8000. Conviene usar un servidor en vez de abrir `index.html` directo, porque la página lee `fotos.json` y `videos.json`.

## Qué editar

Los datos de la tienda están en `index.html`, bajo "DATOS DE LA TIENDA": números de WhatsApp, moneda, categorías (`POS`), equipos y precios (`EQUIPOS`), oferta (`OFERTA_ACTIVA`, `OFERTA_FIN`) y organigrama (`EQUIPO`).

## Fotos y videos

- `fotos.json` relaciona a cada persona del organigrama con su foto: `{"fredy": "fotos/fredy.jpg"}`.
- `videos.json` lista los videos: `[{"id": "v1", "t": "Título", "v": "videos/v1.mp4", "p": "videos/v1.jpg"}]`.

Los botones para subir fotos y videos solo funcionan en la versión de Claude. Aquí se agregan los archivos y se editan estos dos JSON.

## Pendiente

- Los equipos y precios son de ejemplo.
- Confirmar los números de WhatsApp.

Mapas © colaboradores de OpenStreetMap.

## Contador de visitantes

El pie de la página muestra las visitas guardadas en Supabase (proyecto "magnacel", función `visitas`). Cuenta una vez al día por navegador y solo guarda el total. Solo se activa en `github.io`; si el sitio cambia de dominio, hay que actualizar esa condición en `index.html`.
