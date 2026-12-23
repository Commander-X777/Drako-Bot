# Drako — Bot de WhatsApp gratis

**Drako** (D-R-A-K-O) es un bot de WhatsApp en español hecho con Node.js y Baileys. Es la versión simplificada: un solo menú, grupo básico con anti-link, stickers solo de imagen, música como audio y vídeos por link. Su instalación está pensada para personas que **nunca han usado Termux**: solo sigue los pasos en orden, copiando y pegando un comando a la vez.

> 👑 Creador fijo: **Joji Fan x Friends** · Bot: **Drako**

![Drako](assets/menu.jpg)

## 📋 Comandos (un solo menú: `.menu`)

**ℹ️ Info:** `.menu` `.ping` `.grupo`

**👥 Grupo:** `.todos` `.fantasmas` `.actividad`

**🛡️ Moderación (solo admins):** `.kickfantasmas` `.mute` `.unmute` `.kick` `.antilink on/off` (mute/kick también al responder un mensaje)

**🎨 Stickers (solo imágenes):** `.sticker` `.s` `.toimg`

**🎵 Música y vídeos:** `.play [canción]` (envía la canción como audio MP3 guardable) · `.mp4 [link]` (descarga y envía el vídeo del link)

### Lo que Drako NO tiene

Sin IA, sin stickers de audio ni de vídeo (solo imágenes), sin anti-spam (solo anti-link), sin `.allmenu` (un solo menú), sin promote/demote/warn/tag/welcome/goodbye, sin anime/gacha/economía/perfiles/sockets/packs ni buscadores. Esos comandos responden como desconocidos.

Prefijos múltiples: `. / ! # $ % & * - +` (ejemplo: `.menu`, `!menu`, `$menu`).

---

## 📱 Instalación en Termux, paso a paso (para principiantes)

### Antes de empezar necesitas

Un celular Android 7 o superior, conexión a internet, unos 500 MB libres y un número de WhatsApp que actuará como bot. Ese número debe tener WhatsApp instalado, porque la vinculación se hace desde ese teléfono. Si puedes, usa un número aparte para el bot; si no, tu propio número también funciona, pero el bot responderá desde tu cuenta.

### Paso 0 — Instala Termux (solo la primera vez)

