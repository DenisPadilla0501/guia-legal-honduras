# Guía legal Honduras · Elaborado por Denis Padilla

Aplicación web (PWA) que se instala en celular, tablet o computadora y funciona sin conexión.

## Contenido del paquete

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La guía completa |
| `manifest.json` | Nombre, colores e íconos de la app |
| `sw.js` | Guarda la guía en el dispositivo para usarla sin internet |
| `jszip.min.js` | Librería que genera los formatos en Word |
| `icons/` | Íconos de la app |

## Subirla a GitHub Pages (una sola vez)

1. Entra a github.com e inicia sesión.
2. Botón **New** (nuevo repositorio). Nombre sugerido: `guia-legal-honduras`. Marca **Public** y crea el repositorio.
3. En el repositorio: **Add file → Upload files**. Arrastra **todo el contenido** de esta carpeta (incluida la carpeta `icons`), no la carpeta comprimida. Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y pulsa **Save**.
5. Espera 1 o 2 minutos. La dirección será:
   `https://TU-USUARIO.github.io/guia-legal-honduras/`

## Instalarla en el teléfono

- **Android (Chrome):** abre la dirección → menú ⋮ → **Instalar app** (o *Agregar a pantalla principal*).
- **iPhone / iPad (Safari):** abre la dirección → botón **Compartir** → **Agregar a inicio**.
- **Computadora (Chrome o Edge):** ícono de instalar en la barra de dirección.

Ábrela una vez con internet; después funciona sin conexión.

## Actualizar la guía

1. Sube el nuevo `index.html` al repositorio (Add file → Upload files, reemplaza el anterior).
2. Abre `sw.js` en GitHub (ícono del lápiz) y cambia el número de `VERSION` (por ejemplo `2027.01.15`). Guarda.
3. Los teléfonos reciben la nueva versión la próxima vez que abran la app con internet.

## Nota

Si el repositorio es público, cualquiera con la dirección puede ver la guía. Es material de referencia: no sustituye el análisis del caso concreto.
