# Instrucciones compartidas para colaboradores y asistentes

## Fuente de verdad
- El GDD aprobado por el responsable es la fuente de verdad narrativa y mecánica. Usa la última versión autorizada y consulta la sección correspondiente antes de alterar una decisión cerrada.
- `docs/DECISIONS.md` distingue decisiones aprobadas de propuestas; `docs/STATUS.md` recoge el estado verificable del desarrollo.
- Si falta el GDD interno o hay una contradicción, no inventes una resolución definitiva: registra la pregunta y consulta al responsable.
- No reveles giros, finales, datos de personajes reservados ni el GDD completo en espacios públicos sin aprobación expresa.

## División de trabajo
- Responsable humano: dirección creativa, decisiones definitivas, integración y publicación.
- DeepSeek: GDD, redacción, documentación narrativa y propuesta de diálogos.
- ChatGPT: implementación de Ren'Py, interfaz, sistemas, integración de assets, debugging y apoyo a las pruebas.
- Colaboradores: tareas acotadas acordadas con el responsable (arte, audio, escritura, código, QA u otras).
- Estas funciones describen el flujo previsto; no conceden acceso al repositorio.

## Ren'Py
- Motor objetivo 8.5.2; PC. Mantén compatibilidad con ese motor.
- Identificadores de código en inglés; texto de juego localizable, con español como idioma de desarrollo propuesto.
- Separa diálogos, definición de personajes, pantallas y sistemas. No dupliques reglas de decisiones en escenas.
- Usa estados de partida y datos persistentes con responsabilidades diferentes; documenta cuándo se reinicia cada uno.
- Los identificadores de casos y decisiones deben ser estables y no depender de la traducción.
- No uses archivos del sistema, datos personales, notificaciones reales ni cambios fuera del juego para crear efectos meta. Simula dentro del cliente.
- No copies assets, guiones ni interfaz de títulos existentes. Verifica permisos de terceros.

## Diseño y contenido
- Las acciones de H+ son Rellenar, Fichar e Indagar. Sus condiciones concretas deben corresponder al GDD aprobado.
- El antagonismo es institucional, no las personas que viven con problemas de salud mental.
- Distingue un abandono narrativo de opciones de accesibilidad, pausas, lectura rápida y otras preferencias: no penalices estas últimas sin aprobación.
- No uses detalles instructivos de autolesiones, suicidio o trastornos alimentarios; prioriza alternativas no gráficas y revisa la sección de salvaguardas.
- Las opciones de accesibilidad y advertencias deben ser reales y fiables, no formar parte de las trampas de H+.

## Forma de entregar cambios
1. Lee los archivos afectados y el estado del proyecto.
2. Trabaja en una rama propia; no fuerces cambios sobre main/dev.
3. Realiza cambios pequeños y coherentes. No sobrescribas trabajo ajeno ni introduzcas dependencias sin justificación.
4. Prueba o registra con precisión qué no se pudo probar. Incluye escenarios de guardado/carga cuando existan cambios en estado.
5. Actualiza documentación técnica, estado y decisiones cuando correspondan. No declares terminado algo no implementado.
6. Entrega un resumen, lista de archivos, pasos de prueba, riesgos y preguntas pendientes.
7. No publiques builds, credenciales, guardados, registros locales ni documentos privados.
