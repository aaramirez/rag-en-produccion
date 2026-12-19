# RAG en producción

> Cómo construir, asegurar y operar un sistema de generación aumentada por recuperación (RAG) que responde con los documentos de la empresa: las opciones de implementación (servicio administrado, plataforma abierta, framework o a la medida), la evaluación primero, la tubería de indexación (documentos, partición, embeddings, base vectorial, frescura), la tubería de consulta (búsqueda híbrida, reordenamiento, reescritura, citas, RAG agéntico y GraphRAG) y la seguridad y la privacidad de punta a punta: permisos, datos personales, borrado, ataques y operación.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/rag-en-produccion/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/temario.html.

## Parte 1 · El sistema y la decisión

Qué piezas tiene un RAG en producción, de qué maneras se puede implementar y cómo se mide antes de tocar nada.

### 01. El recorrido de una pregunta: del prototipo de una tarde al sistema en producción

Las dos tuberías de un RAG (indexar y consultar), dónde falla cada pieza, cuándo conviene un RAG y cuándo otra cosa, y qué cambia al pasar del prototipo a producción.

- El prototipo de una tarde y las diez cosas que no hace
- La tubería de indexación: documentos, partición, embeddings e índice
- La tubería de consulta: pregunta, recuperación, reordenamiento, contexto y respuesta
- Dónde falla un RAG: no encuentra, encuentra lo que no debe o responde lo que no dice el documento
- RAG, contexto largo, búsqueda clásica o ajuste del modelo (*fine-tuning*): cuándo cada uno
- Seguridad y privacidad desde el diseño: los datos, los permisos y las instrucciones viajan por la misma tubería
- La base de conocimiento de la empresa ficticia y sus primeras preguntas

**Laboratorios**

- Sigue una pregunta: recorre la tubería paso a paso y mira qué se guarda, qué se busca y qué llega al modelo
- Encuentra la falla: para cada respuesta equivocada, marca la pieza que falló

**La práctica recomendada:** Un RAG no es un modelo con documentos: son dos tuberías, y cada pieza tiene su forma de fallar.

### 02. Cuatro maneras de implementarlo: servicio administrado, plataforma abierta, framework o a la medida

Qué resuelve cada opción, qué queda de tu lado, dónde viven los datos en cada una y cómo elegir con requisitos de privacidad, costo y control.

- Servicios administrados de las nubes: bases de conocimiento, búsqueda y recuperación agéntica como servicio
- Plataformas abiertas que se instalan: RAGFlow, Dify y similares
- Frameworks para programar la tubería: LlamaIndex, Haystack y LangChain
- A la medida: un parser, un modelo de embeddings y una base que ya operas
- Dónde viven los datos en cada opción: residencia, retención del proveedor y quién puede leerlos
- Modelos propios o por API: embeddings, reordenadores y generación sin que el texto salga de casa
- La matriz de decisión y los requisitos que se filtran antes de puntuar

**Laboratorios**

- Elige la opción: marca tus requisitos (residencia de datos, permisos por documento, equipo disponible, volumen) y mira qué opciones quedan
- Mapa de datos: elige una opción y mira por dónde pasa el texto de un documento confidencial y quién lo puede ver

**La práctica recomendada:** Antes de elegir dónde se busca, decide dónde se permite que viva cada dato.

### 03. Medir antes de optimizar: el conjunto dorado y las métricas de un RAG

Por qué el conjunto de evaluación va antes que cualquier mejora, cómo se arma con preguntas reales, qué se mide en la recuperación y qué en la respuesta, y cómo usar un modelo como juez sin engañarse.

- Por qué primero la evaluación: sin ella, cada mejora es una opinión
- El conjunto dorado (*golden set*): preguntas reales, respuestas esperadas y fragmentos que deben aparecer
- Métricas de recuperación: exhaustividad (*recall*), precisión, MRR y nDCG
- Métricas de la respuesta: fidelidad (*faithfulness*), pertinencia y abstención correcta
- El modelo como juez (*LLM as a judge*): cómo calibrarlo contra personas
- Herramientas abiertas: RAGAS y otras, y qué miden de verdad
- Preguntas que no deben responderse: permisos, datos personales y temas fuera de alcance en el mismo conjunto

