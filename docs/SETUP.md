# Incorporar el proyecto Ren'Py local

El repositorio contiene la infraestructura de colaboración. Todavía no contiene los archivos base `game/*.rpy` generados por tu launcher ni assets del juego.

## Opción recomendada (si ya tienes una carpeta local de Ren'Py)

1. Conserva intacta tu carpeta local original como respaldo. En una ubicación diferente, abre una terminal y clona el repositorio:

```sh
git clone https://github.com/Bakiarji/Light-Mode.git Light-Mode-dev
cd Light-Mode-dev
git switch dev
git switch -c feature/renpy-project-base
```

2. Copia manualmente los archivos de tu carpeta local `game/` a la carpeta `game/` clonada. Combina carpetas sin borrar los archivos existentes. Incluye los archivos `script.rpy`, `options.rpy`, `gui.rpy`, `screens.rpy` y los recursos base autorizados del launcher. No copies `game/saves/`, `game/cache/`, los archivos compilados, `.git/`, `.vscode/`, `.mcp.json`, logs ni los GDD privados. Revisa `libs/` antes de incorporar dependencias.
3. Selecciona la carpeta padre del clon en las preferencias de Ren'Py 8.5.2, abre el proyecto, realiza **Check Script (Lint)** y ejecútalo.
4. Revisa qué se incorporará antes de publicar:

```sh
git status --short --untracked-files=all
git add game/
git diff --cached --name-only
git diff --cached --stat
```

Retira del índice cualquier archivo no autorizado o privado antes de continuar.

```sh
git commit -m "chore: add Ren'Py 8.5.2 project base"
git push -u origin feature/renpy-project-base
```

5. Abre un pull request hacia `dev` desde GitHub. No utilices force-push sobre main ni dev.

## Si ya tienes Git configurado en la carpeta original

Comprueba `git status`, `git remote -v` y el historial de ambas ramas antes de integrar; no reemplaces el remoto ni combines historiales a ciegas. La opción con un clon separado evita alterar el proyecto local existente.

## Administración del repositorio

Invita a colaboradores por sus propias cuentas y concede solo los permisos necesarios. Si la configuración y plan del repositorio lo permiten, protege las ramas principales y exige revisión de pull requests. No compartas tokens. El repositorio es público; decide por separado dónde mantener los GDD y materiales internos para evitar spoilers.
