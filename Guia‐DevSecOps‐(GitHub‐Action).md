# 🐙 Guía de Usuario: DevSecOps Action

**RustGuard DevSecOps** es un escáner de seguridad diseñado para ejecutarse como una [GitHub Action](https://github.com/features/actions). Audita los repositorios en tiempo real en busca de archivos, firmas y patrones de código maliciosos para prevenir ataques a la cadena de suministro (Supply Chain Attacks).

## 🚀 Capacidades

- **Secret Scanning:** Descubre tokens de acceso de AWS, contraseñas quemadas (hardcodeadas), tokens de GitHub (PATs) y claves privadas RSA/OpenSSH filtradas accidentalmente por los programadores.
- **Payload Detection:** Identifica patrones de descarga y ejecución en cadena (`curl ... | bash` o `Invoke-WebRequest | Invoke-Expression`).
- **Ofuscación:** Advierte el abuso de funciones de ejecución dinámica (ej. `eval(base64_decode(...))`) en lenguajes interpretados.

## 🛠️ Instalación en tu Repositorio

La instalación no requiere descargas locales. Basta con agregar un archivo `.yml` a la carpeta oculta `.github/workflows/` de tu repositorio.

1. Navega a la raíz de tu proyecto en GitHub o localmente.
2. Crea el directorio `.github/workflows/` si no existe.
3. Crea un archivo llamado `rustguard_security.yml` y pega el siguiente código:

```yaml
name: DevSecOps Security Scan
on: [push, pull_request]

jobs:
  rustguard_scan:
    runs-on: ubuntu-latest
    name: Escaneo de Seguridad con RustGuard
    steps:
      - name: Descargar el código fuente
        uses: actions/checkout@v3

      - name: Ejecutar RustGuard Antivirus
        uses: IkerASierraR/action_rustguard@main
        with:
          # Opcional: Ruta relativa al directorio a escanear (por defecto: '.')
          scan-path: '.'
```

## ⚙️ Parámetros de Configuración (Inputs)

| Input | Requerido | Por defecto | Descripción |
| :--- | :---: | :---: | :--- |
| `scan-path` | ❌ No | `.` (Raíz) | Define un subdirectorio específico a escanear. Útil si solo deseas auditar la carpeta `src/` e ignorar la documentación. |

## 🔎 Interpretando los Resultados

Cuando envíes tus cambios (hagas Push) hacia GitHub:

1. Ve a la pestaña **Actions** en tu repositorio.
2. Si el código está limpio, el workflow se marcará en **Verde (Éxito)**.
3. Si el escáner encuentra una vulnerabilidad, el proceso devolverá un código de error de sistema, deteniendo el Pull Request de fusionarse. Podrás expandir los Logs en GitHub para ver qué archivo exacto causó la falla y cuál fue la vulnerabilidad descubierta (ej. *'Found AWS Token in config.js'*).
