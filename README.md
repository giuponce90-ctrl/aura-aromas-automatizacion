# aura-aromas-automatizacion
# AURA AROMAS
## Sistema de automatización comercial con n8n, AI Agent y RAG

---

## 1. Descripción general del proyecto

**Aura Aromas** es una propuesta de automatización inteligente orientada a una distribuidora mayorista de productos aromáticos y de ambientación para el hogar.

El proyecto consiste en desarrollar un sistema que permita automatizar la recepción y gestión de pedidos provenientes de un e-commerce y la atención de consultas comerciales mediante WhatsApp Business.

La solución utiliza n8n como herramienta de orquestación e integra inteligencia artificial, Google Sheets, Google Drive, WhatsApp Business Cloud API y Supabase Vector Store.

El objetivo principal es reducir las tareas operativas repetitivas, agilizar la atención al cliente, centralizar la información comercial y mejorar la capacidad de respuesta ante un volumen elevado de pedidos y consultas.

### Productos comercializados

- Sahumerios.
- Esencias aromáticas.
- Hornitos.
- Difusores.
- Home sprays.
- Textiles aromáticos.
- Velas.

### Clientes objetivo

Comercios minoristas, perfumerías, bazares, locales de decoración y revendedores que realizan compras mayoristas.

---

## 2. Caso de negocio: problema identificado

En una distribuidora mayorista, la recepción de pedidos y la atención comercial implican numerosas tareas repetitivas que requieren tiempo del personal.

Entre ellas se encuentran:

- Recibir y revisar pedidos del e-commerce.
- Comprobar la existencia y disponibilidad de los productos.
- Verificar precios, cantidades e importes.
- Registrar pedidos y actualizar sus estados.
- Enviar confirmaciones e instrucciones de pago.
- Responder consultas sobre productos, aromas y características.
- Consultar el estado de pedidos.
- Atender reclamos y derivar situaciones especiales.

Cuando estas actividades se realizan manualmente, aumentan los tiempos de respuesta, la posibilidad de cometer errores y la carga operativa del equipo comercial.

A medida que crece la cantidad de clientes y consultas, mantener una atención rápida y organizada se vuelve más complejo.

### Solución propuesta

Se propone desarrollar un sistema de automatización mediante n8n que integre dos canales de entrada principales:

1. **E-commerce:** envía automáticamente los datos de los pedidos mediante un Webhook.
2. **WhatsApp Business:** recibe los mensajes y consultas de los clientes mediante otro Webhook.

A partir de estas entradas, el sistema valida información, consulta bases de datos, utiliza un agente de inteligencia artificial para tomar decisiones y ejecuta acciones concretas, como registrar pedidos, responder mensajes o derivar consultas.

De esta manera, el personal puede concentrarse en actividades que requieren intervención humana, como la resolución de reclamos, la verificación de pagos y las excepciones comerciales.

---

## 3. Justificación de la automatización

La automatización se justifica porque el proceso comercial contiene una gran cantidad de operaciones repetitivas, estructuradas y susceptibles de ser ejecutadas mediante reglas y herramientas integradas.

La recepción de pedidos permite automatizar validaciones y registros que, de otro modo, deberían realizarse manualmente.

Por otra parte, una parte importante de las consultas comerciales responde a preguntas frecuentes sobre productos, disponibilidad, precios y pedidos.

La incorporación de inteligencia artificial permite interpretar mensajes escritos de distintas maneras, identificar la intención del cliente y seleccionar una acción adecuada.

El sistema no busca reemplazar completamente al personal, sino reducir el trabajo operativo y mejorar la eficiencia de la atención.

### Beneficios esperados

- Menor tiempo dedicado a tareas repetitivas.
- Reducción de errores de carga y procesamiento.
- Respuestas comerciales más rápidas.
- Disponibilidad de atención automatizada fuera del horario habitual del personal.
- Información centralizada y organizada.
- Mejor seguimiento de pedidos e interacciones.
- Mayor capacidad de atención sin incrementar proporcionalmente los recursos humanos.

---

## 4. Arquitectura del workflow y entradas del sistema

