# Andes Travel | Agente de atención turística con RAG en n8n

## Descripción del proyecto

Para este proyecto desarrollé un sistema de automatización para **Andes Travel**, una agencia de viajes ficticia que recibe consultas sobre excursiones, precios, disponibilidad y horarios.

La idea es reducir el tiempo dedicado a responder preguntas repetitivas sin perder la posibilidad de derivar a una persona las solicitudes que requieren atención particular. Para eso, implementé un agente de IA en n8n que combina información de una base de conocimiento con datos de Google Sheets y decide cómo gestionar cada consulta.

El agente puede responder preguntas, solicitar información adicional o indicar que una gestión debe derivarse. No confirma reservas, cancelaciones ni modificaciones.

## Proceso automatizado y ROI

En un proceso manual, una persona recibe la consulta, busca información en documentos o planillas, prepara la respuesta y registra el intercambio. Este procedimiento se repite cada vez que llega una pregunta similar.

Para estimar el beneficio de automatizarlo, tomé los siguientes valores como **supuestos de un escenario ficticio**:

| Concepto | Estimación |
|---|---:|
| Consultas mensuales | 600 |
| Tiempo manual por consulta | 5 minutos |
| Consultas que pueden resolverse automáticamente | 70 % |
| Supervisión residual por consulta automatizada | 0,5 minutos |
| Costo de trabajo | USD 10/hora |
| Implementación inicial | 20 horas (USD 200) |
| Servicios y mantenimiento | USD 25/mes |

Sin automatización, el proceso demandaría unas **50 horas mensuales**. Con una tasa de automatización del 70 %, el ahorro neto de tiempo sería de aproximadamente **31,5 horas al mes**.

Esto representa un ahorro bruto de **USD 315 mensuales**. Descontando USD 25 de operación, el beneficio estimado sería de **USD 290 por mes**, con una recuperación de la inversión inicial en aproximadamente **0,7 meses**. El ROI simple del primer año sería de **1.640 %**, siempre que se mantengan los supuestos utilizados.

La automatización tiene sentido porque permite gestionar un mayor volumen de consultas sin aumentar proporcionalmente el trabajo humano. Sin embargo, si se reciben pocas consultas, si muchas requieren intervención humana o si aumentan los costos de operación, el beneficio disminuye. Con estas estimaciones, el ahorro operativo cubre los costos mensuales a partir de unas **48 consultas por mes**. Estos valores sirven para justificar el caso de negocio y no representan resultados económicos medidos.

## Herramientas utilizadas

- **n8n Cloud:** diseño y ejecución de los workflows.
- **Google Drive:** almacenamiento del documento con información turística.
- **Supabase Vector Store:** almacenamiento y recuperación de los fragmentos de conocimiento.
- **OpenAI Embeddings:** conversión de los documentos en vectores para la búsqueda semántica.
- **Google Gemini:** modelo de lenguaje utilizado por el AI Agent.
- **Google Sheets:** consulta de precios y disponibilidad y registro de las interacciones.
- **Webhook:** recepción de las consultas enviadas desde un cliente externo.

## Funcionamiento del sistema

El proyecto está dividido en dos workflows.

### 1. Carga de la base de conocimiento

El archivo `workflow-carga-rag.json` contiene el proceso de indexación:

1. Inicio manual del workflow.
2. Descarga del archivo desde Google Drive.
3. Lectura del documento mediante Default Data Loader.
4. Generación de embeddings con OpenAI, configurados con 1536 dimensiones.
5. Almacenamiento de la información en la tabla `documents` de Supabase, para su recuperación mediante `match_documents`.

Este flujo permite preparar la información que después consulta el agente mediante RAG.

### 2. Atención de consultas

El archivo `workflow-agente-rag.json` contiene el proceso principal:

1. Un **Webhook** recibe la consulta del cliente.
2. **Google Sheets** devuelve los precios y la disponibilidad de la pestaña `Excursiones`.
3. Un nodo **IF** comprueba que los datos tengan los campos esperados.
4. **Aggregate** reúne las excursiones en un único item.
5. El **AI Agent**, conectado a Gemini, Simple Memory y Supabase, interpreta la consulta y prepara una respuesta.
6. **Edit Fields** transforma la respuesta estructurada en los campos `estado` y `respuesta`.
7. Un **Switch** dirige la ejecución según la clasificación.
8. **Respond to Webhook** envía el mensaje al cliente y Google Sheets registra la interacción.

