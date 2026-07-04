# 💻 Guía de Usuario: VS Code Local Scanner

**RustGuard VS Code Extension** es una herramienta de ciberseguridad *Offline* integrada como plugin nativo al editor Visual Studio Code. Analiza tus archivos de proyecto mediante validación criptográfica (SHA-256) e inspección heurística de cabeceras, sin necesidad de enviar tu código a la nube ni instalar binarios de terceros.

## 🧠 Características del Motor de Escaneo

La extensión usa una triple capa validación:
1. **Verificación de Firma Exacta:** Extrae el Hash SHA-256 del archivo y cruza los resultados contra una lista negra de troyanos conocidos y archivos de prueba de la industria (EICAR).
2. **Análisis de Cabeceras Binarias:** Extrae los primeros 512 bytes crudos del archivo (buffer slice). Si detecta la firma hexadecimal `0x4D 0x5A` (PE - Archivo Ejecutable Portátil de Windows) en un archivo que afirma ser un `.txt` o `.png`, lanza una alarma de doble extensión o enmascaramiento.
3. **Escáner Regex de Texto:** (Ignora archivos > 10MB para salvar RAM). Busca funciones ofuscadas y ejecutores remotos de Powershell incrustados de forma maliciosa.

## 🚀 Instalación en VS Code

Puedes desplegar la extensión usando su paquete empaquetado o compilarla tú mismo.

### Método 1: Instalar mediante Archivo VSIX (Fácil)
1. Abre VS Code y dirígete a la barra lateral izquierda al menú **Extensiones** (`Ctrl+Shift+X`).
2. En la parte superior de ese panel, haz clic en el ícono de 3 puntos `...` (Vistas y Más Acciones).
3. Selecciona la opción **"Instalar desde VSIX..."** (Install from VSIX...).
4. Navega hasta encontrar el archivo `rustguard-vscode-1.0.3.vsix` y presiona Aceptar. 

### Método 2: Compilación y Pruebas (Desarrolladores)
1. Abre la carpeta del código fuente de la extensión en VS Code.
2. Abre la terminal (`Ctrl+Ñ`) y ejecuta `npm install` para instalar los tipados de Node y VSCode.
3. Compila el motor TypeScript escribiendo `npm run compile`.
4. Pulsa `F5`. Se abrirá una nueva ventana (Extension Development Host) con el plugin cargado y listo para ser probado.

## 🎮 Interfaz de Usuario: Cómo Analizar un Archivo

La herramienta fue diseñada para integrarse pasivamente en el menú del editor.

1. Navega por tu **Explorador de Archivos** en la barra lateral de tu proyecto.
2. Haz **clic derecho** sobre cualquier archivo sospechoso.
3. Haz clic en **"Escanear con RustGuard Antivirus"**.
4. Verás una barra de progreso que indica `Analizando...` en la parte inferior derecha.

### 📝 Resultados de Análisis
- **✅ Seguro:** Recibirás una notificación sutil indicando que el archivo no presentó coincidencias maliciosas.
- **🚨 Alerta Crítica:** VS Code levantará un Warning interactivo. Si pulsas en el botón **Ver Detalles**, se desplegará el "Panel de Salida" (Output Channel) de RustGuard, donde leerás la ruta del archivo, peso en bytes, y una lista pormenorizada de cada regla heurística o firma que violó dicho documento.