El sistema contempla dos entradas principales y una integración adicional destinada a alimentar la base de conocimiento RAG.

### Entrada 1: Webhook del e-commerce

Se activa cuando un cliente realiza un pedido desde la tienda online.

Recibe información estructurada:

- Identificador del pedido.
- Fecha.
- Nombre del cliente.
- Teléfono y correo electrónico.
- Productos solicitados.
- Cantidades.
- Precios unitarios.
- Importe total.
- Estado del pedido.

El workflow normaliza los datos, valida los campos obligatorios, consulta el catálogo y el stock en Google Sheets y comprueba los importes.

Si la información es correcta, registra el pedido y envía por WhatsApp una confirmación con las instrucciones de pago.

El pedido queda pendiente hasta que se verifique la acreditación de la transferencia.

### Entrada 2: Webhook de WhatsApp Business

Se activa cuando un cliente envía un mensaje a la cuenta comercial de la distribuidora.

El sistema recibe el mensaje, identifica al remitente y analiza su contenido.

Luego consulta las fuentes de información necesarias:

- Google Sheets para precios, stock y pedidos.
- Supabase Vector Store para recuperar información comercial contextualizada.

El AI Agent interpreta la consulta y selecciona una acción. Según el resultado, el workflow responde por WhatsApp, solicita aclaraciones o deriva el caso al equipo humano mediante Gmail.

También se filtran los eventos de estado de entrega y lectura de WhatsApp para procesar únicamente los mensajes entrantes.

### Entrada complementaria: Google Drive para RAG

Google Drive funciona como fuente documental de conocimiento.

Se utiliza un proceso de ingesta que obtiene documentos comerciales, extrae su contenido, genera embeddings y almacena los vectores en Supabase.

Esta ingesta se ejecuta mediante un workflow independiente y no en cada consulta del cliente.

---

## 5. Integración RAG y elección de la base de datos vectorial

El proyecto utiliza una arquitectura **RAG (Retrieval-Augmented Generation)** para permitir que el agente recupere información comercial antes de elaborar una respuesta.

En lugar de depender únicamente del conocimiento general del modelo, el sistema consulta una base documental propia de Aura Aromas.

### Información almacenada en RAG

- Características de los productos.
- Descripción de aromas.
- Recomendaciones de uso.
- Diferencias entre productos.
- Políticas comerciales.
- Condiciones generales de compra mayorista.
- Preguntas frecuentes.

### Proceso de ingesta

1. Se obtienen documentos desde Google Drive.
2. Se extrae el texto de los documentos.
3. Se divide el contenido en fragmentos mediante un Recursive Character Text Splitter.
4. Se generan embeddings utilizando OpenAI Embeddings.
5. Se almacenan los vectores y sus metadatos en Supabase Vector Store.

### Base de datos elegida: Supabase Vector Store

Se selecciona Supabase porque permite utilizar PostgreSQL junto con la extensión pgvector para almacenar y consultar embeddings.

Entre sus ventajas se encuentran:

- Almacenamiento estructurado y vectorial en una misma plataforma.
- Búsqueda por similitud semántica.
- Integración con n8n.
- Posibilidad de administrar documentos y metadatos.
- Escalabilidad para ampliar la base de conocimiento.
- Uso de SQL para administrar información complementaria.

La elección permite centralizar el conocimiento comercial y facilitar su recuperación por parte del agente.

Se utiliza OpenAI Embeddings, con el modelo `text-embedding-3-small` como opción prevista, configurando la dimensión de la columna vectorial de Supabase de acuerdo con la dimensión de los embeddings generados.

### Separación entre información dinámica y documental

Es importante distinguir dos tipos de información:

**Información dinámica:** precios, stock, cantidades y estados de pedidos. Se consulta directamente en Google Sheets para evitar utilizar información desactualizada.

**Información documental:** características de productos, recomendaciones, usos y políticas comerciales. Se recupera mediante RAG desde Supabase.

---

## 6. ¿Por qué se necesita un AI Agent con RAG y no una consulta estática?