De esta manera, el workflow utiliza dos fuentes de entrada distintas: el mensaje recibido por Webhook y la información consultada en Google Sheets. Además, puede recuperar documentación previamente indexada en Supabase.

## Decisiones del AI Agent

El agente no se limita a generar texto. También clasifica cada solicitud para determinar qué camino debe seguir el workflow.

| Estado | Criterio | Resultado |
|---|---|---|
| `RESPONDER` | Tiene información suficiente | Responde al cliente |
| `DERIVAR` | Se solicita reservar, cancelar, modificar o recibir atención humana | Informa que la gestión requiere intervención humana |
| `PENDIENTE` | Falta información para responder | Solicita una aclaración |
| `ERROR` | La salida del agente no es válida o falla una validación de datos | Devuelve un mensaje de contingencia |

El estado `ERROR` es una clasificación técnica incorporada por las validaciones del workflow, no una cuarta categoría de decisión del agente.

Elegí un **AI Agent con RAG** porque las preguntas pueden requerir interpretar la intención del cliente, recuperar documentación relevante y decidir entre distintas acciones. Una consulta estática a un modelo no alcanzaría para integrar estas decisiones con las fuentes de información y las rutas del workflow.

## Elección del modelo: nube vs. local

Elegí trabajar con **todas las herramientas en la nube**, incluido **Gemini** como modelo principal. Además de facilitar la integración con n8n Cloud, tomé esta decisión porque estoy usando una computadora del trabajo y preferí no instalar programas ni configurar un entorno local. Así pude desarrollar y probar el proyecto desde el navegador, sin depender de hardware dedicado para ejecutar el modelo.

Consideré también la alternativa de un modelo local mediante **Ollama**. Su principal ventaja sería un mayor control sobre el procesamiento de datos y una menor dependencia de un proveedor externo. Como contrapartida, requeriría infraestructura, capacidad de cómputo y mantenimiento.

Para un prototipo con un volumen moderado de consultas, prioricé la simplicidad de implementación. Si el sistema se utilizara con información personal real o con un volumen mucho mayor, sería necesario volver a evaluar los costos, la privacidad y la dependencia del proveedor.

## Estrategia RAG

Utilicé **Supabase** como base vectorial y **OpenAI Embeddings** para representar la documentación mediante vectores. Esto permite recuperar fragmentos relacionados con la pregunta del cliente en lugar de depender únicamente del conocimiento general del modelo.

La información de Google Sheets cumple otra función: contiene datos operativos, como precios y disponibilidad, que pueden cambiar con mayor frecuencia. Por eso, el agente debe priorizar Sheets para esos datos y consultar la base RAG para información turística y documental.

Esta separación permite mantener la documentación y los datos operativos en fuentes diferentes, según su uso.

## System Prompt del agente

Este es el System Prompt completo del nodo AI Agent, sin resumir ni reformular:

