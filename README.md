# aura-aromas-automatizacion
# Aura Aromas – Sistema de automatización comercial con IA y RAG

## 1. Descripción del proyecto

Aura Aromas es una propuesta de automatización de procesos comerciales para una distribuidora mayorista de productos aromáticos y de ambientación para el hogar.

El proyecto consiste en desarrollar un sistema basado en **n8n, inteligencia artificial y arquitectura RAG (Retrieval-Augmented Generation)** que permita automatizar la recepción y gestión de pedidos provenientes de un e-commerce y la atención de consultas comerciales a través de WhatsApp Business.

La solución busca reducir las tareas manuales, agilizar la comunicación con los clientes, centralizar la información comercial y mejorar la capacidad de atención ante un volumen elevado de pedidos y consultas.

### Productos comercializados

- Sahumerios.
- Esencias aromáticas.
- Hornitos.
- Difusores.
- Home sprays.
- Textiles aromáticos.
- Velas.

### Público objetivo

Comercios minoristas, perfumerías, bazares, locales de decoración y revendedores que compran productos al por mayor.

---

## 2. Caso de negocio: problema identificado

En una distribuidora mayorista, la gestión de pedidos y la atención comercial implican una gran cantidad de tareas repetitivas.

Entre ellas se encuentran:

- Recibir y revisar pedidos realizados desde el e-commerce.
- Comprobar que los productos existan y que haya disponibilidad de stock.
- Verificar precios, cantidades e importes.
- Registrar pedidos y actualizar sus estados.
- Enviar instrucciones de pago a los clientes.
- Responder consultas sobre productos, aromas, características y disponibilidad.
- Consultar el estado de pedidos.
- Derivar reclamos y situaciones que requieren intervención humana.

Cuando estas actividades se realizan manualmente, aumentan los tiempos de respuesta, la posibilidad de cometer errores y la carga operativa del equipo comercial.

Además, a medida que crece la cantidad de clientes, mantener una atención rápida y organizada se vuelve más difícil sin incorporar recursos humanos adicionales.

### Solución propuesta

Se propone implementar un sistema de automatización que conecte el e-commerce, WhatsApp Business, Google Sheets, Google Drive, Supabase y un modelo de inteligencia artificial.

El sistema permite automatizar la recepción y validación de pedidos, enviar instrucciones de pago, responder consultas frecuentes y derivar los casos que necesitan intervención humana.

De esta manera, el personal puede concentrarse en tareas de mayor valor, como la gestión de reclamos, la verificación de pagos y la toma de decisiones comerciales.

---

## 3. Objetivos de la automatización

### Objetivo general

Diseñar un sistema de automatización inteligente que optimice la gestión de pedidos y la atención comercial de una distribuidora mayorista mediante herramientas de integración, inteligencia artificial y recuperación de información contextualizada.

### Objetivos específicos

- Automatizar la recepción y validación de pedidos del e-commerce.
- Consultar precios y disponibilidad desde una base centralizada.
- Registrar automáticamente los pedidos en Google Sheets.
- Enviar confirmaciones e instrucciones de pago por WhatsApp.
- Incorporar un agente de IA capaz de interpretar consultas y seleccionar acciones.
- Implementar una arquitectura RAG para recuperar información comercial.
- Reducir los tiempos de respuesta y las tareas repetitivas.
- Derivar automáticamente los casos complejos al equipo humano.
- Mantener un registro de pedidos e interacciones para facilitar el seguimiento.

---

## 4. Arquitectura general del sistema

La solución está organizada en tres workflows independientes que trabajan de manera complementaria.

### Workflow 1: Recepción y gestión de pedidos del e-commerce

Este flujo comienza cuando un cliente realiza un pedido en la tienda online.

1. El e-commerce envía los datos del pedido a n8n mediante un Webhook.
2. Se normalizan los datos recibidos.
3. Se validan los campos obligatorios y se comprueba que el pedido no haya sido procesado anteriormente.
4. Se consulta Google Sheets para obtener precios y disponibilidad.
5. Se recalculan y validan los importes.
6. Si los datos son correctos, se registra el pedido.
7. Se envía una plantilla de WhatsApp Business con el resumen del pedido y las instrucciones de pago.
8. Se registra el resultado del envío y el estado del pedido.

Los pedidos que presentan inconsistencias no reciben instrucciones de pago automáticamente y se derivan para revisión.

### Workflow 2: Atención inteligente por WhatsApp

Este flujo recibe los mensajes enviados por los clientes mediante WhatsApp Business Cloud API.