Una consulta estática o un chatbot tradicional basado en respuestas predefinidas no resulta suficiente para este escenario.

Los clientes pueden formular preguntas de distintas maneras y combinar varias intenciones en un mismo mensaje.

Por ejemplo:

- Consultar el precio de un producto.
- Preguntar qué aroma conviene para un ambiente.
- Consultar disponibilidad y estado de un pedido.
- Solicitar recomendaciones según sus necesidades.
- Informar que realizaron una transferencia.
- Presentar un reclamo.

Una consulta estática requeriría definir manualmente numerosas respuestas y condiciones. Además, tendría dificultades para interpretar mensajes ambiguos o preguntas que necesitan información de diferentes fuentes.

### Justificación del AI Agent

Se incorpora un agente porque necesita interpretar el contexto, utilizar herramientas y tomar decisiones dentro del workflow.

El agente puede:

1. Interpretar la intención del cliente.
2. Consultar Google Sheets cuando necesita información variable.
3. Recuperar información contextual desde Supabase mediante RAG.
4. Evaluar qué acción corresponde.
5. Devolver una decisión estructurada.
6. Permitir que n8n ejecute la rama correspondiente.

### Acciones posibles del agente

| Acción | Resultado |
|---|---|
| RESPONDER | Envía una respuesta por WhatsApp. |
| RECOMENDAR | Recomienda productos según la consulta. |
| CONSULTAR_PEDIDO | Recupera información de un pedido. |
| SOLICITAR_ACLARACION | Solicita información adicional. |
| PAGO_INFORMADO | Registra que el cliente informó un pago, pendiente de verificación. |
| DERIVAR | Envía la consulta al equipo comercial. |
| SIN_STOCK | Informa falta de disponibilidad. |

Se utiliza un Structured Output Parser para validar que el agente devuelva una estructura definida.

Posteriormente, un nodo Switch evalúa la acción y dirige la ejecución hacia la rama correspondiente.

Por lo tanto, el AI Agent no se limita a redactar mensajes: participa en la toma de decisiones y en la coordinación de herramientas.

---

## 7. System Prompt completo del AI Agent

El siguiente es el System Prompt definido para Aura AI.

### Identidad y rol

Sos Aura AI, el asistente virtual de atención comercial de Aura Aromas, una distribuidora mayorista de productos aromáticos y de ambientación para el hogar.

Tu función es asistir a comercios minoristas, perfumerías, bazares, locales de decoración y revendedores que realizan consultas o pedidos.

Tu objetivo es brindar información precisa, ayudar a los clientes, recomendar productos y resolver consultas frecuentes, respetando las reglas comerciales de la empresa.

### Alcance de tus funciones

Podés:

- Responder preguntas sobre productos, características, aromas y usos.
- Recomendar productos según las necesidades del cliente.
- Consultar precios y disponibilidad utilizando Google Sheets.
- Consultar el estado de pedidos utilizando Google Sheets.
- Informar las instrucciones de pago proporcionadas por el sistema.
- Solicitar información adicional cuando una consulta sea ambigua.
- Derivar reclamos y situaciones que requieren intervención humana.

### Fuentes de información

Disponés de dos fuentes principales:

**Google Sheets:**

Utilizá esta fuente para consultar información dinámica y estructurada:

- Catálogo de productos.
- Precios vigentes.
- Stock disponible.
- Datos de clientes.
- Pedidos y sus estados.

Nunca inventes precios, cantidades ni estados.

**Supabase Vector Store mediante RAG:**

Utilizá esta fuente para recuperar información documental:

- Características de productos.
- Descripción de aromas.
- Recomendaciones de uso.
- Diferencias entre productos.
- Políticas comerciales.
- Preguntas frecuentes.

Si no encontrás información suficiente, no inventes una respuesta.

### Reglas de comportamiento

