# Tramoya

**Español** · [English](README.en.md)

Tramoya es una interfaz web local para trabajar con varias sesiones de Claude Code a la vez: pestañas y paneles,
varias cuentas, worktrees, revisión de cambios y registro de eventos. Funciona en tu ordenador en Windows, macOS y Linux (macOS se comprueba en la CI, todavía no en un Mac real). Por defecto solo escucha en `127.0.0.1`; el
acceso desde otros dispositivos es opcional, con accesos que puedes revocar.

Tus cuentas, separadas: personal, trabajo, cliente. Cada sesión usa la que elijas; Tramoya no cambia de cuenta sin que tú lo decidas.

![Cuatro sesiones de Claude Code en una cuadrícula de Tramoya](img/tramoya.png)

Documentación, novedades y vídeos de cómo se usa: **[tramoya.dev](https://tramoya.dev)**.

Proyecto independiente, sin afiliación con Anthropic. Claude y Claude Code son marcas de Anthropic.

Las únicas fuentes oficiales de Tramoya son tramoya.dev y los repositorios de GitHub tramoya-dev/releases,
tramoya-dev/scoop-bucket y tramoya-dev/homebrew-tap. Tramoya no tiene otras webs.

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

## Contacto

Para lo que no deba ser público, escribe a [hola@tramoya.dev](mailto:hola@tramoya.dev). Los fallos de seguridad
tienen su propia vía en [SECURITY.md](SECURITY.md).

## Cómo funciona

Cada mensaje deja un checkpoint antes del turno, ves el diff antes de aceptar y puedes volver atrás cuando quieras:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/ciclo-sesion-oscuro.svg">
  <img src="img/diagramas/ciclo-sesion-claro.svg" alt="El ciclo de una sesión: mensaje, checkpoint antes del turno, permiso con el diff, revisión con comentarios por línea, y commit o pull request. Siempre se pueden devolver los archivos a antes de cualquier mensaje.">
</picture>

Las sesiones de un equipo se proponen trabajo con relevos, pero nada se envía sin que lo decidas tú:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/relevos-oscuro.svg">
  <img src="img/diagramas/relevos-claro.svg" alt="Un relevo entre sesiones: una sesión propone un mensaje para otra, queda como borrador y tú decides si se envía, se edita o se descarta; la respuesta vuelve a pasar por ti.">
</picture>

Todo corre en tu ordenador, en un solo proceso:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/arquitectura-oscuro.svg">
  <img src="img/diagramas/arquitectura-claro.svg" alt="Arquitectura de Tramoya: en tu ordenador, el navegador abre Tramoya en 127.0.0.1; Tramoya, un solo proceso con llave local, lanza Claude Code, git, gh y los terminales, y guarda sus datos en tu carpeta. Otro dispositivo, solo si lo activas, con un token revocable.">
</picture>

Y esto es todo lo que sale de él:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/que-sale-oscuro.svg">
  <img src="img/diagramas/que-sale-claro.svg" alt="Qué sale de tu ordenador: automático, la consulta diaria de versión a GitHub (desactivable) y el estado del pull request con gh; solo si lo pides, clonar, subir una rama, crear o fusionar un PR, enviar un comentario y actualizar; lo de Claude Code va directo a Anthropic. Sin telemetría.">
</picture>

## Cómo está hecho

Un único proceso nativo (.NET con Native AOT) que sirve la interfaz, hecha con React, a tu navegador; los datos, en
una SQLite de tu carpeta de usuario. Sin Electron y sin runtime que instalar. Cómo habla con Claude Code, la
seguridad y lo que necesita saber tu departamento de TI están en [Cómo está hecho](https://tramoya.dev/como-esta-hecho/),
y el detalle, en la [arquitectura](ARQUITECTURA.md).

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

© 2026 Hugo Carlos Valer Rojas · [Normas de convivencia](CODE_OF_CONDUCT.md)

Hecho por [Hugo Valer](https://github.com/hvaler), El Gato Original. Desde la v0.2.0, Tramoya se desarrolla con Tramoya.