**Laboratorios**

- Calcula las métricas: marca qué fragmentos son pertinentes en cinco búsquedas y mira cómo cambian recall, MRR y nDCG
- Juez contra personas: compara las notas de un juez simulado con las de dos revisores y mira dónde no coinciden

**La práctica recomendada:** Ninguna mejora entra sin que el conjunto dorado diga que mejoró y que nada empeoró.

## Parte 2 · La tubería de indexación

Convertir documentos reales en un índice confiable, actualizado y que se pueda borrar.

### 04. De documento a texto confiable: PDF, tablas, imágenes y escaneos

Cómo se extrae el texto, la estructura y las tablas de documentos reales, cuándo hace falta reconocimiento óptico o un modelo de visión, y qué metadatos acompañan a cada pedazo desde el origen.

- Por qué la calidad de la extracción limita todo lo demás
- Parsers abiertos y servicios: Docling, Unstructured y extractores de las nubes
- Tablas, encabezados y listas: conservar la estructura
- Escaneos e imágenes: OCR (*optical character recognition*, reconocimiento óptico de caracteres) y modelos de visión
- Recuperar páginas como imágenes: la idea de ColPali
- Metadatos desde el origen: fuente, dueño, fecha, versión, clasificación y permisos
- Privacidad en la ingesta: qué documentos no deben entrar y cómo se detectan

**Laboratorios**

- Compara extractores: mira el mismo PDF con una tabla pasado por tres extractores simulados y qué pregunta deja de responderse en cada uno
- Etiqueta el documento: asigna clasificación y permisos y mira quién podrá encontrar cada pedazo

**La práctica recomendada:** Lo que se pierde al extraer ya no lo recupera ningún modelo.

### 05. Partir sin romper el sentido: estrategias de fragmentación

Las estrategias de partición (tamaño fijo, recursiva, por estructura, semántica, padre e hijo) y la recuperación con contexto, con sus costos y cómo elegir con el conjunto dorado.

- Qué es un fragmento (*chunk*) y por qué su tamaño importa
- Tamaño fijo y solapamiento: lo más simple y sus fallas
- Partición recursiva y por estructura: encabezados, párrafos y tablas enteras
- Partición semántica: cortar donde cambia el tema
- Padre e hijo: buscar pedazos chicos y entregar la sección completa
- Recuperación con contexto (*contextual retrieval*): una frase que sitúa cada pedazo
- Elegir con datos: el mismo conjunto dorado con tres estrategias

**Laboratorios**

- Parte un documento: mueve el tamaño y el solapamiento y mira qué pedazo contiene la respuesta y cuál la corta a la mitad
- Padre e hijo: busca con pedazos chicos y mira qué contexto recibe el modelo con y sin la sección padre

**La práctica recomendada:** El fragmento ideal se encuentra solo y se entiende solo.

### 06. Elegir el modelo de embeddings: idioma, tamaño, costo y dónde corre

Cómo comparar modelos de embeddings para documentos en español, qué cambian la dimensión y la cuantización, la decisión entre API y modelo propio, y por qué cambiar de modelo obliga a reindexar.

- Qué hace un modelo de embeddings en un RAG (en un repaso)
- Tablas de comparación como MTEB y por qué no reemplazan tu conjunto dorado
- Español y varios idiomas: modelos multilingües y preguntas que mezclan idiomas
- Dimensión, embeddings Matryoshka y cuantización: memoria frente a calidad
- Por API o en tu infraestructura: costo, latencia y qué texto sale de casa
- Versionar el modelo: un índice por modelo y cuándo reindexar
- Embeddings densos y dispersos (*sparse*): dos maneras de representar un texto

**Laboratorios**

