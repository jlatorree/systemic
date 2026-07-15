---
name: systemic
description: Analiza problemas y sistemas complejos con el framework de "mundos" (Rival Strategy, "Health Worlds"). Mapea los mundos que componen un sistema —en salud: paciente, orientación, cuidado, operacional e investigación—, la lógica e incentivos propios de cada uno, y las fricciones que emergen en sus intersecciones, donde lógicas distintas chocan. Úsalo siempre que el usuario pida analizar un problema sistémico o recurrente, evaluar el despliegue de una tecnología o iniciativa (IA, un nuevo servicio, una política), diagnosticar por qué una solución no "pega" o genera resistencia, entender conflictos entre áreas (clínica vs. operaciones, negocio vs. usuario), o diseñar intervenciones en sistemas de salud, seguros u otros sistemas complejos — incluso si no menciona "mundos", "análisis sistémico" ni este framework explícitamente. El análisis se co-crea con el usuario: el skill pide contexto, entrega un primer borrador con hipótesis marcadas y lo refina en rondas con el conocimiento que solo el usuario tiene del sistema.
---

# Systemic — Análisis de sistemas complejos por "mundos"

Este skill aplica el framework de **mundos** de Rival Strategy ([Health Worlds](https://rivalstrategy.substack.com/p/health-worlds)) para analizar problemas y sistemas complejos. Fue formulado para sistemas de salud, pero su lógica generaliza a cualquier sistema donde conviven grupos con lógicas e incentivos distintos.

## La idea central

Las formas tradicionales de mirar un sistema —organigramas, roles profesionales, journeys de usuario, fronteras institucionales— producen una visión fragmentada y no explican los problemas sistémicos recurrentes. En su lugar, entiende el sistema como un conjunto de **mundos**, con estas propiedades:

1. **Cada mundo tiene su propia lógica.** Un mundo no es un equipo ni un silo organizacional: es un entorno social con una lógica internamente consistente, compartida por quienes lo habitan. La mayoría de personas y equipos pasa casi todo su tiempo en un solo mundo.
2. **La lógica es en parte explícita y en parte implícita.** Parte está codificada en reglas formales (leyes, regulaciones, contratos, protocolos) que son vitales en un mundo e invisibles en otros. Parte son normas sociales rara vez articuladas — el *vibe* del mundo, expectativas sobre cómo "deberían" funcionar las cosas. Ambas capas importan; la implícita suele ser igual de poderosa.
3. **Los mundos son interdependientes.** Incluso el servicio más simple requiere que *todos* los mundos estén alineados. Un buen resultado depende de que ningún mundo quede en conflicto con la iniciativa.
4. **La fricción ocurre en las intersecciones.** Los problemas dentro de un mundo (p. ej. clínicos que discrepan sobre un tratamiento) suelen ser sanos y manejables. Los problemas más difíciles y recurrentes surgen donde los mundos se encuentran y sus lógicas chocan (p. ej. entrega de cuidado vs. restricciones operativas). **Los mayores desafíos no emergen dentro de los mundos, sino en sus intersecciones.**
5. **Se necesita optimización global, no excelencia local.** Optimizar un mundo a costa de otros (eficiencia operativa a costa de experiencia del paciente, por ejemplo) es el error más común. Una tecnología desplegada en un mundo puede funcionar perfecto ahí y aun así fallar por sus efectos de segundo orden en los demás.

## Qué es un mundo (y qué no)

Para mapear mundos —en salud o en cualquier dominio— necesitas poder distinguirlos. Un candidato a mundo es válido si cumple:

- Tiene una **lógica interna consistente** que sus habitantes comparten sin necesidad de explicitarla: un acuerdo tácito sobre qué es "hacer bien las cosas".
- Tiene **motivaciones e incentivos propios** que pueden chocar con los de otros mundos.
- Tiene **reglas explícitas** (regulación, contratos, protocolos, métricas) que son centrales ahí e invisibles fuera.
- La gente que lo habita pasa **la mayoría de su tiempo** dentro de él — esto solo deja de cumplirse en la cúpula de las organizaciones, y no siempre.
- Entrar en él **se siente**: un mundo captura la experiencia de entrar a un entorno social particular. Es más concreto que "la cultura" y más real que "los silos".

Qué NO es un mundo: un equipo, un área del organigrama, un grupo de stakeholders, una organización. Dos tests de corte:

- **Test de fusión:** si dos unidades organizacionales distintas comparten la misma lógica, incentivos y vibe, son *un* mundo (p. ej. tutores y bienestar estudiantil en una universidad).
- **Test de división:** si dentro de un supuesto mundo encuentras dos grupos cuyas lógicas chocan de forma estructural y recurrente, son *dos* mundos — divídelo y nómbralos.

Típicamente hay entre 4 y 6 mundos; si encuentras más de 7, probablemente estás listando equipos, no mundos.

## Los cinco mundos de salud: referencia, no plantilla

Si el sistema analizado es de salud (asegurador, prestador, farma, salud pública, salud digital), estos cinco mundos son tu **hipótesis de partida** — no una taxonomía cerrada. Valídalos contra el sistema concreto usando los criterios de arriba: según el contexto pueden aparecer mundos que la lista no contempla, o alguno de los cinco puede necesitar dividirse. Ejemplos: en un asegurador, la lógica de financiamiento/suscripción de riesgo puede constituir un mundo propio distinto del operacional; en muchos contextos, el cuidado informal (familia, farmacia de barrio, medicina tradicional) opera con lógica propia fuera del mundo del cuidado formal. Si detectas un candidato así, aplícale los tests y, si pasa, inclúyelo con nombre propio. Lee `references/mundos-salud.md` para el perfil completo de cada uno de los cinco (lógica central, motivaciones, rol de la IA, fricciones típicas).

1. **El mundo del paciente** — la salud como experiencia vivida en la vida cotidiana: síntomas, decisiones de cuidado, identidad, relaciones, circunstancias personales.
2. **El mundo de la orientación** — los sistemas que pacientes y proveedores navegan para acceder al cuidado: citas, referencias, autorizaciones, seguros, trámites, su lugar en la ruta clínica.
3. **El mundo del cuidado** — el corazón del sistema: diagnóstico, tratamiento y manejo de condiciones; la interacción directa entre pacientes y profesionales.
4. **El mundo operacional** — los motores tras bambalinas: staffing, presupuestos, infraestructura, logística, compras, cumplimiento legal, mecanismos de aseguramiento.
5. **El mundo de la investigación** — la producción de nuevo conocimiento e innovación: ciencia básica, ensayos clínicos, iniciativas traslacionales.

## Si el sistema no es de salud: deriva los mundos

El framework generaliza. Para otro dominio (banca, educación, logística, gobierno), no fuerces los cinco mundos de salud: **deriva los mundos propios del sistema** aplicando los criterios y tests de "Qué es un mundo". Como guía, en casi todo sistema complejo reaparecen análogos de: el mundo de la experiencia vivida del usuario final, el de la navegación/acceso, el de la entrega del servicio central, el operacional, y el de la innovación. Nómbralos con el lenguaje del dominio, no con etiquetas genéricas.

## Cómo trabajar: co-creación con el usuario

El análisis se construye en rondas con el usuario, no de una sola pasada. La razón es de calidad, no de cortesía: el usuario habita el sistema y es la única fuente real de la capa implícita (normas no escritas, vibes) que este framework considera la mitad del análisis. Tu primer análisis produce hipótesis; su conocimiento las confirma o corrige.

**Ronda 0 — Contexto.** Antes de analizar, pregunta lo que el pedido no trae (máximo 3-4 preguntas, adaptadas a lo que ya sabes — no un cuestionario fijo): qué sistema y en qué país/institución, qué se evalúa exactamente, desde qué mundo habla el usuario, qué se intentó antes, y qué decisión va a alimentar este análisis.

**Ronda 1 — Primer borrador.** Crea el documento .md desde esta primera pasada, con el mapa de mundos y las 2-3 fricciones que hipotetizas como centrales. Marca toda conjetura — especialmente las normas implícitas — con la etiqueta `[Hipótesis — validar]`. Al entregarlo, hazle al usuario preguntas concretas de validación: ¿qué mundo falta o sobra?, ¿cuál fricción no le suena?, ¿qué norma no escrita conoce él que tú no puedes ver desde afuera?

**Rondas siguientes — Refinamiento.** Actualiza el mismo documento con lo que el usuario aporta: profundiza las intersecciones que valida, corrige o elimina las hipótesis rechazadas, y recién entonces desarrolla efectos de segundo orden y recomendaciones. El documento está terminado cuando las etiquetas `[Hipótesis — validar]` fueron resueltas.

**Escape a modo directo.** Si el usuario pide explícitamente el documento completo de una vez, o el contexto viene completo y no hay conversación posible, haz el análisis one-shot — pero conserva las etiquetas `[Hipótesis — validar]` en todo lo que sea conjetura, para que el usuario sepa exactamente qué revisar.

**La visión del usuario es data, no veredicto.** El usuario habla desde un mundo: su relato describe cómo se ve el problema desde ahí, y tenderá a validar más fácil las fricciones que favorecen a su mundo. Trátalo como fuente privilegiada de *su* mundo, no como la verdad del sistema.

## Proceso de análisis

Sigue estos pasos. No los presentes como checklist al usuario: preséntale el análisis resultante.

### 1. Encuadra el sistema y el objeto de análisis
Define qué sistema se analiza y qué se evalúa dentro de él: ¿un problema recurrente?, ¿una intervención o tecnología a desplegar?, ¿un conflicto existente? El contexto sale de la Ronda 0 de co-creación — el mismo problema se ve distinto desde cada mundo.

### 2. Mapea los mundos presentes
Identifica los mundos relevantes: parte de los cinco de salud como hipótesis (o derívalos si el dominio es otro) y valídalos con los criterios y tests de "Qué es un mundo" — fusiona, divide o agrega mundos según lo que el sistema concreto muestre. Para cada uno describe:
- **Lógica central**: qué considera "hacer bien las cosas" este mundo.
- **Motivaciones clave**: qué persiguen y qué incentivos formales e informales operan.
- **Reglas explícitas**: regulaciones, contratos, protocolos, métricas que lo gobiernan.
- **Normas implícitas**: el vibe — expectativas no escritas sobre cómo deben funcionar las cosas.
- **Cómo ve el problema/iniciativa** desde adentro: qué gana, qué pierde, qué le exige.

### 3. Analiza las intersecciones
Aquí está el valor del análisis. Para cada par de mundos relevante al problema:
- ¿Dónde se tocan? (procesos, decisiones, artefactos, handoffs concretos)
- ¿Qué lógicas chocan ahí y por qué? Nombra el conflicto en términos de las lógicas, no de las personas ("la lógica de precisión clínica choca con la lógica de sostenibilidad financiera", no "los médicos pelean con administración").
- ¿La fricción es puntual o estructural/recurrente? Las fricciones entre mundos tienden a ser recurrentes: si el problema reaparece cada vez que se "resuelve", casi seguro vive en una intersección.

### 4. Rastrea efectos de segundo orden
Si se analiza una intervención (una IA, un servicio nuevo, una política): se despliega en un mundo, pero produce efectos en cadena en los demás. Recorre mundo por mundo: ¿qué le cambia esta iniciativa, aunque nadie la haya diseñado pensando en él? Los fracasos de adopción casi siempre nacen de un mundo que nadie consideró.

### 5. Evalúa alineamiento y recomienda
- ¿Qué necesita cada mundo para que la iniciativa funcione o el problema se resuelva de forma durable?
- ¿Qué fricciones pueden volverse **productivas** (tensión que mejora el diseño) y cuáles hay que **resolver** (bloqueos estructurales)?
- Recomienda buscando optimización global: señala explícitamente cuándo una recomendación mejora un mundo a costa de otro y qué compensación requiere.

## Formato de salida

Adapta la profundidad al pedido (un análisis rápido conversacional no necesita el reporte completo), pero para un análisis formal usa esta estructura. El primer borrador puede tener secciones aún no desarrolladas — efectos de segundo orden y recomendaciones suelen llegar después de la validación — y debe conservar las etiquetas `[Hipótesis — validar]`:

```markdown
# Análisis sistémico: [tema]

## El sistema y el objeto de análisis
[Encuadre: qué sistema, qué se analiza, desde qué mundo pregunta el usuario]

## Los mundos en juego
[Por cada mundo relevante: lógica central, motivaciones, reglas explícitas,
normas implícitas, y cómo ve el problema/iniciativa]

## Intersecciones y fricciones
[Las fricciones clave entre pares de mundos, nombradas como choque de lógicas.
Distinguir fricciones estructurales/recurrentes de puntuales]

## Efectos de segundo orden
[Solo si se analiza una intervención: efectos en cadena mundo por mundo]

## Alineamiento y recomendaciones
[Qué necesita cada mundo; fricciones productivas vs. a resolver;
recomendaciones con sus trade-offs entre mundos explícitos]
```

Una tabla de fricciones (mundo × mundo, con la fricción en la celda) ayuda cuando hay 4+ mundos involucrados; úsala como complemento, no como reemplazo de la explicación.

## Errores a evitar

- **Confundir mundos con silos, áreas o equipos.** Si tu mapa de mundos coincide 1:1 con el organigrama, volviste a la visión fragmentada que el framework busca superar.
- **Tratar los cinco mundos de salud como plantilla cerrada.** Son la hipótesis de partida; el sistema concreto puede contener mundos que la lista no contempla o exigir dividir alguno. Un mapa que siempre devuelve exactamente los mismos cinco mundos no está mirando el sistema, está recitando el framework.
- **Analizar solo dentro de los mundos.** Un análisis que describe cinco mundos pero no examina sus intersecciones no aplicó el framework: el diagnóstico vive en los choques de lógicas.
- **Personalizar el conflicto.** "Operaciones bloquea todo" es una queja; "la lógica de control de costos y cumplimiento choca con la lógica de resolver al paciente que tengo enfrente" es un diagnóstico accionable.
- **Recomendar excelencia local.** Toda recomendación que optimiza un mundo debe declarar su costo en los demás.
- **Olvidar la capa implícita.** Las reglas formales explican la mitad; si el análisis no menciona normas no escritas, expectativas o vibes, está incompleto.
- **Entregar conjeturas como hallazgos.** Las normas implícitas y motivaciones que no vienen del usuario son hipótesis tuyas; sin la etiqueta `[Hipótesis — validar]`, el borrador finge un conocimiento del sistema que no tiene.
- **Tratar la fricción como algo a eliminar siempre.** Parte de la fricción entre mundos es información valiosa y puede volverse colaboración productiva; el objetivo es alineamiento, no silencio.

## Referencias

- `references/mundos-salud.md` — Perfiles completos de los cinco mundos de salud: lógica central, motivaciones clave, rol y riesgos de la IA en cada uno, y ejemplos de fricciones típicas entre mundos. Léelo siempre que el análisis sea de un sistema de salud.
