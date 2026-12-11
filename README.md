# @dotrino/support

> **Parte del ecosistema [Dotrino](https://dotrino.com).** Dotrino es un ecosistema de aplicaciones centradas en la privacidad de los datos: tu información es tuya, y las decisiones sobre ella también — qué compartes, con quién, cuándo y por qué. Sin anuncios, sin cookies, sin rastreo de datos, sin vender tu identidad a nadie.

Web Component (`<dotrino-support>`) con un **modal de soporte/donaciones**
reutilizable por **cualquier app del ecosistema Dotrino**: las hechas en
Vue 3 y las vanilla (HTML/JS), porque es un *custom element* estándar.

## Filosofía (importante)

Cumple la regla de Dotrino: **no carga JS de terceros ni setea cookies**.
El modal es 100 % autohosteado (Shadow DOM). Lo único externo es el **enlace de
salida** (Ko-fi, PayPal, etc.) que el usuario abre explícitamente en una pestaña
nueva. No hay widget de terceros, ni pixel, ni tracking.

## Comportamiento por defecto

El trigger por defecto es la **moneda dorada del ecosistema** (embebida como
data-URI en el propio módulo — no hay que copiar ningún archivo). Es un
**elemento integrado** en el flujo (no flotante): **ubicalo vos arriba a la
derecha**, dentro de la barra/header de la app (así no se monta sobre los menús).
Para apps sin barra superior, el atributo `floating` lo fija arriba a la derecha.
Con `inline` se usa un botón de texto en lugar de la moneda.

La moneda es una **tarjeta 3D que rota en loop infinito**: muestra la cara de la
moneda (donar) ~2 s, gira mostrando el **icono de compartir** ~2 s y vuelve a
girar, indefinidamente. El hover pausa la rotación. (Respeta
`prefers-reduced-motion`.)

El modal incluye, además de los enlaces de donación, una sección **Compartir**
con botones para **WhatsApp, X, Facebook e Instagram** que comparten la **URL
actual de la página** (incluido el `#fragment`, que nunca llega al servidor).
Como Instagram no admite compartir una URL por web, su botón **copia el enlace
al portapapeles**. Personalizá la URL con `share-url` o el texto con `share-text`;
desactivá la sección con `no-share`.

Al cargar la página aparece sola una **burbuja de diálogo "Donar/Compartir"**
debajo de la moneda (extendida a la izquierda, apuntando a ella). Se oculta a los
~6 s, al abrir el modal, o cuando la ventana pierde el foco (`blur`). Además,
**el hover sobre la moneda vuelve a mostrar la burbuja** (en vez de un tooltip
nativo). Se desactiva con `no-bubble`.

El texto de la moneda y la burbuja es **bilingüe es/en** automático (detecta
`<html lang>` o el idioma del navegador; o pasale `lang="es"|"en"`).

**Dentro de la app iOS de Dotrino no hay donaciones** (≥ 0.9.2). Si la página corre en su
WebView (`window.DotrinoNative.platform()` vale `'ios'`), el modal no enseña enlaces de
donación y el texto invita a compartir. App Review solo acepta donaciones fuera de In-App
Purchase para ONG aprobadas (3.1.1 / 3.2.2). `noDonations()` se exporta, y sin DOM desde `@dotrino/support/policy` (se puede importar en Node). `noPayments()`, en el mismo sitio, es verdad dentro de **cualquier** app nativa (iOS o Android): ahí no se vende nada, ni enlaces que lleven a comprar; un servicio de pago se compra desde el navegador.

## Instalación

Los paquetes `@dotrino/*` no están en npmjs: salen del registro de Dotrino. Díselo a npm una vez por máquina:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

```bash
npm install @dotrino/support
```

## Uso

### Vanilla (HTML/JS — qrshare, ecuavoley, padel…)

```html
<script type="module" src="/node_modules/@dotrino/support/src/index.js"></script>

<dotrino-support href="https://ko-fi.com/tuusuario"></dotrino-support>
```

### Vue 3 (dotrino, messenger, mundial, chat, chess, gridgame, favicon)

```js
// en main.ts
import '@dotrino/support'
```

```vue
<dotrino-support href="https://ko-fi.com/tuusuario" lang="auto" />
```

> Si tu build de Vue se queja del tag desconocido, marcá el custom element en
> `vite.config.ts`:
> ```ts
> vue({ template: { compilerOptions: { isCustomElement: (t) => t === 'dotrino-support' } } })
> ```

## API

### Atributos

| Atributo     | Descripción |
|--------------|-------------|
| `href`       | URL de soporte única (p. ej. `https://ko-fi.com/usuario`). |
| `links`      | JSON con uno o varios enlaces: `'[{"label":"Ko-fi","href":"…"},{"label":"PayPal","href":"…"}]'`. Tiene prioridad sobre `href`. |
| `floating`   | Fija la moneda arriba a la derecha (`position:fixed`). Para apps sin barra superior. Por defecto es integrada en el flujo. |
| `inline`     | Si está presente, usa botón de texto en el flujo en vez de la moneda. |
| `hint`       | Texto del tooltip/`title` del trigger y de la burbuja. Default `"Donar/Compartir"` / `"Donate/Share"`. |
| `share-url`  | URL a compartir. Default: `window.location.href` (incluye el `#fragment`). |
| `share-text` | Texto que acompaña al enlace al compartir. Default según idioma. |
| `no-share`   | Desactiva la sección "Compartir" del modal. |
| `repo`       | `usuario/repo` o URL del repo. Añade una cara de "bug" al flipper y una sección "Reporta un error" en el modal con enlace directo a los issues. |
| `bug-href`   | URL completa a la página de issues (alternativa a `repo` si no sigue el patrón `…/issues`). |
| `discord`    | URL de invitación a Discord (`https://discord.gg/…`). Añade una sección de comunidad al modal con enlace a Discord. |
| `contact`    | Si está presente, muestra un botón **Contacto** (contorno) **arriba** de las donaciones. NO abre un enlace: **cierra el modal** y emite `cc-support-contact` para que la app haga lo suyo (p. ej. abrir su formulario de contacto). Desde 0.7.0. |
| `contact-label` | Texto del botón de contacto (override). Default `"Contacto"` / `"Contact"` según idioma. |
| `coin`       | URL de imagen para reemplazar la moneda por defecto. |
| `no-bubble`  | Desactiva la burbuja de diálogo automática. |
| `bubble-timeout` | Ms que la burbuja queda visible antes de ocultarse sola (default `6000`). |
| `cta`        | Texto del botón disparador (solo modo `inline`). Default según idioma. |
| `no-trigger` | Si está presente, no renderiza trigger; abrís el modal con `el.open()`. |
| `heading`    | Título del modal (override). |
| `message`    | Cuerpo del modal (override). |
| `lang`       | `es` \| `en` \| `auto` (default `auto`: usa `<html lang>` o el idioma del navegador). |
| `variant`    | `solid` (default) \| `ghost` — estilo del botón en modo `inline`. |

Si no pasás `label` en un enlace, se deriva del dominio (Ko-fi, PayPal, Patreon,
GitHub Sponsors) o cae al texto por defecto del idioma.

### Métodos

- `el.open()` — abre el modal.
- `el.close()` — lo cierra.

### Eventos

- `cc-support-open` y `cc-support-close` (`bubbles`, `composed`).
- `cc-support-contact` (`bubbles`, `composed`) — se emite al pulsar el botón de
  Contacto (solo con el atributo `contact`); el modal se cierra antes de emitirlo.
  Ejemplo (Vue): `<dotrino-support contact @cc-support-contact="openContactForm" />`.

### Disparar desde tu propio botón

```html
<dotrino-support id="sup" no-trigger href="https://ko-fi.com/tuusuario"></dotrino-support>
<button onclick="document.getElementById('sup').open()">☕ Invitame un café</button>
```

### Estilos

El modal vive en Shadow DOM (aislado). Para retoques expone `part`s:
`::part(trigger)`, `::part(modal)`, `::part(bubble)`, `::part(share)`,
`::part(share-btn)` y `::part(share-copied)`.

## Licencia

MIT