Descarga Termux **solo desde su fuente oficial**: entra a [F-Droid](https://f-droid.org/en/packages/com.termux/) y pulsa **Download APK**. La alternativa oficial es [GitHub Releases](https://github.com/termux/termux-app/releases), donde en Android 7 o superior debes elegir la variante `apt-android-7`. No uses la versión de Play Store (está desactualizada) ni APKs descargados de Telegram o páginas raras. Instala el APK y, si Android te lo pide, permite la instalación desde esa fuente. Si ya tenías Termux de otra fuente y te da error al actualizar, desinstálalo por completo y vuelve a instalarlo desde F-Droid.

### Cómo pegar comandos en Termux

Termux es la pantalla negra. Para pegar un comando, **mantén presionada la pantalla → Pegar**, y después pulsa la tecla **Enter** de tu teclado. Pega los comandos **uno por uno, en orden**, y espera a que cada uno termine antes de pegar el siguiente: sabrás que terminó cuando vuelva a aparecer el símbolo `~ $`. Algunos pasos tardan varios minutos; es normal, no cierres Termux ni lo interrumpas.

### Paso 1 — Actualiza Termux

```bash
pkg update -y
```

### Paso 2 — Instala las actualizaciones

```bash
pkg upgrade -y
```

### Paso 3 — Instala las dependencias (Node.js, Git, FFmpeg, ImageMagick y Python)

```bash
pkg install nodejs git ffmpeg imagemagick python -y
```

### Paso 4 — Instala yt-dlp (para `.play` y `.mp4`)

```bash
pip install yt-dlp
```

Si este paso falla, vuelve a intentarlo; sin yt-dlp el bot sí enciende, pero `.play` y `.mp4` no podrán descargar.

### Paso 5 — Descarga Drako desde GitHub

```bash
git clone https://github.com/Commander-X777/Drako-Bot.git
```

Si te dice que la carpeta ya existe, no pasa nada: salta al Paso 6.

### Paso 6 — Entra a la carpeta del bot

```bash
cd Drako-Bot
```

### Paso 7 — Instala las librerías del bot

```bash
npm install
```

Este paso tarda unos minutos la primera vez. Es normal ver muchas líneas de texto.

### Paso 8 — Enciende el bot

```bash
npm start
```

### Paso 9 — Vincula tu WhatsApp con el código `PTODRAKO`

La primera vez, Termux te pedirá el número de WhatsApp del bot. Escríbelo **con código de país, sin `+` y sin espacios**. Por ejemplo, México es `52` más tus 10 dígitos, España es `34` más 9 dígitos, Colombia es `57` más 10 dígitos y Argentina es `54` más 10 dígitos. Después el bot pedirá el código de emparejamiento: en tu teléfono abre WhatsApp → **⋮ → Dispositivos vinculados → Vincular un dispositivo → Vincular con número de teléfono** y escribe **`PTODRAKO`** (sin guión). El código caduca rápido, así que escríbelo enseguida; si ya no sirve, pulsa `Ctrl+C` en Termux, repite `npm start` y pide uno nuevo.

Cuando Termux muestre que el bot está conectado, abre el chat con el número del bot en WhatsApp y manda `.menu` para comprobar que responde. **Deja Termux abierto**: el bot solo trabaja mientras Termux sigue corriendo. Para detenerlo, pulsa `Ctrl+C`; para encenderlo otra vez, abre Termux, entra con `cd ~/Drako-Bot` y corre `npm start` (sin volver a vincular, mientras no borres la carpeta `session/`).

---

## 🔋 Que el bot no se duerma en tu celular

En un teléfono, Android puede cerrar Termux para ahorrar batería y el bot dejará de responder. Para reducirlo, en los ajustes de Android entra a **Aplicaciones → Termux → Batería** y elige **Sin restricciones**, y dentro de Termux puedes correr `termux-wake-lock` si tu versión lo trae. Aun así, ten presente que un celular no es un servidor 24/7: si cierras Termux o reinicias el teléfono, el bot se detiene y debes encenderlo de nuevo. Para tenerlo encendido todo el día sin depender del teléfono, usa la instalación en Docker de más abajo en una computadora o servidor.

## 🔄 Actualizar Drako

Con Termux abierto, pega estos comandos uno por uno (no borres `session/` ni `data/`, o perderás la vinculación):

```bash
cd ~/Drako-Bot
```

```bash
git pull
```

```bash
npm install
```

```bash
npm start
```

## 🛠️ Si algo falla, prueba esto

| Problema | Solución |
|---|---|
| `pkg: command not found` | Termux está mal instalado o es de Play Store. Desinstálalo y reinstálalo desde F-Droid (Paso 0). |
| `git clone` dice que la carpeta ya existe | Ya lo descargaste antes. Ve directo al Paso 6 (`cd Drako-Bot`). |
| `npm install` se traba o da error | Revisa tu internet y repite el Paso 3 y luego `npm install`. |
| El código `PTODRAKO` no es aceptado o ya expiró | Pulsa `Ctrl+C`, corre `npm start` de nuevo y escribe el código rápido, sin guión. |
| El bot se conectó pero no responde | Confirma que Termux sigue abierto y corriendo, que escribes al chat del número correcto y que el comando es exactamente `.menu`. Si Termux se cerró, ábrelo y corre `npm start`. |
| Aparece “sesión cerrada” (`loggedOut`) | Dentro de la carpeta del bot corre `rm -rf session` y luego `npm start` para vincular de nuevo. |
| `.play` o `.mp4` fallan | Repite el Paso 4 (`pip install yt-dlp`) y reintenta; a veces YouTube bloquea descargas por un rato. |
| El bot se detiene al apagar la pantalla | Quita la optimización de batería de Termux (ver sección anterior). |

## 🖥️ Otras formas de instalar (opcional, avanzado)

En Linux/Ubuntu/Debian: `sudo apt update -y`, `sudo apt install -y nodejs npm git ffmpeg imagemagick python3 python3-pip` y `pip3 install yt-dlp`. En Cloud Shell (Google/Azure) ya vienen `git`, `node` y `python`; solo instala yt-dlp con `pip install --user yt-dlp`. En ambos casos sigues con los mismos Pasos 5 a 9.

### 🐳 Docker (24/7)

El `Dockerfile` ya instala FFmpeg, ImageMagick, Python y yt-dlp:

```bash
git pull
docker compose up -d --build
docker compose logs -f
```

La primera vez vincula con el mismo código `PTODRAKO` desde los logs. No borres las carpetas `session/` ni `data/` o tendrás que vincular de nuevo.

## ⚙️ Configuración

No necesitas tocar nada para empezar. Si más adelante quieres cambiar prefijos o imágenes, edita `config.js` y reinicia el bot; el nombre **Drako** y el crédito **By Joji Fan x Friends** están fijados en el código y no se pueden quitar ni cambiar. La foto del menú está en `assets/menu.jpg` (puedes reemplazarla por la tuya).

---
_By Joji Fan x Friends_
