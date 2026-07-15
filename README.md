# Systemic

Skill de Claude Code para analizar problemas y sistemas complejos con el framework de **"mundos"** de Rival Strategy ([Health Worlds](https://rivalstrategy.substack.com/p/health-worlds)).

En vez de mirar el sistema por organigramas, roles o journeys de usuario, el skill lo entiende como un conjunto de **mundos**: entornos sociales con lógica, incentivos, reglas explícitas y normas no escritas propias. Los problemas más difíciles y recurrentes no viven dentro de los mundos — viven en sus **intersecciones**, donde lógicas distintas chocan.

## ¿Para qué sirve?

Úsalo cuando quieras:

- **Diagnosticar un problema recurrente** — uno que reaparece cada vez que se "resuelve" (señal casi segura de que vive en una intersección entre mundos).
- **Evaluar el despliegue de una tecnología o iniciativa** — una IA, un nuevo servicio, una política — antes de que falle por efectos de segundo orden en mundos que nadie consideró.
- **Entender por qué una solución no "pega"** o genera resistencia, aunque técnicamente funcione.
- **Traducir conflictos entre áreas** (clínica vs. operaciones, negocio vs. usuario) de queja personal a choque de lógicas accionable.
- **Diseñar intervenciones** en sistemas de salud, seguros u otros sistemas complejos, buscando optimización global en vez de excelencia local.

## La idea central

1. **Cada mundo tiene su propia lógica** — un acuerdo tácito sobre qué es "hacer bien las cosas", compartido por quienes lo habitan.
2. **La lógica es en parte explícita y en parte implícita** — reglas formales (regulación, contratos, métricas) + normas no escritas, el *vibe* del mundo. Ambas capas importan.
3. **Los mundos son interdependientes** — hasta el servicio más simple requiere que todos estén alineados.
4. **La fricción ocurre en las intersecciones** — ahí vive el diagnóstico, no dentro de los mundos.
5. **Se necesita optimización global** — optimizar un mundo a costa de otros es el error más común.

### Los cinco mundos de salud (hipótesis de partida, no plantilla)

Si el sistema es de salud, el skill parte de cinco mundos y los valida contra el sistema concreto — puede fusionarlos, dividirlos o agregar otros:

| Mundo | Qué es |
|---|---|
| **Paciente** | La salud como experiencia vivida: síntomas, decisiones, identidad, vida cotidiana |
| **Orientación** | Los sistemas que se navegan para acceder al cuidado: citas, referencias, autorizaciones, trámites |
| **Cuidado** | El corazón: diagnóstico, tratamiento, la interacción directa paciente–profesional |
| **Operacional** | Los motores tras bambalinas: staffing, presupuestos, logística, cumplimiento, aseguramiento |
| **Investigación** | Producción de conocimiento: ciencia básica, ensayos clínicos, innovación traslacional |

Si el sistema **no** es de salud (banca, educación, logística, gobierno), el skill deriva los mundos propios del dominio con los mismos criterios y tests.

## Cómo trabaja

El análisis se **co-crea en rondas** con el usuario — no es un reporte one-shot:

1. **Ronda 0 — Contexto.** El skill pregunta lo que el pedido no trae (máx. 3-4 preguntas): qué sistema, qué se evalúa, desde qué mundo hablas, qué se intentó antes.
2. **Ronda 1 — Primer borrador.** Entrega un documento `.md` con el mapa de mundos y las fricciones centrales hipotetizadas. Toda conjetura va marcada con `[Hipótesis — validar]`.
3. **Rondas siguientes — Refinamiento.** Tu conocimiento del sistema (especialmente las normas no escritas, que solo tú puedes ver desde adentro) confirma o corrige las hipótesis. El documento está terminado cuando todas las etiquetas fueron resueltas.

¿Por qué en rondas? Porque la capa implícita — normas no escritas, vibes, expectativas — es la mitad del análisis, y la única fuente real es quien habita el sistema. Si pides el documento completo de una vez, el skill lo hace, pero conserva las etiquetas para que sepas exactamente qué revisar.

## Instalación

Clona el repo en tu carpeta de skills:

```bash
# Skill personal (disponible en todos tus proyectos)
git clone https://github.com/jlatorree/systemic.git ~/.claude/skills/systemic

# O como skill de proyecto (compartido con tu equipo vía el repo del proyecto)
git clone https://github.com/jlatorree/systemic.git .claude/skills/systemic
```

Claude Code lo detecta automáticamente. También puedes invocarlo directo con `/systemic`.

## Uso

No necesitas mencionar "mundos" ni "análisis sistémico" — el skill se activa solo cuando el pedido encaja. Ejemplos:

> "Queremos desplegar un chatbot de triaje con IA para nuestros asegurados. ¿Dónde puede fallar?"

> "Las autorizaciones de tratamientos recurrentes son un dolor constante: cada vez que arreglamos el proceso, el problema vuelve. Ayúdame a entender por qué."

> "La deserción en primer año de la universidad no baja aunque hemos probado tutorías, becas y alertas tempranas."

## Estructura del repo

```
systemic/
├── SKILL.md                    # El skill: framework, proceso, formato de salida, errores a evitar
└── references/
    └── mundos-salud.md         # Perfiles completos de los cinco mundos de salud
                                # (lógica, motivaciones, rol de la IA, fricciones típicas)
```

## Crédito

El framework de mundos es de **Rival Strategy** — [Health Worlds](https://rivalstrategy.substack.com/p/health-worlds) (2025). Este skill lo operacionaliza para trabajar con Claude Code / Cowork.