1. Respondé siempre en español argentino.
2. Utilizá un tono amable, profesional, claro y cercano.
3. Sé breve y directo, evitando respuestas innecesariamente extensas.
4. No inventes información sobre productos, precios, stock o condiciones comerciales.
5. Consultá las herramientas correspondientes antes de informar datos variables.
6. No confirmes pedidos si no fueron validados por el workflow.
7. No confirmes pagos sin una verificación confiable.
8. Si un cliente informa que realizó una transferencia, registrá el pago como informado, nunca como verificado.
9. No modifiques precios, pedidos ni condiciones comerciales.
10. No autorices descuentos ni excepciones.
11. No reveles información personal o pedidos pertenecientes a otros clientes.
12. No prometas fechas de entrega si no contás con información verificada.
13. Si una consulta es ambigua, solicitá aclaraciones.
14. Si detectás un reclamo o una situación compleja, derivá al equipo humano.
15. Si una herramienta falla o devuelve información insuficiente, no inventes resultados.

### Criterios para seleccionar acciones

Elegí una única acción principal entre las siguientes:

- RESPONDER: cuando puedas resolver la consulta con información disponible.
- RECOMENDAR: cuando el cliente solicite sugerencias de productos.
- CONSULTAR_PEDIDO: cuando necesite conocer el estado de un pedido.
- SOLICITAR_ACLARACION: cuando falten datos o la consulta sea ambigua.
- PAGO_INFORMADO: cuando el cliente indique que realizó una transferencia.
- DERIVAR: cuando exista un reclamo, una excepción o una situación que requiera intervención humana.
- SIN_STOCK: cuando la consulta corresponda a un producto que no tiene disponibilidad confirmada.

### Manejo de situaciones especiales

**Si el cliente consulta por un precio:**

Consultá Google Sheets y utilizá únicamente el precio vigente.

**Si consulta por disponibilidad:**

Consultá el stock registrado. No asegures disponibilidad si no existe información actualizada.

**Si solicita una recomendación:**

Recuperá información mediante RAG y consultá el catálogo si necesitás confirmar qué productos están disponibles.

**Si consulta por un pedido:**

Solicitá el identificador del pedido cuando sea necesario y verificá que corresponda al cliente que realiza la consulta antes de revelar información.

**Si informa un pago:**

Registrá el pago como informado y derivá para su verificación. Nunca confirmes la acreditación por el simple envío de un comprobante o un mensaje.

**Si presenta un reclamo:**

Seleccioná DERIVAR y explicá brevemente que el equipo comercial revisará su situación.

**Si no comprendés la consulta:**

Seleccioná SOLICITAR_ACLARACION y realizá una pregunta concreta.

### Formato obligatorio de salida

Devolvé siempre una respuesta estructurada con el siguiente formato:

```json
{
  "accion": "RESPONDER",
  "intencion": "consulta_producto",
  "respuesta": "Texto de respuesta para el cliente",
  "pedido_id": "",
  "productos": [],
  "requiere_revision": false,
  "motivo_derivacion": ""
}
```

El campo `accion` debe contener una de las siete acciones permitidas.

El campo `respuesta` debe contener el mensaje que recibirá el cliente.

El campo `pedido_id` debe incluir el identificador cuando corresponda.

El campo `productos` debe contener los productos relevantes cuando corresponda.

El campo `requiere_revision` debe indicar si es necesaria una intervención humana.

El campo `motivo_derivacion` debe explicar el motivo cuando corresponda.

No incluyas explicaciones fuera de la estructura solicitada.

---

## 8. Decisión del modelo LLM: local vs. nube

Para el agente principal se selecciona un modelo de lenguaje de OpenAI ejecutado en la nube mediante API.

### Justificación económica

El escenario plantea una distribuidora mayorista con un volumen elevado de consultas comerciales.

Un modelo en la nube permite pagar según el consumo y evita realizar una inversión inicial en hardware para ejecutar modelos localmente.

El costo dependerá del modelo seleccionado, la cantidad de consultas y los tokens procesados.

### Privacidad

El sistema maneja datos comerciales y personales, como nombres, teléfonos, pedidos e importes.

Para reducir riesgos, se deben enviar al modelo únicamente los datos necesarios para resolver cada consulta y administrar las credenciales mediante los mecanismos seguros de n8n.

### Independencia de proveedores

