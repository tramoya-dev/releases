# Tramoya

**Español** · [English](#english)

Tramoya es una interfaz web local para trabajar con varias sesiones de Claude Code a la vez: pestañas y paneles, varias cuentas, worktrees, revisión de cambios y registro de eventos. Funciona en tu ordenador (solo escucha en `127.0.0.1`) en Windows, macOS y Linux.

Este repositorio solo contiene las **descargas** y sirve para **enviar comentarios**. El código fuente no es público.

## Instalar

Necesitas [Claude Code](https://docs.claude.com/claude-code) instalado y con la sesión iniciada.

**Windows** (PowerShell, sin permisos de administrador):

```powershell
irm https://github.com/tramoya-dev/releases/releases/latest/download/Instalar-Tramoya.ps1 -OutFile $env:TEMP\Instalar-Tramoya.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\Instalar-Tramoya.ps1
```

**macOS y Linux**:

```bash
curl -fsSL https://github.com/tramoya-dev/releases/releases/latest/download/install.sh | bash
```

También puedes descargar el paquete de tu sistema desde [Versiones](https://github.com/tramoya-dev/releases/releases) y comprobarlo con `SHA256SUMS.txt`.

## Comentarios

¿Algo falla o tienes una idea? Usa **Enviar comentarios** en la barra de estado de Tramoya (o `Ctrl+K` → «Enviar comentarios…») o [abre una incidencia](https://github.com/tramoya-dev/releases/issues/new). No incluyas datos privados.

## Licencia

© 2026 Ing. Hugo Valer Rojas. Software propietario de uso gratuito: puedes usarlo libremente; no se permite redistribuirlo modificado ni descompilarlo.

Tramoya es un proyecto independiente y **no está afiliado a Anthropic**. Claude y Claude Code son marcas de Anthropic.

---

## English

Tramoya is a local web UI for working with several Claude Code sessions at once: tabs and panes, multiple accounts, worktrees, change review and an event journal. It runs on your computer (it only listens on `127.0.0.1`) on Windows, macOS and Linux.

This repository only holds the **downloads** and is the place to **send feedback**. The source code is not public.

### Install

You need [Claude Code](https://docs.claude.com/claude-code) installed and signed in.

**Windows** (PowerShell, no administrator rights needed):

```powershell
irm https://github.com/tramoya-dev/releases/releases/latest/download/Instalar-Tramoya.ps1 -OutFile $env:TEMP\Instalar-Tramoya.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File $env:TEMP\Instalar-Tramoya.ps1
```

**macOS and Linux**:

```bash
curl -fsSL https://github.com/tramoya-dev/releases/releases/latest/download/install.sh | bash
```

You can also download the package for your system from [Releases](https://github.com/tramoya-dev/releases/releases) and check it against `SHA256SUMS.txt`.

### Feedback

Something broken, or an idea? Use **Send feedback** in Tramoya's status bar (or `Ctrl+K` → "Send feedback…") or [open an issue](https://github.com/tramoya-dev/releases/issues/new). Don't include private data.

### License

© 2026 Ing. Hugo Valer Rojas. Proprietary software, free to use: you may use it freely; redistributing modified copies or decompiling it is not allowed.

Tramoya is an independent project and is **not affiliated with Anthropic**. Claude and Claude Code are trademarks of Anthropic.