1. Un Webhook recibe los mensajes entrantes.
2. Se identifican los datos del remitente y el contenido del mensaje.
3. Se verifica que el mensaje no haya sido procesado anteriormente.
4. Se consulta Google Sheets para recuperar información sobre productos, precios, stock y pedidos.
5. Se recupera información contextual desde Supabase Vector Store.
6. El AI Agent interpreta la consulta y selecciona una acción.
7. Un Structured Output Parser valida la estructura de la respuesta.
8. Un nodo Switch dirige la ejecución según la acción seleccionada.
9. El sistema responde por WhatsApp o deriva la consulta mediante Gmail.
10. Se registra la interacción en Google Sheets.

### Workflow 3: Ingesta de información para RAG

Este flujo permite incorporar y actualizar el conocimiento comercial utilizado por el agente.

1. Se obtienen documentos almacenados en Google Drive.
2. Se extrae el contenido de los documentos.
3. Se divide el texto en fragmentos mediante un Text Splitter.
4. Se generan embeddings utilizando OpenAI.
5. Se almacenan los vectores y sus metadatos en Supabase Vector Store.

Esta información permite que el agente recupere documentación relevante al responder consultas.

---

## 5. Arquitectura RAG

La arquitectura RAG permite que el agente consulte una base de conocimiento antes de generar una respuesta.

Se utiliza para almacenar información relativamente estable, como:

- Características de los productos.
- Descripción de aromas.
- Recomendaciones de uso.
- Diferencias entre productos.
- Políticas comerciales.
- Preguntas frecuentes.
- Condiciones generales de compra mayorista.

### Tecnologías utilizadas

- **Google Drive:** almacenamiento de documentos comerciales.
- **OpenAI Embeddings:** transformación de textos en representaciones vectoriales.
- **Supabase Vector Store:** almacenamiento y recuperación de información mediante búsqueda vectorial.
- **AI Agent:** interpretación de consultas y utilización del contexto recuperado.

Los precios y el stock no se administran mediante RAG, ya que son datos variables. Para esa información, el agente debe consultar directamente Google Sheets.

---

## 6. Inteligencia artificial: AI Agent

El sistema incorpora un agente denominado **Aura AI**, especializado en atención comercial mayorista.

A diferencia de un nodo de IA que solamente genera texto, el agente interpreta la intención del cliente, consulta herramientas y decide qué acción debe ejecutar.

### Acciones disponibles

- `RESPONDER`: responder consultas generales.
- `RECOMENDAR`: recomendar productos.
- `CONSULTAR_PEDIDO`: consultar el estado de un pedido.
- `SOLICITAR_ACLARACION`: pedir información adicional.
- `PAGO_INFORMADO`: registrar un pago informado por el cliente, pendiente de verificación.
- `DERIVAR`: enviar la consulta al equipo comercial.
- `SIN_STOCK`: informar falta de disponibilidad.

### Límites y controles

El agente no puede inventar precios, stock ni condiciones comerciales. Tampoco puede modificar pedidos, autorizar excepciones ni confirmar pagos sin una verificación confiable.

Los casos ambiguos, inconsistentes o fuera de alcance se derivan al personal correspondiente.

---

## 7. Tecnologías y herramientas

| Herramienta | Función dentro del sistema |
|---|---|
| n8n | Orquestación y automatización de workflows. |
| OpenAI API | Modelo de lenguaje utilizado por el AI Agent. |
| OpenAI Embeddings | Generación de embeddings para RAG. |
| Supabase | Almacenamiento vectorial mediante pgvector. |
| Google Sheets | Catálogo, stock, pedidos e interacciones. |
| Google Drive | Almacenamiento de documentos comerciales. |
| WhatsApp Business Cloud API | Comunicación con clientes. |
| Gmail | Notificaciones y derivaciones al equipo humano. |
| E-commerce | Origen de los pedidos mediante Webhook. |

---

## 8. Decisión de modelo: nube vs. local

Para el agente principal se selecciona un modelo de OpenAI ejecutado en la nube.

Esta decisión se fundamenta en la facilidad de implementación, escalabilidad y disponibilidad de modelos sin necesidad de administrar infraestructura local.

Se considera que el volumen de consultas de una distribuidora mayorista justifica utilizar un servicio cuyo costo depende del consumo.

En cuanto a privacidad, el sistema debe limitar los datos personales enviados al modelo y utilizar únicamente la información necesaria para resolver cada consulta.

La principal desventaja es la dependencia de un proveedor externo y de la conexión a Internet. Para reducir el impacto de posibles interrupciones, se incorporan controles de errores, reintentos y derivaciones humanas.

Ollama representa una alternativa válida para ejecutar modelos localmente, pero requiere hardware adecuado, mantenimiento y recursos de procesamiento. Para el escenario planteado, se prioriza la flexibilidad de un modelo en la nube.

---

## 9. Justificación económica: ROI

La automatización busca reducir el tiempo que el personal dedica a consultas comerciales repetitivas.