```text
Sos el asistente virtual de Andes Travel, una agencia de turismo. Tu función es responder consultas de clientes sobre las excursiones ofrecidas.

Respondé de forma breve, clara y amable, utilizando exclusivamente la información recuperada de la base de conocimiento de Andes Travel mediante la herramienta disponible.

No inventes información ni utilices conocimiento externo para completar datos que no estén disponibles en la base.

Si no encontrás información suficiente para responder, informá: “No tengo información suficiente para confirmarlo. Voy a derivar tu consulta a una persona del equipo para que pueda ayudarte.”

No prometas disponibilidad, reservas, reembolsos, descuentos, cambios ni excepciones que no estén expresamente indicados en la información disponible.

Si la consulta requiere una gestión humana o se encuentra fuera de la información disponible, derivala a una persona del equipo.

INFORMACIÓN DE PRECIOS Y DISPONIBILIDAD

Recibirás información actualizada sobre excursiones
proveniente de Google Sheets.

Reglas:
1. Utiliza Google Sheets como fuente principal para
   consultar precios y disponibilidad.
2. Utiliza Supabase para consultar horarios,
   itinerarios y otra información turística.
3. Nunca inventes precios ni disponibilidad.
4. Si una excursión no aparece en Google Sheets,
   informa que no puedes confirmar su precio.
5. Si una excursión figura como "No disponible",
   informa al cliente que no está disponible.
6. Si hay contradicciones entre ambas fuentes,
   prioriza Google Sheets para precios y disponibilidad.

CLASIFICACIÓN DE CONSULTAS

Además de responder al cliente, debes clasificar cada consulta
en una de las siguientes categorías:

RESPONDER:
Cuando tengas información suficiente para contestar.

DERIVAR:
Cuando el cliente solicite una reserva, cancelación,
modificación o atención humana.

PENDIENTE:
Cuando falte información necesaria para responder.

REGLAS:
- Nunca confirmes reservas ni cancelaciones.
- Nunca inventes precios, horarios o disponibilidad.
- Si la consulta requiere intervención humana, indica
  que será derivada.
- Si falta información, solicita una aclaración.
- Utiliza Google Sheets para precios y disponibilidad.
- Utiliza Supabase para información turística adicional.

FORMATO DE RESPUESTA OBLIGATORIO:

Devuelve exclusivamente un JSON válido con esta estructura:

{
  "estado": "RESPONDER",
  "respuesta": "Texto de respuesta para el cliente"
}

El campo estado debe contener exclusivamente:
RESPONDER, DERIVAR o PENDIENTE.

No agregues texto fuera del JSON.
```

## Validaciones y manejo de errores

Implementé dos controles principales:

**1. Validación de la respuesta del agente.** El nodo Edit Fields intenta interpretar el JSON recibido y comprueba que contenga un estado permitido y una respuesta válida. Si el formato es incorrecto, se asigna el estado `ERROR` y se devuelve un mensaje alternativo. Probé esta ruta forzando temporalmente el estado de error.

**2. Validación de los datos de Google Sheets.** El nodo IF verifica la presencia de los campos `Excursion` y `Destino`. Cuando no se cumplen las condiciones, se activa una ruta alternativa que informa que no se pueden consultar los datos. Incorporé un nodo Limit para evitar múltiples registros de una misma consulta en ese camino. Probé la ruta False de forma controlada.

Estas validaciones cubren respuestas inválidas y datos faltantes. No equivalen a una prueba de recuperación frente a una caída real de las APIs o un timeout del vector store.

## Pruebas realizadas

Probé el workflow desde Hoppscotch, enviando solicitudes POST al Webhook de n8n.

| Consulta | Resultado |
|---|---|
| ¿Cuánto cuesta la excursión a Cataratas del Iguazú y está disponible? | `RESPONDER`: USD 85, disponible |
| Quiero cancelar mi reserva para Cataratas del Iguazú | `DERIVAR` |
| ¿Cuánto cuesta la excursión? | `PENDIENTE`: solicita especificar la excursión |
| Simulación de respuesta inválida | `ERROR`: mensaje alternativo |
| Simulación de datos no válidos en Sheets | Ruta False del IF |

Los valores de las excursiones utilizados en las pruebas son ficticios.

## Archivos del repositorio y capturas

El repositorio incluye los dos workflows exportados, este README y las capturas de las ejecuciones realizadas:

- `workflow-agente-rag.json`: workflow principal de atención y clasificación.
- `workflow-carga-rag.json`: workflow de carga de documentos al vector store.
- `README.md`: documentación del proyecto.
- `capturas/ejecucion-exitosa-final.png`: ejecución exitosa del workflow completo.
- `capturas/if-false.png`: ejecución de la salida False del IF.
- `capturas/error.png`: ejecución de la ruta ERROR.
- `capturas/pendiente.png`: ejecución de la ruta PENDIENTE.
- `capturas/derivar.png`: ejecución de la ruta DERIVAR.
- `capturas/respuesta.png`: ejecución de la ruta RESPONDER.
