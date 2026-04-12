# Prompts Utilizados para el Diseno de LTI-JPV

## Herramienta y Modelo

- **Asistente**: Claude (Anthropic) - claude-opus-4-6
- **Interfaz**: Claude Code (VS Code Extension)

---

## Prompt 1: Briefing Inicial de Diseno del Sistema

> You are an expert product engineer with a high expertise in the domain of human resources area.
>
> LTI is a startup that wants to develop the **ATS (Applicant-Tracking System)** of the future. For a description of how LTI works see the image LTI.png.
> Nothing's built yet, so it's time to put on your **product manager** hat and define those key features that will make LTI stand out from the competition:
>
> - Increasing efficiency for HR departments
> - Improve real-time collaboration between recruiters and managers
> - Automations
> - AI assistance in various tasks
>
> It's time to brainstorm, research what the keys to success might be, and write it down for the rest of the team. Take your time and ask any doubt you might have.
>
> ### Your mission is to design the first version of the system, delivering the following artifacts:
>
> - Brief description of LTI software, added value and competitive advantages.
> - Explanation of the main functions.
> - Add a Lean Canvas diagram to understand the business model.
> - Description of the 3 main use cases, with the diagram associated with each one.
> - Data model that covers entities, attributes (name and type) and relationships.
> - High-level system design, both explained and with an attached diagram.
> - C4 diagram that goes in depth into one of the system components, whichever you prefer.
>
> ### Delivery
>
> - Document everything in a single Markdown document (.md) named: `LTI-JPV`.
> - Prompts must be in a separate file: `prompts.md`
> - Leave both files inside a folder with the same name (`LTI-JPV`).

**Contexto proporcionado**: La imagen LTI.png mostrando el ciclo de vida del ATS (Creacion de Puestos -> Publicacion -> Recepcion de Candidaturas -> Revision -> Tests Online -> Programacion de Entrevistas -> Contratacion).

**Lo que hizo Claude**: Analizo la imagen del ciclo de vida del ATS, investigo el panorama competitivo (Greenhouse, Lever, Workday, Ashby, etc.) y produjo el documento completo de diseno del sistema incluyendo los 7 artefactos requeridos con diagramas Mermaid.

---

## Prompt 2: Traduccion al Espanol

> Puedes generarme el mismo documento en español com LTI-JPV-ES.md?

**Lo que hizo Claude**: Genero una traduccion completa del documento al espanol, incluyendo nombres de entidades del modelo de datos, etiquetas de diagramas Mermaid, actores y textos del Lean Canvas.

---

## Prompt 3: Reorganizacion de Ficheros

> A partir de ahora vamos a seguir trabajando con la versión española básicamente. Borra el fichero LTI-JPV.md en inglés y después renombra LTI-JPV-ES.md a LTI-JPV.md.

**Lo que hizo Claude**: Elimino el fichero en ingles y renombro el fichero en espanol a LTI-JPV.md.

---

## Prompt 4: Registro de Prompts

> Puedes añadir los prompts que no estén al fichero prompts.md? En general cualquier prompt que escriba quiero que se registre ahí.

**Lo que hizo Claude**: Actualizo prompts.md anadiendo todos los prompts faltantes y reestructurando el fichero en espanol.

---

## Prompt 5: Mejorar Vision General

> El apartado "1.1 Visión General" debería explicar un poco más el flujo principal de contratación. No debe sobrepassar las 150 palabras pero sí dar una visión que aun siendo de alta nivel permita hacerse mejor una primera idea del sistema.

**Lo que hizo Claude**: Reescribio la seccion 1.1 anadiendo una descripcion paso a paso del flujo principal (publicacion -> cribado IA -> evaluacion colaborativa -> entrevistas -> oferta), manteniendo el texto dentro del limite de 150 palabras.

---

## Prompt 6: Entidades y Clases del Modelo de Datos en Ingles

> Puedes ponerme las entidades y las clases del apartado 5 en inglés? Si éstas son referenciadas desde otras partes del documento cambialas también para mantener la coherencia.

**Lo que hizo Claude**: Cambio todas las entidades del diagrama ER y la tabla 5.2 a ingles (Company, Department, User, JobPosition, Candidate, Application, PipelineStage, Interview, Evaluation, EvaluationCriteria, Notification, ActivityLog, JobPublication), incluyendo atributos. Tambien actualizo los nombres de eventos de dominio (ApplicationReceived, CandidateScored, etc.) en las secciones 6 y 7 del C4 para mantener coherencia.

---

## Prompt 7: Propuesta de Criba Rapida por Criterios Deal-Breaker