Para estimar su impacto económico se plantea un escenario hipotético de una distribuidora mayorista con 500 clientes activos.

**Los valores utilizados son estimaciones ilustrativas para justificar la viabilidad del proyecto y no representan datos reales de operación de Aura Aromas.**

### Escenario de referencia

| Indicador | Valor estimado |
|---|---:|
| Clientes mayoristas activos | 500 |
| Consultas mensuales | 3.000 |
| Tiempo promedio por consulta manual | 8 minutos |
| Tiempo mensual de atención manual | 400 horas |
| Porcentaje de consultas automatizables | 75% |
| Consultas automatizadas | 2.250 |
| Consultas derivadas a humanos | 750 |
| Tiempo humano restante estimado | 100 horas |
| Horas ahorradas mensualmente | 300 horas |
| Valor estimado por hora de trabajo | USD 5 |
| Ahorro bruto mensual | USD 1.500 |
| Costo operativo mensual estimado | USD 120 |
| Inversión inicial estimada | USD 1.500 |

### Cálculo del beneficio

Ahorro bruto mensual:

300 horas × USD 5 = USD 1.500

Beneficio neto mensual:

USD 1.500 − USD 120 = USD 1.380

### Cálculo del ROI

Se utiliza la siguiente fórmula:

ROI = (Beneficio neto / Inversión inicial) × 100

ROI mensual estimado:

(USD 1.380 / USD 1.500) × 100 = 92%

### Recuperación de la inversión

USD 1.500 / USD 1.380 = 1,09 meses.

Según este escenario, la inversión inicial podría recuperarse aproximadamente en 1,1 meses.

### Consideraciones y límites del ROI

El resultado depende del volumen real de consultas, el porcentaje que puede resolverse automáticamente, el costo de las herramientas y el mantenimiento del sistema.

No todas las consultas pueden automatizarse. Los reclamos complejos, las verificaciones de pago y las excepciones comerciales requieren intervención humana.

Además, el cálculo no contempla posibles costos adicionales de implementación, capacitación, soporte, comisiones de WhatsApp o variaciones en el consumo de la API.

Por lo tanto, el ROI presentado debe interpretarse como una proyección de referencia y no como una rentabilidad garantizada.

---

## 10. Manejo de errores y seguridad

El sistema incorpora validaciones para evitar errores durante el procesamiento de pedidos y consultas.

Entre los principales controles se encuentran:

- Validación de campos obligatorios en los pedidos.
- Comprobación de precios y stock antes de enviar instrucciones de pago.
- Control de pedidos y mensajes duplicados mediante identificadores únicos.
- Verificación de respuestas HTTP de las APIs.
- Reintentos controlados ante fallas temporales.
- Validación de la estructura de salida del AI Agent.
- Restricciones explícitas dentro del System Prompt.
- Derivación humana ante consultas ambiguas o fuera de alcance.
- Separación entre pago informado y pago verificado.

Las credenciales y los tokens de acceso deben almacenarse en las credenciales seguras de n8n y no deben incluirse en los archivos exportados ni en el repositorio público.

---

## 11. Estructura del repositorio

La entrega se organiza de la siguiente manera:

```text
aura-aromas-automatizacion/
│
├── README.md
│
├── workflows/
│   ├── 01_pedidos_ecommerce.json
│   ├── 02_atencion_whatsapp_ai.json
│   └── 03_ingesta_rag.json
│
├── documentacion/
│   ├── system_prompt.md
│   └── capturas_workflows/
│
└──
```

Los archivos JSON contienen las exportaciones de los workflows de n8n. La documentación describe el funcionamiento del sistema y las instrucciones del agente.

---

## 12. Conclusión

El proyecto Aura Aromas demuestra cómo la integración de herramientas de automatización, inteligencia artificial y recuperación contextual de información puede optimizar procesos comerciales de una distribuidora mayorista.

La solución permite reducir tareas repetitivas, mejorar los tiempos de respuesta, centralizar la información y facilitar el seguimiento de pedidos y consultas.

La incorporación de un AI Agent permite tomar decisiones dentro del flujo, mientras que la arquitectura RAG aporta información contextualizada para ofrecer respuestas más precisas.

Finalmente, el diseño contempla límites de automatización y mecanismos de intervención humana para mantener el control sobre las operaciones comerciales.

El objetivo no es reemplazar completamente al equipo de atención, sino utilizar la tecnología para liberar tiempo operativo y permitir que las personas se concentren en las actividades que requieren criterio y supervisión.

---

**Proyecto académico:** Automatización de procesos con n8n, Inteligencia Artificial y RAG.

**Caso de negocio:** Aura Aromas – Distribución mayorista de productos aromáticos y de ambientación.