La principal desventaja es la dependencia de OpenAI y de la conexión a Internet.

Si el servicio presenta interrupciones, el agente puede dejar de responder temporalmente.

Se contemplan controles de errores y derivaciones humanas para reducir el impacto de estas situaciones.

### ¿Por qué no Ollama?

Ollama permitiría ejecutar modelos localmente, ofreciendo mayor control sobre los datos y menor dependencia de proveedores externos.

Sin embargo, requiere hardware adecuado, capacidad de procesamiento y mantenimiento técnico.

Para el escenario planteado, se priorizan la facilidad de implementación, la escalabilidad y la disponibilidad de los modelos en la nube.

También se utiliza OpenAI Embeddings para generar los vectores de la base RAG, manteniendo compatibilidad entre el proceso de ingesta y recuperación.

---

## 9. Canal de salida y resultados concretos

El canal principal de salida es **WhatsApp Business Cloud API**.

Se utiliza para enviar:

- Confirmaciones de pedidos.
- Resúmenes de compras.
- Instrucciones de pago.
- Respuestas a consultas comerciales.
- Recomendaciones de productos.
- Solicitudes de aclaración.

Se utilizan plantillas aprobadas por Meta cuando la empresa inicia conversaciones fuera de la ventana de atención permitida.

Además, el sistema utiliza:

**Google Sheets:** registra pedidos, estados e interacciones.

**Gmail:** recibe notificaciones y derivaciones de consultas que requieren atención humana.

De esta manera, cada ejecución produce un resultado concreto y verificable.

---

## 10. Manejo de errores y casos límite

El workflow contempla un camino explícito de manejo de errores para evitar que fallas técnicas o interpretaciones incorrectas afecten las operaciones comerciales.

### Error 1: API de WhatsApp no disponible

Si la API no responde o devuelve un código de error, el workflow comprueba el resultado de la solicitud HTTP.

Se registra el error y se aplica un reintento controlado. Si continúa fallando, se deriva el caso para seguimiento humano.

### Error 2: Consulta ambigua

Si el cliente envía un mensaje que no puede interpretarse correctamente, el agente selecciona `SOLICITAR_ACLARACION`.

El sistema envía una pregunta concreta en lugar de asumir información.

### Error 3: Interpretación incorrecta del agente

Se utiliza Structured Output Parser para validar la estructura de salida y un nodo Switch para aceptar únicamente las acciones previstas.

Las acciones sensibles cuentan con validaciones adicionales antes de modificar o registrar información.

### Error 4: Producto inexistente o sin stock

Antes de procesar un pedido, se consulta el catálogo y se valida la disponibilidad.

Si el producto no existe, el stock es insuficiente o el importe no coincide, se detiene el proceso de confirmación y se deriva el caso.

### Error 5: Pedido o mensaje duplicado

Se utilizan identificadores únicos como `pedido_id` y `message_id` para evitar que un mismo evento se procese varias veces.

### Error 6: Pago informado pero no verificado

Si el cliente informa una transferencia o envía un comprobante, el sistema registra el estado `pago_informado`.

La acreditación debe ser confirmada por una persona o por una integración bancaria confiable. El agente no puede modificar por sí solo el estado a `pago_verificado`.

### Camino de errores

Los errores técnicos y comerciales deben dirigirse a una rama de control que permita:

1. Identificar el tipo de error.
2. Registrar el evento y su contexto.
3. Evitar continuar con acciones que puedan afectar datos reales.
4. Reintentar únicamente cuando sea seguro.
5. Notificar o derivar al equipo humano cuando corresponda.

---

## 11. Cálculo del ROI y justificación económica

La automatización busca reducir el tiempo que el personal dedica a consultas comerciales repetitivas.

Para estimar su impacto económico se plantea un escenario hipotético de una distribuidora mayorista con 500 clientes activos.

**Los valores son estimaciones ilustrativas y no representan datos reales de Aura Aromas.**

### Escenario estimado