- Busca con vectores: mueve la pregunta en un mapa de dos dimensiones y mira qué fragmentos quedan más cerca y por qué
- Dimensión y memoria: elige dimensión, cuantización y cantidad de fragmentos y mira cuánta memoria ocupa el índice y cuánto cae la exhaustividad

**La práctica recomendada:** El mejor modelo de embeddings es el que gana en tus preguntas y corre donde tus datos pueden ir.

### 07. La base vectorial por dentro: índices, filtros, inquilinos y cuantización

Cómo encuentra vecinos una base vectorial (HNSW, IVF), por qué filtrar cambia el resultado, cómo se separan inquilinos y cómo elegir entre una extensión de la base que ya tienes y un motor dedicado.

- Búsqueda exacta y aproximada: por qué no se compara contra todo
- HNSW e IVF: dos índices aproximados y sus perillas
- Filtros por metadatos antes, durante o después de buscar
- Inquilinos (*multi-tenancy*): una colección por área o un filtro en una sola
- pgvector, Qdrant, OpenSearch, Milvus y servicios administrados: qué resuelve cada uno
- El índice como copia reconstruible: la fuente de verdad está en otro lado
- Cifrado, red y respaldos de la base vectorial

**Laboratorios**

- Recorre un HNSW: sigue la búsqueda por capas y mira cómo cambian la exhaustividad y los pasos al mover las perillas
- Filtrar después rompe: aplica un filtro de permisos antes y después de buscar y mira cuántos resultados quedan

**La práctica recomendada:** Elige la base por cómo filtra y cómo se opera, no por un benchmark de velocidad.

### 08. Mantener el índice vivo: cambios, versiones, borrado y reindexación

Cómo se detectan y aplican los cambios de los documentos, cómo se versiona y se reindexa sin cortar el servicio, y qué hace falta para que un borrado sea de verdad en todas las copias.

- Documentos que cambian: detectar altas, cambios y bajas
- Duplicados y versiones: la política vieja que sigue respondiendo
- Ingesta incremental y reprocesos completos
- Reindexar sin cortar: índice azul y verde (*blue-green*) y cambio de alias
- Borrar de verdad: fragmentos, vectores, cachés, registros y respaldos
- Vectores borrados que siguen ahí: borrado lógico, compactación y prueba de borrado
- Permisos que cambian: un empleado que cambia de área o se va

**Laboratorios**

- La política vieja: actualiza un documento con y sin control de versiones y mira qué responde el asistente
- Borra un cliente: sigue un pedido de borrado por todas las copias y mira cuáles quedan si falta un paso

**La práctica recomendada:** Un dato no está borrado hasta que ninguna copia lo devuelve.

## Parte 3 · La tubería de consulta

Encontrar lo correcto, entregarlo bien y responder solo con evidencia.

### 09. Búsqueda híbrida, fusión y reordenamiento

Por qué los vectores solos fallan con códigos, nombres y siglas, cómo se combinan con la búsqueda por palabras (BM25), cómo se fusionan las listas y cómo un reordenador decide los pocos fragmentos que llegan al modelo.

- Lo que los vectores no encuentran: códigos de error, números de factura y siglas
- BM25 (*Best Matching 25*): la búsqueda por palabras que sigue vigente
- Fusión por rango recíproco (*Reciprocal Rank Fusion*, RRF)
- Reordenadores (*rerankers*): recuperar 50, quedarse con 5
- Reordenadores abiertos y por API, y su costo en latencia
- Cuántos fragmentos dar al modelo

**Laboratorios**

- Híbrida contra vectorial: prueba preguntas con códigos y con conceptos y mira qué encuentra cada método y la fusión
- Reordena: elige cuántos candidatos recuperar y cuántos entregar, y mira cómo cambian la exhaustividad, la latencia y el costo

**La práctica recomendada:** Recupera de más con métodos distintos y deja que el reordenador elija.

### 10. Entender la pregunta: reescritura, descomposición y enrutamiento

