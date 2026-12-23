# Pruebas y criterios de aceptación

## Antes de integrar una tarea
- [ ] Ren'Py Check Script (Lint) sin errores nuevos.
- [ ] Lanzamiento del juego y acceso al menú desde una ejecución normal.
- [ ] Flujo modificado funciona sin consola ni accesos de desarrollo.
- [ ] Se comprueban los cambios con español y, si procede, inglés.
- [ ] Se verifica la legibilidad a distintas resoluciones de PC.
- [ ] Los assets están autorizados y registrados.
- [ ] No se incluyen datos locales o materiales privados.

## Cuando exista un prototipo H+
- Una selección explícita registra exactamente una decisión.
- Cada uno de los tres modos entrega el contenido previsto.
- Guardar y cargar tras cada tipo de acción preserva el estado y no duplica el registro.
- Navegar atrás, repetir una pantalla o abrir/cerrar el menú no altera métricas por sí solo.
- Los cambios de acto y recorrido se prueban en cada límite correspondiente.
- Reiniciar una partida no borra preferencias reales o datos persistentes no relacionados.
- Las opciones de intensidad y accesibilidad no cambian el resultado narrativo por sí solas.
- El evaluador de finales cubre porcentajes exactos, casos sin elecciones, rutas mixtas y combinaciones sin umbral explícito.

## QA narrativo
Después de acordar las salvaguardas: comprobar que el juego critica los incentivos institucionales, no las personas vulnerables; que los textos no asignan culpa absoluta al jugador; y que los controles de accesibilidad y advertencias son confiables. Las respuestas de testers son voluntarias y se mantienen privadas cuando contienen información sensible.

## Informar resultados
Incluye versión del motor, rama o commit, pasos, resultado esperado y observado. No marques una prueba como superada si no se ejecutó.
