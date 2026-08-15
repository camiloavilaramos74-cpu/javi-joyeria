# Cómo personalizar esta plantilla para un cliente nuevo

Plantilla de landing page para joyerías (oro laminado, bisutería fina, etc.),
lista para subir por FTP/File Manager a Hostinger o cualquier hosting estático.
Sin build, sin npm, sin frameworks — solo `index.html`, `styles.css` y `main.js`.

Marca de ejemplo usada en la plantilla: **Lunaria**. Reemplázala por la marca del cliente.

---

## 1. Colores y tipografía (5 minutos)

Todo el color del sitio sale de las variables en la **sección 1 de `styles.css`**
(las primeras ~30 líneas del archivo). Cambia estos 8 valores y el sitio entero
se retiñe automáticamente:

```css
--bg          /* fondo general */
--bg-2        /* fondo alterno de secciones */
--paper       /* tarjetas */
--ink         /* texto principal */
--gold        /* acento dorado — cambia por plata (#c0c0c8), rosa (#e0b8c4), etc. */
--gold-dark
--wine        /* color de botones principales — cambia por el color de marca del cliente */
--wine-dark
```

Si el cliente no vende joyas en tono dorado (por ejemplo, plata o acero), cambia
`--gold` / `--gold-dark` / `--gold-pale` por su metal y ajusta `--wine` al color
de marca.

Tipografías (también en la sección 1):

```css
--font-display  /* títulos — Playfair Display por defecto */
--font-script   /* logo — Cormorant Garamond itálica por defecto */
--font-sans     /* texto de cuerpo — Inter por defecto */
```

Si cambias las fuentes, actualiza también el `<link>` de Google Fonts en el
`<head>` de `index.html` (línea con `fonts.googleapis.com`).

---

## 2. Textos e imágenes que SIEMPRE debes cambiar por cliente

Busca estos marcadores `⚙️ EDITA` dentro de `index.html` — están puestos justo
donde hay que tocar algo:

| Qué | Dónde | Cómo |
|---|---|---|
| Nombre de la marca | `<a class="logo">Lun<em>aria</em></a>` (aparece 2 veces: nav y footer) | Cambia el texto, deja el `<em>` para la parte en dorado |
| Número de WhatsApp | Busca `573000000000` (aparece 6 veces) | Reemplaza por el número real, formato `57` + 10 dígitos sin `+` ni espacios |
| Favicon | `<link rel="icon" ...>` en el `<head>` | Puedes dejar el emoji 💍 o subir un `favicon.ico`/`.svg` propio |
| Fotos de producto | `assets/img/product-1.jpg` a `product-4.jpg` | Sube fotos reales del cliente con el mismo nombre de archivo, o cambia el `src` |
| Fotos de colecciones | `assets/img/cat-*.jpg` (7 archivos) | Igual que arriba |
| Foto de héroe | `assets/img/hero.jpg` | Imagen ancha, buena luz, la pieza debe verse bien incluso con el texto encima |
| Precios y nombres de producto | Bloques `<article class="product-card">` | Texto plano, edítalo directamente |
| Niveles de precio mayorista | Sección `id="mayoristas"` | Cambia porcentajes, montos mínimos y textos de cada `.tier-card` |
| Preguntas frecuentes | Sección `id="preguntas-frecuentes"` | Cada `<details class="faq-item">` es una pregunta; agrega o quita las que necesites |
| Contacto en el footer | Bloque `<div class="footer-col"><h4>Contacto</h4>` | Correo, ciudad y WhatsApp reales |
| Año del copyright | `<span data-year>` | Se actualiza solo por JS; el texto de respaldo dice 2026 |
| Redes sociales | `.footer-social` | Cambia los `href="#"` por los perfiles reales; si falta una red, borra el `<a>` |

**Nota de imágenes:** las fotos que trae la plantilla son de banco de imágenes
libres (créditos en `assets/credits.json`), solo para maquetar. Para un cliente
real, siempre reemplázalas por fotografía propia del producto.

---

## 3. Secciones y cuántas tarjetas duplicar

- **Productos destacados** (`id="catalogo"`): 4 tarjetas `.product-card` por
  defecto. Para agregar una quinta, copia un bloque `<article class="product-card">`
  completo y pégalo dentro de `.product-grid`.
- **Colecciones** (`id="colecciones"`): 7 tarjetas `.collection-card`. Mismo
  proceso — copia un `<a class="collection-card">` y cambia imagen + nombre.
- **Niveles de precio**: pensada para exactamente 3 niveles (Detal / Por mayor /
  Gran mayor). Si el cliente no maneja venta mayorista, puedes borrar toda la
  sección `id="mayoristas"` del HTML.
- **FAQ**: agrega o quita bloques `<details class="faq-item">` libremente,
  no hay límite técnico.

---

## 4. Antes de entregar al cliente — checklist rápido

- [ ] Nombre de marca cambiado en nav y footer.
- [ ] WhatsApp real en las 6 apariciones (usa buscar-y-reemplazar de tu editor).
- [ ] Fotos reales del producto (o al menos que combinen con el rubro del cliente).
- [ ] Colores ajustados a la marca (aunque sea solo `--gold` y `--wine`).
- [ ] Enlaces `href="#"` de "Ver todos los productos" y colecciones apuntan a
      donde corresponda (su catálogo, su Instagram, WhatsApp, etc.).
- [ ] Abre `index.html` haciendo doble clic — debe verse y funcionar completo
      sin servidor.
- [ ] Prueba en el celular (DevTools → modo responsive) que el menú hamburguesa
      abra y cierre bien.

---

## 5. Subir a Hostinger (o cualquier hosting estático)

1. Sube **toda la carpeta** por File Manager o FTP, incluyendo el archivo
   `.htaccess` (puede estar oculto — asegúrate de que tu cliente FTP muestre
   archivos ocultos).
2. La carpeta `tools/` es solo de uso interno (contiene la lista de búsquedas
   usada para bajar las fotos de ejemplo) — puedes borrarla antes de subir,
   no la usa el sitio.
3. Cada vez que cambies `styles.css` o `main.js` después del primer deploy,
   sube el archivo Y sube también `index.html` cambiando el número de versión
   `?v=20260815` por la fecha del día (por ejemplo `?v=20260910`). Esto evita
   que el navegador del cliente muestre una versión vieja en caché. Hay dos
   apariciones: una en el `<link rel="stylesheet">` y otra en el `<script src="main.js">`.

---

## 6. Qué NO tocar (a menos que sepas lo que haces)

- La estructura de clases CSS (`.hero`, `.product-card`, etc.) — cambiarlas
  rompe el diseño responsive.
- `main.js` — ya está listo y no necesita edición para un cliente nuevo. Solo
  tócalo si quieres agregar comportamiento nuevo.
- El atributo `data-reveal` en varios elementos — controla la animación de
  aparición al hacer scroll.