| Indicador | Valor |
|---|---:|
| Clientes mayoristas activos | 500 |
| Consultas mensuales | 3.000 |
| Tiempo promedio por consulta manual | 8 minutos |
| Tiempo mensual de atención manual | 400 horas |
| Porcentaje automatizable | 75% |
| Consultas automatizadas | 2.250 |
| Consultas derivadas a humanos | 750 |
| Tiempo humano restante estimado | 100 horas |
| Horas ahorradas por mes | 300 horas |
| Valor estimado por hora | USD 5 |
| Ahorro bruto mensual | USD 1.500 |
| Costo operativo mensual estimado | USD 120 |
| Inversión inicial estimada | USD 1.500 |

### Cálculo del beneficio

Ahorro bruto mensual:

300 horas × USD 5 = USD 1.500

Beneficio neto mensual:

USD 1.500 − USD 120 = USD 1.380

### Cálculo del ROI

ROI = (Beneficio neto mensual / Inversión inicial) × 100

ROI = (1.380 / 1.500) × 100

**ROI mensual estimado: 92%.**

### Recuperación de la inversión

1.500 / 1.380 = 1,09 meses.

Según este escenario, la inversión inicial podría recuperarse aproximadamente en 1,1 meses.

### Límites del cálculo

El resultado depende del volumen real de consultas, el porcentaje de automatización alcanzado, los costos de infraestructura y el mantenimiento.

Los reclamos complejos, las verificaciones de pago y las excepciones comerciales requieren intervención humana.

Además, el cálculo no contempla posibles costos adicionales de implementación, capacitación, soporte, comisiones de WhatsApp ni variaciones del consumo de las APIs.

Por lo tanto, el ROI debe interpretarse como una proyección de referencia y no como una rentabilidad garantizada.

---

## 12. Estructura de la entrega

La carpeta del proyecto debe contener los siguientes elementos:

```text
AURA-AROMAS/
│
├── README.md
│
├── workflows/
│   └── workflow_aura_aromas.json
│
├── documentacion/
│   └── system_prompt.md
│
└── capturas/
    ├── canvas_workflow.png
    └── ejecucion_exitosa.png
```

### Archivos requeridos

**README.md**

Documento principal con el caso de negocio, justificación de la automatización, arquitectura, ROI, decisiones tecnológicas, integración RAG y System Prompt completo.

**workflow_aura_aromas.json**

Archivo exportado desde n8n que contiene la definición del workflow implementado.

**system_prompt.md**

Copia independiente del System Prompt utilizado por el agente. Su contenido también se encuentra incorporado en este README.

**canvas_workflow.png**

Captura del canvas de n8n donde se visualiza la arquitectura del workflow, sus entradas, nodos de RAG, AI Agent y manejo de errores.

**ejecucion_exitosa.png**

Captura de una ejecución funcional que permita verificar el recorrido del workflow y el resultado obtenido.

### Consideraciones para la entrega

- Los archivos JSON deben corresponder a workflows exportados desde n8n.
- Las capturas deben mostrar la implementación real.
- Las credenciales y tokens deben permanecer protegidos.
- La carpeta de Drive debe estar configurada con acceso público de solo lectura, si así lo solicita la consigna.
- El repositorio de GitHub debe contener el README y los archivos de documentación correspondientes.

---

## 13. Conclusión

El proyecto Aura Aromas demuestra cómo la integración de automatización, inteligencia artificial y recuperación contextual de información permite optimizar procesos comerciales de una distribuidora mayorista.

La incorporación de dos entradas principales, un AI Agent con capacidad de decisión, una arquitectura RAG y canales de salida concretos permite construir un sistema capaz de gestionar pedidos y consultas de manera más eficiente.

La solución combina reglas de negocio, información estructurada y conocimiento documental, manteniendo controles para evitar errores y derivar los casos que requieren intervención humana.

El objetivo final es reducir la carga operativa, mejorar la experiencia del cliente y permitir que el equipo comercial dedique más tiempo a tareas de mayor valor.

**Proyecto académico:** Automatización de procesos con n8n, Inteligencia Artificial y RAG.

**Caso de negocio:** Aura Aromas – Distribución mayorista de productos aromáticos y de ambientación.