> Uno de los problemas que hay en procesos de contratación es que la falta de información sobre algunos puntos de la oferta hace que haya candidatos que lleguen hasta fases avanzadas del proceso de selección y que descarten la oferta porque el salario es demasiado bajo o bien porque la oferta requiere trabajo presencial y el candidato quiere teletrabajar desde casa. Quiero que como especialista en selección de rrhh intentes integrar una criba rápida basada en criterios clave para evitar que tanto candidatos como reclutadores pierdan el tiempo. Antes de incorporar la propuesta al documento planteame opciones para que pueda elegir o refinar la que juzgue mejor.

**Lo que hizo Claude**: Propuso 5 opciones (A: preguntas eliminatorias pre-candidatura, B: candidatura en dos fases, C: criba post-candidatura, D: matching IA, E: hibrida A+D) con ventajas y riesgos de cada una. Recomendo la E para version completa y la A para V1.

---

## Prompt 8: Refinamiento de la Criba - Compatibilidad con Plataformas Externas

> Para una primera versión veo mejor decantarse por la A pero me gustaría refinar un poco más. Sin embargo si alguien ve la oferta en una plataforma externa como LinkedIn se le podrá enviar antes nuestro cuestionario que nos haya remitdo su CV? Es posible hacerlo dentro de los casos de usos de plataformas como LinkedIn?

**Lo que hizo Claude**: Explico los dos flujos de LinkedIn (Easy Apply con screening questions vs. Apply con redireccion), la compatibilidad de Indeed y otras plataformas, y propuso un enfoque en tres niveles segun canal de origen (career page propia, plataformas con soporte de preguntas, plataformas sin soporte).

---

## Prompt 9: Incorporacion de la Criba al Documento

> Me parece bien. Incorporalo al plan. No te olvides de actualizar los prompts en prompts.md, creo que los últimos prompts no se han incorporado. Incorpora los que no estén.

**Lo que hizo Claude**: Incorporo la funcionalidad de criba rapida deal-breaker al documento principal: nueva seccion 2.2 en funciones principales, caso de uso 4.1 actualizado con flujo de criba, nuevas entidades ScreeningQuestion y ScreeningResponse en el modelo de datos con sus relaciones. Actualizo prompts.md con todos los prompts faltantes (7, 8, 9).

---

## Prompt 10: Criba Rapida en Vision General y Valor Anadido

> Puedes añadir la feature de cribado rápido a la visión general y al valor añadido?

**Lo que hizo Claude**: Actualizo la seccion 1.1 mencionando la criba deal-breaker en el flujo principal, y anadio una nueva fila "Criba Deal-Breaker" en la tabla de valor anadido 1.2.

---

## Prompt 11: Revision de Feedback de CodeRabbit

> Puedes revisar el siguiente feedback de coderabbit siendo crítico y ver qué cosas tiene razón y cual es más discutible. No modifiques nada por ahora, simplemente revisa y propon cambios si crees necesario o argumenta porque no si crees que los cambios no son acertados.
> [Se pego el feedback completo de CodeRabbit con 5 hallazgos]

**Lo que hizo Claude**: Analizo los 5 hallazgos de CodeRabbit, valido la cardinalidad ER (correcto), PIPELINE_EVENT (correcto pero excesivo), language tag (trivial, correcto), compliance GDPR (valido pero fuera de alcance para V1), y ortografia (parcialmente correcto). Presento tabla resumen con veredicto y accion recomendada.

---

## Prompt 12: Aplicar Solo el Hallazgo 3

> Solo el 3.

**Lo que hizo Claude**: Aplico el cambio trivial de anadir `text` como language tag al bloque de codigo ASCII del Lean Canvas.

---

## Decisiones de Diseno y Razonamiento

Las siguientes decisiones clave se tomaron durante el proceso de diseno:

1. **IA-Nativa vs. IA-Anadida**: Se posiciono LTI como IA-nativa desde su concepcion en lugar de anadir funciones de IA a un ATS tradicional. Este es el diferenciador mas fuerte frente a competidores establecidos.

2. **Colaboracion en Tiempo Real**: Se eligieron funcionalidades en tiempo real basadas en WebSocket, inspiradas en Figma/Notion, abordando el punto de dolor comun de las discusiones de contratacion asincronas por email.

3. **Arquitectura de Microservicios**: Seleccionada sobre monolito para escalado independiente (el servicio de IA necesita computacion GPU, la colaboracion necesita WebSockets de baja latencia) y autonomia de equipos.

4. **C4 en Profundidad del Servicio de IA**: Se eligio el Servicio de IA y Automatizacion para el drill-down C4 por ser el componente mas diferenciador y arquitectonicamente complejo.

5. **Diagramas Mermaid**: Se uso Mermaid para todos los diagramas (secuencia, ER, flowchart, C4) para renderizado nativo en Markdown sin herramientas externas.

6. **Arquitectura Dirigida por Eventos**: El bus de eventos basado en Kafka permite bajo acoplamiento entre servicios y soporta la naturaleza asincrona del procesamiento IA (la puntuacion toma tiempo, no deberia bloquear al usuario).
