# 📏 Estándares de Desarrollo y Contribución

Mantener la calidad del software (SQA) en un proyecto construido sobre Python, TypeScript y JavaScript puro requiere la definición de convenciones unificadas. Si planeas enviar un *Pull Request* a RustGuard, por favor adhiérete a estas normativas.

## 1. Convenciones Semánticas Universales

* **Idioma de Funciones y Variables:** Todo el código fuente (algoritmos, variables, clases) **DEBE** escribirse estrictamente en **Inglés**. Ej: `checkBinaryHeaders()`.
* **Idioma de Logs y UI:** Los mensajes orientados al usuario (`console.log`, Output Panels en VS Code, Respuestas en Telegram) **DEBEN** redactarse profesionalmente en **Español** (UTF-8).
* **Constantes Estáticas:** Todas las estructuras de datos predefinidas se redactan en `UPPER_SNAKE_CASE`. Ej: `KNOWN_MALWARE_HASHES`.

## 2. Ecosistema Python (GitHub Action)

El corazón de DevSecOps (`scanner.py`) se adhiere a la **Guía PEP-8**.

* **Nomenclatura:** Uso de `snake_case` para variables y métodos (Ej. `scan_directory()`).
* **Dependencias:** Minimizar a cero el uso de librerías externas (como `pip install`) para asegurar que el escáner sea 100% nativo y ultraligero (`re`, `sys`, `os`, `hashlib`).
* **Manejo de Tuberías:** Los errores críticos deben forzar una salida temprana usando `sys.exit(1)`.

## 3. Ecosistema TypeScript (VS Code Extension)

* **Nomenclatura:** Variables lógicas en `camelCase`. Clases e Interfaces en `PascalCase`.
* **Tipado Estricto:** Prohibido el uso de la palabra reservada `any`. Todos los parámetros y retornos de función deben estar firmados explícitamente (`strict: true` en `tsconfig.json`).
* **Restricciones de Memoria (File System):** Prohibido usar `fs.readFileSync` sin antes verificar el tamaño del archivo (`stats.size`). Para lectura binaria (Magic Numbers), usar Buffers limitados a 512 bytes para evitar sobrecarga del editor V8.

## 4. Ecosistema Node.js (Telegram Bot)

* **Módulos:** Todo el proyecto funciona bajo ES Modules (`import/export`), descartando la sintaxis legada de `require`.
* **Asincronía Segura:** Obligatorio utilizar `async/await`. Ningún proceso de red (descargas de archivos de Telegram) debe bloquear el hilo principal.
* **Manejo de Errores Silenciosos (Silent Fails):** Dado que la manipulación de archivos descargados temporalmente puede arrojar excepciones de permiso, el bloque `try...finally` es obligatorio para asegurar la instrucción `fs.unlinkSync(tempFilePath)` pase lo que pase, sosteniendo nuestra promesa legal de privacidad.
