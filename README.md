# automatizar.ai — Canal Oficial de Descargas

[![Última versión](https://img.shields.io/github/v/release/gperal-dev/automatizar-ai-releases?style=flat-square&label=Versi%C3%B3n&color=0284c7)](https://github.com/gperal-dev/automatizar-ai-releases/releases/latest)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%20%2F%2011%20(64--bit)-1e293b?style=flat-square)
[![Web oficial](https://img.shields.io/badge/Web-automatizar.ai-0f172a?style=flat-square)](https://automatizar.ai)

Repositorio oficial de distribución de instaladores binarios para **automatizar.ai**.

Este repositorio se utiliza exclusivamente para alojar las versiones públicas compiladas de la aplicación de escritorio y dar soporte a su sistema de actualizaciones automáticas. No contiene código fuente.

---

## Descarga

| Recurso | Enlace |
| :--- | :--- |
| **Última versión estable** | [Descargar desde GitHub Releases](https://github.com/gperal-dev/automatizar-ai-releases/releases/latest) |
| **Sitio web oficial** | [automatizar.ai](https://automatizar.ai) |
| **Manifiesto de actualización** | [dl.automatizar.ai/latest.json](https://dl.automatizar.ai/latest.json) |

### Requisitos del sistema
* **Sistema operativo:** Windows 10 o Windows 11 (arquitectura de 64 bits).
* **Licencia:** Requiere una licencia activa de automatizar.ai para su uso completo.

---

## Actualizaciones y verificación de integridad

La aplicación comprueba automáticamente la disponibilidad de nuevas versiones mediante el manifiesto firmado en `dl.automatizar.ai/latest.json`. Antes de ejecutar cualquier actualización, el cliente valida de forma automática:

1. **Autenticidad criptográfica (Ed25519):** verifica la firma digital del manifiesto de lanzamiento.
2. **Integridad del binario (SHA-256):** comprueba que el instalador descargado coincide exactamente con el hash publicado.

### Verificación manual en Windows
Si prefieres comprobar el instalador manualmente tras descargarlo, ejecuta en PowerShell:

```powershell
Get-FileHash .\automatizar.ai-Setup-x.y.z.exe -Algorithm SHA256
```

Compara el valor resultante con el campo `sha256` indicado en el manifiesto oficial de la versión correspondiente.

---

## Soporte y reporte de incidencias

Para consultas técnicas, problemas con tu licencia o reporte de errores, utiliza el canal oficial:

* **Centro de reporte de errores:** [automatizar.ai/errores.html](https://automatizar.ai/errores.html)
* **Desde la aplicación:** utiliza el apartado integrado de diagnóstico y reporte para adjuntar información técnica de forma segura.

---

## Aviso legal

**automatizar.ai** es software propietario. Todos los binarios distribuidos en este repositorio están sujetos a los términos de licencia vigentes en [automatizar.ai](https://automatizar.ai). Queda prohibida su redistribución no autorizada o modificación.

© 2026 automatizar.ai. Todos los derechos reservados.