Cómo transformar la pregunta antes de buscar: reescribirla con el contexto de la conversación, partirla en subpreguntas, generar una respuesta hipotética (HyDE) y enrutarla al índice o la fuente correcta.

- La pregunta del usuario no es la mejor consulta
- Reescribir con la conversación: «¿y para los comercios?»
- Varias consultas y descomposición en subpreguntas
- HyDE (*Hypothetical Document Embeddings*): buscar con una respuesta imaginada
- Enrutar: qué índice, qué fuente o ninguna
- Lo que nunca se deja a la reescritura: el usuario y sus permisos

**Laboratorios**

- Reescribe la consulta: elige una técnica para una pregunta de seguimiento y mira qué fragmentos encuentra cada una
- Enrutador: decide a qué fuente va cada pregunta (manuales, políticas, datos vivos o ninguna) y compara con la justificación

**La práctica recomendada:** Transforma la consulta todo lo que quieras; la identidad del usuario no se transforma.

### 11. Responder con evidencia: armar el contexto, citar y abstenerse

Cómo se arma el contexto que recibe el modelo, cómo se obliga a citar y se verifica la cita, cuándo debe decir «no lo sé» y cómo separar los datos vivos que se consultan de los documentos que se recuperan.

- Armar el contexto: orden, duplicados y el efecto de perderse en el medio (*lost in the middle*)
- Instrucciones de sistema para responder solo con lo recuperado
- Citas que se pueden comprobar: fragmento, página y versión
- Verificar la respuesta contra las fuentes antes de mostrarla
- Abstenerse bien: «no lo encontré» frente a una respuesta inventada
- Datos vivos frente a documentos: el saldo de un cliente se consulta, no se recupera

**Laboratorios**

- Arma el contexto: ordena y recorta los fragmentos y mira qué respuesta da el modelo simulado y qué cita
- ¿Está en la fuente?: marca qué afirmaciones de una respuesta están respaldadas por los fragmentos y mira la nota de fidelidad

**La práctica recomendada:** Una respuesta sin una cita comprobable es una opinión del modelo.

### 12. Más allá de buscar una vez: RAG agéntico, GraphRAG y datos estructurados

Cuándo una sola búsqueda no basta: el agente que planifica y vuelve a buscar, el grafo de conocimiento que responde preguntas globales y la consulta a datos estructurados, con su costo y sus riesgos.

- Preguntas que una búsqueda no responde: comparar, sumar y relacionar
- RAG agéntico: planificar, buscar, evaluar si alcanza y volver a buscar
- La recuperación agéntica como servicio en las nubes
- GraphRAG: entidades, relaciones y resúmenes por comunidad
- Preguntas sobre tablas: de lenguaje natural a SQL con permisos
- Costo, latencia y nuevos riesgos de cada paso adicional

**Laboratorios**

- Agente buscador: sigue a un agente que descompone una pregunta comparativa y mira cuántas búsquedas hace y cuándo se detiene
- ¿Qué técnica?: para cada pregunta de la empresa, elige RAG simple, agéntico, GraphRAG o SQL y compara con la justificación

**La práctica recomendada:** Agrega pasos solo cuando el conjunto dorado muestre preguntas que una búsqueda no resuelve.

## Parte 4 · Seguridad, privacidad y operación

Que cada persona encuentre solo lo que puede ver, que los datos personales se protejan y se puedan borrar, que los ataques no pasen y que el sistema se opere con costo y calidad medidos.

### 13. Recuperación autorizada: permisos por documento, identidad e inquilinos

Cómo se lleva la identidad del usuario hasta la búsqueda, cómo se sincronizan los permisos de las fuentes, dónde se aplica el filtro y cómo se prueba que no hay fugas entre áreas o clientes.

- El riesgo: el asistente que le muestra a uno lo que solo podía ver otro
- La identidad viaja hasta la búsqueda: usuario, grupos y sesión
- Sincronizar permisos de las fuentes: carpetas, wikis y sistemas
- Filtrar en el índice, no en la respuesta
- Inquilinos y clasificación: índices separados por sensibilidad
- Probar fugas: preguntas cruzadas en el conjunto dorado
- Qué piden las guías: OWASP sobre debilidades de vectores y embeddings

