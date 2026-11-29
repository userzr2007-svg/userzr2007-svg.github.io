# Zr Técnico — página web (Nayson, Baní)

Página hecha a medida para vender tres servicios: **mantenimiento de PC y laptop**,
**infraestructura para streamers** y **grabación/edición de video**, con un
**formulario que genera la solicitud lista para enviar por correo o por Instagram DM**
(no necesita servidor ni base de datos).

**Publicada en:** https://userzr2007-svg.github.io/

## Datos ya configurados

| Dato | Valor |
|---|---|
| Marca | Zr Técnico |
| Persona | Nayson |
| Ciudad | Baní, República Dominicana |
| Instagram | [@nayson_bertran](https://instagram.com/nayson_bertran) |
| Correo | naysonyt453@gmail.com |
| Horario | Lun a sáb · 9:00 a. m. – 5:00 p. m. |
| WhatsApp | *(no tiene: el sitio no lo muestra)* |

Todo eso se cambia en el bloque `CONFIG` al inicio del `<script>`, al final del archivo:

```js
const CONFIG = {
  marca: "Zr Técnico",
  ciudad: "Baní, República Dominicana",
  instagram: "nayson_bertran",   // sin @
  email: "naysonyt453@gmail.com",
  horario: "Lun a sáb · 9:00 a. m. – 5:00 p. m."
};
```

## Cómo llegan las solicitudes

El visitante llena el formulario y pulsa **Preparar solicitud**. El sitio arma el mensaje completo
y ofrece tres caminos:

1. **Abrir Instagram** → abre el DM directo (`ig.me/m/nayson_bertran`) y copia el mensaje al
   portapapeles para que solo lo pegue en el chat.
2. **Enviar por correo** → abre su cliente de correo con todo escrito y dirigido a tu Gmail.
3. **Copiar mensaje** → para pegarlo donde quiera (WhatsApp, Discord, etc.).

No se envía nada automáticamente: no hay backend, así que no se pierde nada y no hay costo de hosting.

## Cómo verla y publicarla

- Abrir: doble clic en `index.html`.
- **Netlify Drop**: `app.netlify.com/drop` y arrastra la carpeta → te da un enlace público.
- **GitHub Pages**: sube la carpeta a un repo → Settings → Pages → rama `main`, raíz.
- **Vercel**: `npx vercel` dentro de la carpeta.

## Qué puedes personalizar

| Qué | Dónde |
|---|---|
| Colores (negro + lima técnico) | variables en `:root` al inicio del `<style>` |
| Textos de servicios, paquetes, FAQ | secciones `#servicios`, `#paquetes`, `#faq` |
| Horario de atención | `CONFIG.horario` (y el texto en el pie) |
| Tarjeta del hero (temperaturas) | `div.check` |

Si cambias el nombre de un servicio, cámbialo también en las `<option>` del `<select id="servicio">`
y en `RECS` dentro del script (para que el diagnóstico express lo recomiende bien).

## Incluye

- Diseño propio: hero con reporte técnico animado, cinta de palabras, tarjetas con líneas de 1px.
- **Diagnóstico express**: 3 preguntas → recomienda el servicio y rellena el formulario.
- Responsive, navegación por teclado, `aria-pressed`, `aria-live` y respeto a `prefers-reduced-motion`.
- Sin dependencias ni build: un solo archivo.

## Ideas para cuando quieras crecer

- Añadir fotos reales de trabajos (antes/después) en `#servicios`.
- Precios fijos por paquete (hoy dice "Cotizar").
- Un número de WhatsApp cuando lo tengas: basta agregar `whatsapp` en `CONFIG` y un botón extra.
