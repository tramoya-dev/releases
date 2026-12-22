# Tramoya

**Español** · [English](README.en.md)

Tramoya es una interfaz web local para trabajar con varias sesiones de Claude Code a la vez: pestañas y paneles,
varias cuentas, worktrees, revisión de cambios y registro de eventos. Funciona en tu ordenador (solo escucha en
`127.0.0.1`) en Windows, macOS y Linux.

![Cuatro sesiones de Claude Code en una cuadrícula de Tramoya](img/tramoya.png)

Documentación, novedades y vídeos de cómo se usa: **[tramoya.dev](https://tramoya.dev)**.

Proyecto independiente, sin afiliación con Anthropic. Claude y Claude Code son marcas de Anthropic.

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

**Scoop** (Windows):

```powershell
scoop bucket add tramoya https://github.com/tramoya-dev/scoop-bucket
scoop install tramoya
```

**Homebrew** (macOS y Linux):

```bash
brew install tramoya-dev/tap/tramoya
```

**A mano**: descarga el paquete de tu sistema desde [Versiones](https://github.com/tramoya-dev/releases/releases),
compruébalo con `SHA256SUMS.txt` y sigue la [guía de instalación](https://tramoya.dev/instalacion/).

## Informar de un fallo o proponer una idea

Lo más fácil es **Enviar comentarios** en Tramoya (el bocadillo de la barra de estado, `Ctrl+K` o *Acerca de*): añade
la versión y el sistema, puede adjuntar las últimas líneas del registro y te enseña **exactamente** lo que se enviará,
con tu carpeta de usuario cambiada y sin tokens. También puedes
[abrir una incidencia](https://github.com/tramoya-dev/releases/issues/new/choose) aquí.

**No pegues tokens, `.credentials.json` ni rutas o datos privados.** Un fallo de seguridad no va en una incidencia: lee
[SECURITY.md](SECURITY.md).

## El código

Este repositorio contiene las **descargas** y recibe los **comentarios**. El código fuente de Tramoya es privado, por
ahora.

## ¿Te sirve Tramoya?

Dale una [estrella](https://github.com/tramoya-dev/releases) en GitHub o
[cuéntame qué tal](https://github.com/tramoya-dev/releases/issues/new?template=comentarios.yml) (o con **Contar qué
tal** en *Acerca de*). La cerveza me la pago yo 🍺

## Licencia

Software propietario de uso gratuito: puedes usarlo libremente, pero no redistribuirlo modificado ni descompilarlo.
El texto completo está en la [licencia](https://tramoya.dev/licencia/) y en `LICENSE.txt` dentro de cada paquete; los
componentes de código abierto que incluye y sus licencias, en `THIRD-PARTY-NOTICES.txt`, junto a él.

© 2026 Ing. Hugo Valer Rojas · [Normas de convivencia](CODE_OF_CONDUCT.md)

Hecho por El Gato Original. Desde la v0.2.0, Tramoya se desarrolla con Tramoya.
