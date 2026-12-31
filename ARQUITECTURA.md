# Arquitectura de Tramoya

**Español** · [English](ARCHITECTURE.md)

Cómo está hecha Tramoya por dentro, para quien no ve el código: el qué y el porqué, sin nombres de clases ni rutas
del código, que cambian con cada versión. La versión corta, con lo que necesita saber tu departamento de TI, está en
la web: [Cómo está hecho](https://tramoya.dev/como-esta-hecho/).

## 1. Visión general

Tramoya es una aplicación **local y de una sola persona**: un servidor que corre en el mismo ordenador que tus
proyectos y sirve la interfaz a tu navegador. No implementa ningún modelo de IA: **lanza Claude Code** (`claude`), uno
por sesión, y añade encima pestañas, paneles, terminales, git, worktrees y un explorador de archivos.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/arquitectura-oscuro.svg">
  <img src="img/diagramas/arquitectura-claro.svg" alt="Arquitectura de Tramoya: en tu ordenador, el navegador abre Tramoya en 127.0.0.1; Tramoya, un solo proceso con llave local, lanza Claude Code, git, gh y los terminales, y guarda sus datos en tu carpeta. Otro dispositivo, solo si lo activas, con un token revocable.">
</picture>

| Capa | Tecnología | Por qué |
|---|---|---|
| Servidor | .NET con Native AOT, ASP.NET Core Minimal API | Un solo binario nativo, arranque rápido, sin runtime que instalar |
| Tiempo real | Un WebSocket propio | Sin dependencias; eventos numerados para reengancharse |
| Datos | SQLite | Sin servicios externos: un archivo por usuario |
| Terminal | Un pseudoterminal real (ConPTY en Windows) | nvim, colores y la interfaz de Claude Code tal cual |
| Interfaz | React, Vite, Tailwind CSS, zustand, xterm.js y Monaco | Ligera y empaquetada entera: nada se carga de una CDN |

No es Electron ni Tauri: se descartaron para tener un solo proceso pequeño y usar el navegador que ya tienes.

## 2. Sesiones de Claude Code

Cada sesión es un proceso de Claude Code ligado a una carpeta. Se ve como **chat**, como **vista Claude Code** o las
dos cosas, y sigue viva aunque cierres su panel.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/claude-code-oscuro.svg">
  <img src="img/diagramas/claude-code-claro.svg" alt="Cómo habla Tramoya con Claude Code: el chat va por stream-json con un proceso claude -p por sesión; la vista Claude Code, por un terminal real y sus hooks; los relevos, por el MCP tramoya, con dos herramientas que solo proponen; al enviarlo, el relevo llega a la sesión de destino como un mensaje más.">
</picture>

- **El chat** habla con `claude -p` por el protocolo JSON de Claude Code (`stream-json`), línea a línea, nunca
  leyendo texto con expresiones regulares. Los permisos llegan como mensajes del protocolo y se contestan desde la
  interfaz. Si el proceso se cae, se retoma con `--resume`.
- **La vista Claude Code** es el programa interactivo en un pseudoterminal. Su estado (pensando, esperando permiso,
  terminado) llega por los **hooks** HTTP de Claude Code, solo en el propio ordenador y sin decidir nada por ti.
- **Tus extensiones** (hooks, skills, plugins y servidores MCP) funcionan igual que fuera de Tramoya: se suman a las
  de Tramoya, no se sustituyen.
- **La versión de Claude Code.** Cada versión de Tramoya declara una mínima y otra probada. Nunca bloquea: con una más
  nueva funciona y el panel *Salud* lo dice. Cada semana, la CI comprueba que la última Claude Code acepta todas las
  opciones que usa Tramoya.
- **Al reiniciar Tramoya**, las pestañas vuelven, y las que estaban a medias se marcan como interrumpidas para que
  decidas si reanudarlas.

## 3. Cuentas e historial compartido

Una cuenta es una carpeta de configuración de Claude Code con su propio inicio de sesión. Cada sesión arranca Claude
Code con la carpeta de su cuenta, y tú la cambias cuando quieres; **Tramoya nunca cambia de cuenta sola** ni lee los
tokens o credenciales. Las conversaciones se comparten entre cuentas con enlaces de carpetas, así que una sesión
puede seguir en otra cuenta sin perder el historial. Los avisos de uso son por cuenta.

## 4. Equipos y relevos entre sesiones

Varias sesiones pueden formar un **equipo** con papeles (por ejemplo, una analiza y otra construye). Una sesión
propone un mensaje para otra con un servidor MCP propio y mínimo: solo escucha en el propio ordenador, pide una llave
distinta para cada sesión y tiene dos herramientas, `equipo` y `proponer_relevo`. Una propuesta es solo un borrador:
**nada se envía sin tu clic**. Al enviarlo, el relevo llega a la sesión de destino como un mensaje más, por el chat
o pegado en la vista Claude Code: el MCP solo lleva la propuesta.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/relevos-oscuro.svg">
  <img src="img/diagramas/relevos-claro.svg" alt="Un relevo entre sesiones: una sesión propone un mensaje para otra, queda como borrador y tú decides si se envía, se edita o se descarta; la respuesta vuelve a pasar por ti.">
</picture>

## 5. Tiempo real

La interfaz recibe los eventos de las sesiones, git y los terminales por un WebSocket propio. Cada evento lleva un
número de secuencia: si se corta la conexión, la interfaz se reengancha y pide lo que se perdió, sin recargar.

## 6. Git, worktrees y checkpoints

- **Checkpoints.** Antes de cada turno del chat, Tramoya guarda una instantánea de tus archivos con git, en refs
  propias que no tocan tus ramas ni tu historial. Puedes devolver los archivos a antes de cualquier mensaje.
- **Worktrees.** Una sesión puede trabajar en un worktree de git, una copia del repositorio con su propia rama, junto
  al tuyo. Tu copia no se toca, y la pull request sale desde Tramoya con `gh`.
- **Diffs y revisión.** Los cambios se ven por archivo y por turno, con comentarios por línea.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/diagramas/ciclo-sesion-oscuro.svg">
  <img src="img/diagramas/ciclo-sesion-claro.svg" alt="El ciclo de una sesión: mensaje, checkpoint antes del turno, permiso con el diff, revisión con comentarios por línea, y commit o pull request. Siempre se pueden devolver los archivos a antes de cualquier mensaje.">
</picture>

## 7. Seguridad

- **Dónde escucha.** Por defecto, solo en `127.0.0.1`.
- **Cuatro barreras** en cada petición: la conexión y el nombre de host tienen que ser locales (contra el *DNS
  rebinding*), se comprueba el origen (contra el CSRF y el secuestro del WebSocket), hace falta la **llave local**
  (una cookie que solo da un enlace de un solo uso del acceso directo o la bandeja) y, sin ella, la petición se
  rechaza.
- **Acceso desde otro dispositivo**, opcional: un acceso por dispositivo, con nombre, caducidad y revocación, que
  solo se crea desde el propio ordenador, y HTTPS opcional (certificado propio, de Tailscale o autofirmado).
- **Sin telemetría.** Lo único que Tramoya envía por su cuenta es la consulta diaria de versiones a GitHub, que se
  puede apagar. La lista completa está en la [privacidad](https://tramoya.dev/privacidad/), y cómo avisar de un fallo,
  en [SECURITY.md](SECURITY.md).

## 8. Procesos y plataformas

- **Procesos hijos.** Claude Code, git y los terminales son procesos hijos de Tramoya. En Windows van en un grupo que
  se cierra con Tramoya; en macOS y Linux, Tramoya lleva la cuenta de sus hijos y, tras un cierre brusco, el siguiente
  arranque cierra los que queden.
- **Windows, macOS y Linux**, en x64 y ARM64, con el mismo binario nativo para cada uno. Una capa de plataforma
  resuelve lo que cambia entre sistemas: rutas, shells, papelera, selector de carpetas y abrir en el explorador.
- **El icono en la bandeja** es solo de Windows. En los tres sistemas, Tramoya puede arrancar al iniciar sesión, sin
  ser un servicio del sistema.

## 9. Datos

- Todo el estado está en una base **SQLite** en tu carpeta de datos: pestañas, workspaces, ajustes, cuentas, uso y el
  registro de eventos.
- **Migraciones al arrancar**, que solo añaden: una versión nueva nunca borra nada.
- **Copias:** una diaria, otra antes de cada actualización y las que hagas a mano; se comprueban al hacerlas y se
  restauran desde la interfaz.
- **El registro** apunta qué pasó (sesiones, permisos, cuentas, accesos), nunca el contenido de los mensajes, y se
  purga a los 90 días.

## 10. Despliegue

Cada versión se publica en este repositorio con paquetes para cada sistema y arquitectura, compilados con Native AOT
y probados en la CI, más `SHA256SUMS.txt`. Se instala con un comando, con Scoop o Homebrew, o descomprimiendo el
paquete, sin permisos de administrador. Los paquetes **aún no están firmados** (hace falta un certificado de pago):
comprueba la suma SHA-256.

## 11. Calidad

- Pruebas del servidor, de la interfaz y de punta a punta en un navegador real, en Windows, Ubuntu y macOS.
- Contraste AA en los temas, y la interfaz y la documentación en español y en inglés.
- Tramoya se hace con Tramoya: cada versión nueva se escribe desde Tramoya, con varias sesiones que se pasan el
  trabajo por relevos.

Las decisiones de arquitectura, una por línea, y lo que Tramoya todavía no hace están en
[Cómo está hecho](https://tramoya.dev/como-esta-hecho/#7-las-decisiones).
