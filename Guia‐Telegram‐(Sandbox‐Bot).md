# 🤖 Guía de Usuario: Sandbox Telegram Bot

**RustGuard Telegram Bot** es una herramienta de seguridad que se integra directamente como un bot de mensajería instantánea. Utiliza el reconocido motor de bases de datos de firmas libres **ClamAV** para escanear documentos, ejecutables o zips subidos por los usuarios a un chat.

## 🛠️ Requisitos Previos (Para Administradores)

Si deseas desplegar (hostear) este bot en tu propia máquina o VPS Linux:

1. **Node.js** (v14 o superior recomendado) y NPM.
2. **ClamAV:** Motor antivirus instalado.
   - *Windows:* Los binarios (`clamscan.exe`) deben ubicarse dos niveles arriba en `bin/clamav/`, y la base de datos en `clamav_db/`.
   - *Linux:* `sudo apt install clamav` y actualiza la base de datos con `freshclam`.
3. **Token de API:** Obtén un token secreto a través de [@BotFather](https://t.me/BotFather) en Telegram.

## 🚀 Instalación y Despliegue

1. Clona la carpeta del bot en tu servidor.
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Copia la plantilla de secretos y configúrala:
   ```bash
   cp .env.example .env
   ```
4. Abre `.env` y coloca tu token: `TELEGRAM_BOT_TOKEN="123:ABC..."`.
5. Ejecuta el bot:
   ```bash
   npm start
   ```
El mensaje *RustGuard Telegram Bot iniciado...* confirmará que estás en línea.

## 📱 Uso Práctico (Para Usuarios Finales)

1. Ingresa a la app de Telegram desde tu celular o computadora.
2. Busca el nombre de usuario de tu bot.
3. Envía el comando `/start` para recibir un mensaje de bienvenida.
4. **Envía o reenvía cualquier archivo** (Documentos Office, PDFs, Ejecutables).
5. El bot descargará el archivo en un Sandbox (carpeta temporal de Node.js).
6. Segundos después, recibirás un dictamen:
   - ✅ **SEGURO:** Si ClamAV no emite la firma "FOUND".
   - 🚨 **PELIGRO! MALWARE DETECTADO:** Si se emite una alerta, el bot expondrá el nombre exacto de la amenaza.

### 🧹 Política "Zero-Trace"
Por razones de seguridad perimetral y privacidad, RustGuard elimina obligatoriamente los archivos temporalmente descargados milisegundos después de emitir el dictamen. Ni los creadores ni los administradores del bot almacenarán tus documentos en caché.
