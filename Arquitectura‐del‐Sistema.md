# 🏛️ Arquitectura del Sistema

El ecosistema **RustGuard Antivirus** se diseñó bajo una arquitectura **Desacoplada y Modular**. A diferencia de los sistemas de seguridad monolíticos que instalan agentes perpetuos en un sistema operativo, RustGuard se subdivide en tres componentes principales que no se comunican directamente a través de una API central, sino que comparten la misma lógica de negocio heurística y operan bajo la filosofía *Shift-Left Security*.

## 🗺️ Modelo Distribuido de Integraciones Aisladas

El sistema global asegura que la caída de un servicio (ej. El bot de Telegram) no afecte en lo absoluto la seguridad de los desarrolladores en VSCode o los pipelines de GitHub. 

```mermaid
flowchart TD
    subgraph RustGuard Ecosystem
        A[<b>GitHub Action</b><br/>DevSecOps Pipeline] -->|Fuga de Secretos & Ofuscación| E{Motor de Análisis (Python)}
        B[<b>Telegram Bot</b><br/>Sandbox Messaging] -->|Aislamiento Temporal & ClamAV| F{Motor de Análisis (Node.js)}
        C[<b>VS Code Extension</b><br/>Local IDE Scanner] -->|Regex & Binary Headers| G{Motor de Análisis (TypeScript)}
    end
    
    E -->|Bloquea Pull Requests| H((Reporte de Seguridad))
    F -->|Zero-Trace Delete| H
    G -->|Output Channel Log| H
```

## 🧩 Componentes y Capas Lógicas

### 1. Core Scanner (Python - Action)
- **Capa de Control:** Orquesta la invocación del contenedor Docker usando `action.yml`.
- **Capa de Procesamiento:** Utiliza iteradores puros del SO (`os`, `re`) ignorando dependencias basura (`node_modules`).
- **Comportamiento "Fail-Fast":** Ante una sola detección positiva de secretos quemados (API Keys, RSA), el script inyecta un `exit(1)`, rompiendo inmediatamente el Pipeline CI/CD para evitar despliegues inseguros.

### 2. Node Middleware (Node.js - Telegram)
- **Long Polling:** Mantiene una conexión activa pero pasiva con la API de Telegram, gastando nulos recursos cuando no hay archivos fluyendo.
- **Sub-Process Delegation:** En lugar de reescribir un motor antivirus gigante, actúa como middleware inyectando los archivos temporalmente al *Daemon* de ClamAV (`clamscan`) de forma asíncrona.
- **Política "Zero-Trace":** Independientemente de si ClamAV reporta virus o falla, el archivo temporal alojado es forzosamente eliminado del servidor (`fs.unlinkSync`) para evitar riesgos legales o secuestro de datos.

### 3. Native Extension Engine (TS - VSCode)
- **Capa Heurística de Triple Validación:** 
  1. *Criptografía (Hashes):* Búsqueda en memoria de Hashes SHA-256 (`KNOWN_MALWARE_HASHES`).
  2. *Heurística (Regex):* Expresiones Regulares aplicadas al texto en crudo (`SUSPICIOUS_PATTERNS`).
  3. *Cabeceras Binarias (Magic Numbers):* Inspección de los primeros 512 bytes de un archivo para validar si su extensión (`.txt`) concuerda con sus metadatos binarios (ej. `0x4D 0x5A` PE Ejecutable).

## 🗄️ Diccionario de Datos Híbrido

Para garantizar seguridad y velocidad, el proyecto NO utiliza bases de datos relacionales tradicionales (SQL).
Todos los patrones operan sobre estructuras en memoria ram al iniciar los módulos.

- **Hashes (Records/Dicts):** `{ "hash_sha256": "Threat_Name" }`
- **RegEx Patterns:** Arrays iterables con los atributos `pattern`, `threat`, y `description`.
- **Variables de Entorno:** Secretos estrictamente localizados (como el `TELEGRAM_BOT_TOKEN`) se inyectan dinámicamente mediante archivos `.env` ignorados en el control de versiones.
