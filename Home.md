# 🛡️ Bienvenido a la Wiki de RustGuard Antivirus

**RustGuard Antivirus** es un ecosistema de seguridad proactiva y descentralizada (*Shift-Left Security*), diseñado originalmente como proyecto universitario y escalado para proveer protección *Omnicanal* (en tránsito, en nube y en local).

## 📖 ¿Qué es RustGuard?

Para organizaciones de software y usuarios modernos que requieren seguridad ágil y no intrusiva, **RustGuard Antivirus** es una suite modular de seguridad preventiva que provee escaneo heurístico y de firmas directamente en las plataformas de trabajo continuo (GitHub, VSCode, Telegram). 

A diferencia de los antivirus de disco tradicionales, RustGuard filtra el malware *antes* de que llegue a compilarse o a dañar el ecosistema local, de forma ligera, con costo $0 y respeto absoluto por la privacidad (Zero-Trace).

---

## 🧩 Ecosistema y Módulos

RustGuard no es un monolito, sino un conjunto de **3 sistemas integrados** que puedes explorar en profundidad en esta Wiki:

| Subsistema | Plataforma | Propósito Principal | Enlace a la Guía |
| :--- | :--- | :--- | :--- |
| **RustGuard DevSecOps** | GitHub Actions | Auditoría de Pipelines, detección de secretos y payloads (Python). | [Guía Action](Guia-DevSecOps-(GitHub-Action)) |
| **RustGuard Sandbox Bot** | Telegram | Recepción, aislamiento y análisis de archivos usando ClamAV (Node.js). | [Guía Telegram](Guia-Telegram-(Sandbox-Bot)) |
| **RustGuard Local Scanner**| VS Code | Escáner autónomo offline por hashes y cabeceras PE (TypeScript). | [Guía VS Code](Guia-VSCode-(Local-Scanner)) |

---

## 🎯 Inicio Rápido para Desarrolladores

Si deseas contribuir al proyecto o entender sus entrañas técnicas, te recomendamos leer primero nuestras guías de arquitectura:

1. 🏛️ **[Arquitectura del Sistema](Arquitectura-del-Sistema)**: Entiende cómo los 3 sistemas se desacoplan pero comparten la misma lógica algorítmica.
2. 📏 **[Estándares de Desarrollo](Estandares-de-Desarrollo)**: Si vas a programar un Pull Request, asegúrate de cumplir nuestras convenciones de código multi-lenguaje.

---
*Desarrollado para la Universidad Privada de Tacna - Facultad de Ingeniería (2026).*

