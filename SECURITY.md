# Seguridad · Security

**Español** · [English](#english)

Tramoya es un proyecto independiente, sin afiliación con Anthropic.

## Cómo avisar

Si encuentras un fallo de seguridad en Tramoya, **no abras una incidencia pública**. Avisa en privado con
[*Report a vulnerability*](https://github.com/tramoya-dev/releases/security/advisories/new) (pestaña *Security* de
este repositorio). Cuenta qué versión usas, en qué sistema y cómo reproducirlo. No incluyas tokens, `.credentials.json`
ni datos privados: basta con los pasos.

Recibirás respuesta en cuanto se haya revisado. Si se confirma, el arreglo sale en una versión nueva y se cita en las
novedades, contigo si quieres.

## Versiones con arreglos

Solo la **última versión publicada**. Para actualizar, vuelve a lanzar el instalador o `scoop update` / `brew upgrade`.

## Qué no es un fallo de Tramoya

- La seguridad de **Claude Code**, de tu cuenta de Anthropic o de lo que Claude hace con los permisos que tú le das:
  se avisa a Anthropic.
- Lo que puede hacer alguien que ya controla tu usuario del sistema: Tramoya solo escucha en `127.0.0.1` y da acceso
  a tus sesiones y archivos a quien use tu ordenador con tu usuario.
- Fallos de `git`, `gh` o del sistema operativo.

---

## English

Tramoya is an independent project, not affiliated with Anthropic.

## How to report

If you find a security issue in Tramoya, **do not open a public issue**. Report it privately with
[*Report a vulnerability*](https://github.com/tramoya-dev/releases/security/advisories/new) (the *Security* tab of
this repository). Say which version you use, on which system and how to reproduce it. Do not include tokens,
`.credentials.json` or private data: the steps are enough.

You will get an answer once it has been reviewed. If it is confirmed, the fix ships in a new version and is credited
in the release notes, with your name if you want.

## Versions that get fixes

Only the **latest published version**. To update, run the installer again, or `scoop update` / `brew upgrade`.

## What is not a Tramoya issue

- The security of **Claude Code**, of your Anthropic account, or of what Claude does with the permissions you give
  it: report it to Anthropic.
- What someone who already controls your system user can do: Tramoya only listens on `127.0.0.1` and gives access to
  your sessions and files to whoever uses your computer as you.
- Issues in `git`, `gh` or the operating system.
