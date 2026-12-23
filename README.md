# Drako — Bot de WhatsApp gratis

**Drako** (D-R-A-K-O) es un bot de WhatsApp en español hecho con Node.js y Baileys. Es la versión simplificada: un solo menú, grupo básico con anti-link, stickers solo de imagen, música como audio y vídeos por link.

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

## ⚠️ IMPORTANTE: instala las dependencias ANTES de arrancar

### ✅ En Termux (Android)
```bash
pkg update -y
pkg upgrade -y
pkg install nodejs git ffmpeg imagemagick python -y
pip install yt-dlp
```

### ✅ En Linux / Ubuntu / Debian
```bash
sudo apt update -y
sudo apt install -y nodejs npm git ffmpeg imagemagick python3 python3-pip
pip3 install yt-dlp
```

### ✅ En Cloud Shell (Google / Azure)
Ya trae `git`, `node` y `python`. Instala `yt-dlp` con `pip install --user yt-dlp`.

### ✅ En Docker (24/7)
El `Dockerfile` ya instala `ffmpeg` e `imagemagick`. Si quieres descargas con yt-dlp: `pip install yt-dlp` dentro de la imagen o tu entorno.

## 📋 Instalación simple (copia y pega uno por uno)

Abre Termux y pega estos comandos **uno por uno**, en este orden:

```bash
pkg update -y
```

```bash
pkg upgrade -y
```

```bash
pkg install nodejs git ffmpeg imagemagick python -y
```

```bash
pip install yt-dlp
```

```bash
git clone https://github.com/Commander-X777/Drako-Bot.git
```

```bash
cd Drako-Bot
```

```bash
npm install
```

```bash
npm start
```

Al arrancar, escribe el número de WhatsApp del bot (con código de país, sin `+`) y luego vincula con el código **`PTODRAKO`**:
WhatsApp → ⋮ → Dispositivos vinculados → Vincular un dispositivo → Vincular con número de teléfono → `PTODRAKO`.

Para actualizar después:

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

### Todos los comandos del menú
`.menu` `.ping` `.grupo` `.todos` `.fantasmas` `.actividad` `.kickfantasmas` `.mute` `.unmute` `.kick` `.antilink` `.sticker` `.s` `.toimg` `.play` `.mp4`

## 🚀 Instalación en Termux

```bash
git clone https://github.com/Commander-X777/Drako-Bot.git
cd Drako-Bot
npm install
npm start
```

La primera vez te pedirá el número de WhatsApp del bot (con código de país, sin `+`). El código de vinculación es siempre **`PTODRAKO`**. En tu teléfono: WhatsApp → ⋮ → Dispositivos vinculados → Vincular un dispositivo → Vincular con número de teléfono → escribe `PTODRAKO`.

No borres la carpeta `session/` o tendrás que vincular de nuevo.

## 🔄 Actualizar

```bash
cd ~/Drako-Bot
git pull
npm install
npm start
```

## 🐳 Docker (24/7)

```bash
git pull
docker compose up -d --build
docker compose logs -f
```

## ⚙️ Configuración

Edita `config.js` para prefijos, imágenes y sesión. El nombre **Drako** y el crédito **By Joji Fan x Friends** están fijados en el código y no se pueden quitar ni cambiar editando `config.js`. La foto del menú está en `assets/menu.jpg` (puedes reemplazarla por la tuya).

---
_By Joji Fan x Friends_