**Laboratorios**

- Dos personas, la misma pregunta: cambia el usuario y sus grupos y mira qué fragmentos encuentra cada uno
- Busca la fuga: aplica el filtro en distintos puntos de la tubería y mira en cuál aparece un documento que no debía

**La práctica recomendada:** El permiso se aplica al buscar; lo que no se recupera no se puede filtrar mal.

### 14. Datos personales en un RAG: minimizar, anonimizar, borrar y decidir dónde viven

Dónde aparecen datos personales en un RAG (documentos, fragmentos, vectores, consultas, registros y cachés), cómo se detectan y se anonimizan, por qué un vector también es un dato personal y cómo se atienden los derechos de las personas.

- Todas las copias: documento, fragmento, vector, consulta, respuesta, registro y caché
- Minimizar: lo que no entra no se filtra
- Detectar y anonimizar antes de indexar: herramientas abiertas y su costo en calidad
- Un vector también es un dato personal: ataques de inversión de embeddings
- Residencia y transferencia: qué texto sale a un proveedor y qué retiene
- Derechos de las personas: acceso, corrección y borrado en todas las copias
- Registros útiles sin datos de más

**Laboratorios**

- Anonimiza: elige qué datos ocultar en un documento de cliente y mira qué preguntas dejan de responderse
- Atiende un pedido de borrado: sigue los datos de un cliente por todas las copias del sistema y marca cuáles quedan

**La práctica recomendada:** Diseña el RAG como si mañana te pidieran borrar a una persona de todas partes.

### 15. Ataques a un RAG: instrucciones escondidas, índice envenenado y extracción

Los ataques propios de un RAG (inyección indirecta en documentos, envenenamiento del índice, extracción de datos y abuso de la búsqueda), cómo se clasifican en las guías públicas y las defensas por capas.

- La superficie de ataque: cualquiera que puede escribir en una fuente indexada
- Inyección indirecta (*indirect prompt injection*): instrucciones dentro de un documento
- Envenenamiento del índice (*RAG poisoning*): documentos plantados para una pregunta
- Extracción: sacar datos del índice preguntando
- Defensas por capas: procedencia, niveles de confianza, separación del contenido y salida controlada
- Pruebas de ataque (*red teaming*) en el conjunto dorado
- OWASP y MITRE ATLAS: cómo se nombran estos riesgos

**Laboratorios**

- Documento con trampa: indexa un documento con una instrucción escondida y mira qué hace el asistente con cada defensa encendida
- Envenena el índice: planta un documento falso para una pregunta y mira qué controles lo detectan

**La práctica recomendada:** Todo lo que se recupera es dato, nunca instrucción.

### 16. Operar un RAG: costo, latencia, caché, observabilidad, gobierno y la hoja de ruta

Cómo se opera un RAG en producción: el costo y la latencia por consulta, la caché semántica y su riesgo de privacidad, las trazas, la evaluación continua, los marcos de gobierno y el camino del piloto a producción.

- El costo por consulta: embeddings, búsqueda, reordenamiento y generación
- Latencia: dónde se va el tiempo y qué se paraleliza
- Caché semántica: ahorro y riesgo de servir la respuesta de otro
- Trazas: qué se buscó, qué se encontró y qué se respondió
- Evaluación continua: deriva, opiniones de usuarios y regresiones
- Gobierno: NIST AI 600-1, ISO/IEC 42001 y lo que piden de un RAG
- La hoja de ruta de la empresa ficticia: del piloto a producción

**Laboratorios**

- Calculadora de costo: mueve el volumen, los candidatos, el reordenador y el modelo y mira el costo y la latencia por consulta
- Caché con permisos: activa la caché semántica con y sin el usuario en la clave y mira cuándo una respuesta llega a quien no debía

**La práctica recomendada:** Lo que no se mide en producción vuelve a ser un prototipo.
