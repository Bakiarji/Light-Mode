# Arquitectura técnica (propuesta inicial)

No es una especificación cerrada ni una implementación. El GDD aprobado prevalece sobre este documento.

```text
game/
  script.rpy            # entrada y arranque
  characters.rpy        # definiciones de personajes, cuando se cree
  gui.rpy               # configuración visual generada por Ren'Py
  screens.rpy           # pantallas base de Ren'Py
  options.rpy           # opciones generales y build
  systems/              # estado, decisiones, métricas, progresión, finales
  ui/                   # pantallas diegéticas de H+
  story/
    ng/                 # primera partida
    ng_plus/            # segunda perspectiva
    ng_plus_plus/       # tercera perspectiva
  images/
    backgrounds/
    characters/
    overlays/
  audio/
    music/
    ambience/
    sfx/
  tl/                   # traducciones Ren'Py
```

## Contrato inicial de los sistemas
- **Estado de partida:** variables inicializadas por partida y guardadas con ella; decisiones tomadas, etapa interna, métricas y seguimiento de casos.
- **Persistencia:** estado estrictamente necesario entre recorridos, historial de recorridos completados, desbloqueos y preferencias. Separar conocimiento del sistema de conocimiento narrativo de la protagonista.
- **Decisiones:** una función o flujo central contabiliza una acción confirmada por ID estable. Evitar registros duplicados y efectos secundarios al dibujar pantallas o volver de una carga.
- **H+:** muestra datos ficticios derivados de un estado de juego. Su aspecto no debe afectar directamente a la lógica de finales.
- **Escenas:** reciben los datos necesarios y llaman a sistemas comunes. Las rupturas narrativas y los cambios de entorno no deben depender de que se haya abierto una pantalla.
- **Finales:** evaluador central de requisitos, sin porcentajes hardcodeados en diálogos. Definir casos límite y criterios de respaldo con el responsable.
- **Localización:** texto visible traducible y separado de IDs; validar español e inglés, ajustes de tamaño y caracteres.
- **Accesibilidad:** separar preferencias reales del jugador de las decisiones diegéticas. Prever alternativa a destellos/efectos y escenas de alta intensidad cuando se diseñen.

Antes de codificar persistencia, acordar reglas de rollback, guardado/carga, reinicio voluntario y migración. No desactivar globalmente funciones estándar como solución improvisada.
