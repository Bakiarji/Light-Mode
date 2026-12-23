# Colaboración

## Antes de comenzar

- Solicita acceso de colaborador al responsable si necesitas escribir en el repositorio. No compartas cuentas o tokens.
- Elige una tarea concreta y comprueba que nadie esté trabajando en ella.
- Si requiere información narrativa restringida, pide el GDD o extracto por un canal autorizado.

## Git (flujo propuesto)
- `main`: versiones estables revisadas.
- `dev`: integración del desarrollo.
- Ramas por tarea: `feature/hplus-case-screen`, `fix/save-state`, `docs/gameplay-spec`, `art/placeholder-assets`.
- Cuando exista `dev`, parte de ella:

```sh
git switch dev
git pull --ff-only
git switch -c feature/nombre-de-tarea
# editar y probar
git status
git diff
git add <archivos>
git commit -m "feat: implement case decision screen"
git push -u origin feature/nombre-de-tarea
```

Abre un pull request hacia `dev`; el responsable revisará y decidirá cuándo integrar a `main`. Mientras el repositorio esté vacío, primero debe añadirse el proyecto inicial y crear las ramas. Evita force-push y commits de archivos ajenos.

Prefijos útiles: `feat:`, `fix:`, `docs:`, `art:`, `audio:`, `test:`, `chore:`.

## Código
- Nombres descriptivos en inglés, snake_case en variables y funciones, identificadores estables para escenas, expedientes y assets.
- Una responsabilidad por archivo o módulo. No hagas refactorizaciones masivas junto con cambios de contenido.
- Cambios en variables persistentes: documenta compatibilidad y migración de guardados.
- Haz lint desde Ren'Py y prueba manualmente lo relevante (ver docs/TESTING.md).

## Assets
- No incluyas imágenes, audio, fuentes o materiales ajenos sin permiso documentado.
- Registra la procedencia, licencia, estado y autorización de cada asset en docs/ASSETS.csv.
- Los placeholders deben estar claramente identificados y reemplazarse antes de publicar.
- Acuerda Git LFS o almacenamiento privado para archivos binarios grandes antes de subirlos.
- El equipo debe acordar los derechos de cualquier aportación antes de su distribución comercial.

## Narrativa y privacidad
No publiques contenido con spoilers, materiales sensibles de desarrollo, información personal de artistas o testers, ni secretos. Mantén las especificaciones internas en un canal privado aprobado. Usa asuntos de issues que no revelen la trama.

Los desacuerdos se discuten sobre el trabajo, con respeto. No se toleran discriminación, hostigamiento ni exposición de información privada. El responsable gestiona las incidencias y puede retirar acceso.
