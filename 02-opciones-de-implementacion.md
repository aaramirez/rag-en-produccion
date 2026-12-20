---
titulo: "Cuatro maneras de implementarlo: servicio administrado, plataforma abierta, framework o a la medida"
curso: "RAG en producción"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cuatro maneras de implementarlo: servicio administrado, plataforma abierta, framework o a la medida

*Antes de elegir una base vectorial hay una decisión anterior: cuánto de la tubería se compra hecha, cuánto se instala y cuánto se programa. Cada respuesta cambia dónde viven los datos de la empresa y quién puede leerlos. Este capítulo compara las cuatro maneras con requisitos escritos y deja la lista de opciones del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html.

**Viernes 12 de marzo de 2027.** Once días después del «50 USD», Rubén Aldana presenta a Valeria Quintero una hoja con dos columnas. A la izquierda, cuatro maneras de llevar el prototipo a producción. A la derecha, lo que Irene Castaño, de seguridad y gobierno, pide que se cumpla sea cual sea la elegida. Valeria no pregunta cuál es la mejor; pregunta cuál se queda sin las que Irene excluye, y cuánto trabajo le deja al equipo. Esa conversación es este capítulo. Los productos que aparecen son ejemplos públicos del mercado a diciembre de 2026, comprobados en su documentación oficial, y **no son recomendaciones**; la historia es ficticia.

## Servicios administrados de las nubes: bases de conocimiento, búsqueda y recuperación agéntica como servicio

> **Imagínalo así.** Hay tres maneras de comer: pedir comida hecha, comprar los ingredientes ya picados o cocinar desde cero. Pedir es lo más rápido y lo que menos controlas (no ves la cocina). Cocinar desde cero te da control total y te cuesta cada tarde. Las cuatro opciones de este capítulo son puntos del mismo menú.

Un **servicio administrado** (*managed service*) es una tubería de generación aumentada por recuperación (*retrieval-augmented generation*, RAG) que opera un proveedor de nube: tú le indicas las fuentes y lo configuras; él extrae, parte, calcula los embeddings, guarda el índice y responde búsquedas por una API (*application programming interface*, interfaz de programación). Tres ejemplos de la documentación oficial a diciembre de 2026:

- **Amazon Bedrock Knowledge Bases** (AWS). Su documentación lo describe como una solución de RAG lista para usar: preprocesa los documentos en fragmentos, los convierte en embeddings, los escribe en un índice vectorial y, en cada consulta, recupera y aumenta el mensaje que se envía al modelo. El índice puede vivir en un almacén que tú creas: la guía lista OpenSearch (gestionado o sin servidores), Amazon S3 Vectors, Aurora PostgreSQL, Neptune Analytics (para GraphRAG, la recuperación sobre un grafo de conocimiento, *knowledge graph*; capítulo 12) y también Pinecone, Redis Enterprise Cloud y MongoDB Atlas. Admite filtros por metadatos. Ver [cómo funcionan las bases de conocimiento](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html) y [los almacenes vectoriales admitidos](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html).
- **Azure AI Search**, hoy documentado como **Foundry IQ (Azure AI Search)** (Microsoft). Es un servicio de búsqueda con consultas de texto completo, vectoriales, híbridas y multimodales, y con enriquecimiento con IA al indexar (partición y vectorización). Para el RAG agente-a-agente ofrece **recuperación agéntica** (*agentic retrieval*): una «base de conocimiento» que descompone la pregunta en subconsultas, recupera en paralelo de varias fuentes, reordena y devuelve evidencia o una respuesta (la documentación la marca como disponible, con algunas capacidades en versión preliminar). La seguridad por documento (listas de control de acceso, *access control list*, ACL, nativas) está disponible de forma general para ciertas fuentes (Blob, ADLS Gen2 —*Azure Data Lake Storage Gen2*, almacenamiento de datos de Azure— y SharePoint indexado) y en versión preliminar para otras; para un sistema de identidad propio se usan filtros de seguridad. Ver [la introducción](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search).
- **RAG Engine** (Google Cloud), ubicado en la documentación bajo la plataforma Gemini. Gestiona la ingesta desde Cloud Storage o Drive, la partición, los embeddings, la indexación en un corpus y la recuperación para fundamentar las respuestas. Su página dice que las claves gestionadas por el cliente (*customer-managed encryption keys*, CMEK) y los perímetros de servicio (*VPC Service Controls*, VPC-SC) se admiten, y que la residencia de datos no se admite; además, en algunas regiones el acceso exige estar en una lista de autorizados, y la tabla de regiones marca cada una como disponibilidad general, lista de autorizados o versión preliminar. Es el tipo de línea que hay que leer antes de elegir. Ver [la descripción general](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-overview).

Lo que **ganas**: una tubería funcionando en días, sin operar servidores de búsqueda, con la seguridad y los registros de una nube que ya usas. Lo que **resta**: la partición y la extracción son las del servicio (con sus perillas), los modelos de embeddings y de reordenamiento suelen ser los de su catálogo, y los nombres, las regiones y las capacidades cambian: dos de los tres servicios aparecen hoy en su documentación bajo una marca o una plataforma nueva (Azure AI Search como Foundry IQ; RAG Engine bajo la plataforma Gemini). Los permisos por documento y la evaluación siguen siendo tuyos en cualquiera de los tres.

*Diagrama: **Un servicio administrado por dentro.** Las fuentes alimentan el conector del servicio, que parte el texto, calcula embeddings con un modelo de su catálogo y los guarda en un almacén vectorial que puede estar en tu cuenta. Tu aplicación llama a la recuperación y le pasa el contexto a un modelo. Abajo, lo que sigue siendo tuyo en esta opción: el conector de permisos por documento, el conjunto dorado, el borrado en todas las copias, y el contrato y la región.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-2))

## Plataformas abiertas que se instalan: RAGFlow, Dify y similares

Una **plataforma abierta** (*open platform*) es una aplicación de código abierto que instalas y operas tú, con interfaz, y que trae casi toda la tubería: crear una base de conocimiento, subir documentos, probar preguntas y publicar un asistente.

- **RAGFlow** es un motor de RAG de código abierto con licencia Apache-2.0. Su proyecto destaca la «comprensión profunda de documentos» para extraer conocimiento de formatos complejos (tablas, escaneos) y trae capacidades de agentes. Se despliega con contenedores o desde el código fuente. Ver [el repositorio](https://github.com/infiniflow/ragflow) y [su documentación](https://ragflow.io/docs/).
- **Dify** es una plataforma de código abierto para crear flujos de trabajo, agentes y tuberías de RAG con un editor visual, que se usa en su nube o se autoaloja. Su licencia es la «Dify Open Source License», descrita como basada en Apache 2.0 con condiciones adicionales: hay que leerlas antes de adoptarla. Ver [el repositorio](https://github.com/langgenius/dify) y [su documentación](https://docs.dify.ai/).

Las instalaciones de estas plataformas están documentadas con contenedores; en este curso se nombran como opción y **ninguna práctica depende de ellas**. Qué ganas: una interfaz para que un equipo no programador pruebe, extractores y particiones configurables sin escribir código, y los datos en tu infraestructura. Qué resta: una aplicación más que instalar, actualizar y asegurar; un modelo de permisos que hay que **comprobar** (si es por documento o solo por base de conocimiento, y cómo se sincroniza con tus fuentes); y la dependencia de su ritmo de cambios. Una plataforma resuelve muy bien «un equipo, una base de conocimiento»; el requisito de Irene, «una persona ve solo lo que ya podía abrir, documento por documento, en cuatro fuentes», es el que más hay que probar.

## Frameworks para programar la tubería: LlamaIndex, Haystack y LangChain

Un **framework** (*framework*) es una biblioteca de componentes dentro de tu aplicación: lectores de documentos, particionadores, conectores a bases vectoriales, reordenadores y las piezas para unirlos. No se instala como servicio: se programa y se despliega con tu código.

- **LlamaIndex**, de código abierto con licencia MIT, es un framework para construir aplicaciones de agentes de IA con datos propios. Ver [su documentación](https://docs.llamaindex.ai/).
- **Haystack** (deepset), con licencia Apache-2.0, es un framework de orquestación de IA para aplicaciones con modelos de lenguaje, organizado en componentes y tuberías. Ver [su documentación](https://docs.haystack.deepset.ai/docs/intro).
- **LangChain**, con licencia MIT, es un framework para construir agentes y aplicaciones con modelos de lenguaje, con interfaces estándar para modelos, embeddings y bases vectoriales; **LangGraph** es el marco de orquestación de bajo nivel de su ecosistema. Ver [su documentación](https://python.langchain.com/docs/introduction/).

Qué ganas: te evitas escribir los conectores y las piezas conocidas, la tubería queda en tu repositorio, se versiona y se prueba como cualquier código. Qué resta: eliges cada pieza (extractor, base, embeddings, reordenador) y las uniones son tuyas; la API del framework cambia con frecuencia y puede esconder lo que ocurre (con qué se parte, qué se envía a qué modelo) justo donde la privacidad lo necesita; y, como en las opciones anteriores, los permisos son tuyos. Para quienes además construyen agentes, la comparación de frameworks de agentes está en [Frameworks de agentes](https://aaramirez.github.io/frameworks-de-agentes/temario.html).

*Diagrama: **Una plataforma abierta se instala; un framework se programa.** A la izquierda, una plataforma se opera como un servicio con interfaz, con su extractor, su partición, su índice y sus flujos. A la derecha, un framework es una biblioteca dentro de tu aplicación: tú escribes la tubería uniendo componentes, la versionas en git y decides cada pieza. En ambos casos la operación y los permisos son tuyos.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-3))

## A la medida: un parser, un modelo de embeddings y una base que ya operas

**A la medida** (*custom*) es elegir cada pieza abierta y unirlas con código propio, apoyándote en lo que la empresa ya opera. No significa escribir todo desde cero: significa que **tú** decides cada pieza y cada contrato entre ellas. Lo que sigue es lo que eligió Valeria el 12 de marzo, como ejemplos del mercado:

- **Extractor:** un extractor abierto. **Docling** es un ejemplo: licencia MIT, nacido en IBM Research Zurich y hoy alojado en la LF AI & Data Foundation, lee PDF, DOCX, PPTX, XLSX, HTML e imágenes y puede ejecutarse en local, algo que importa para datos sensibles (sus modelos tienen licencias propias que hay que revisar). Ver [Docling](https://github.com/docling-project/docling); el capítulo 4 compara extractores.
- **Embeddings:** un modelo abierto multilingüe que corre en la infraestructura de la empresa (capítulo 6).
- **Índice:** PostgreSQL con **pgvector** (la extensión que guarda y busca vectores) y la búsqueda de texto completo de PostgreSQL. La plataforma ya opera PostgreSQL para sus registros; la ACL y los vectores pueden vivir en la misma transacción. Ver [pgvector](https://github.com/pgvector/pgvector) y [la búsqueda de texto de PostgreSQL](https://www.postgresql.org/docs/current/textsearch.html). **Qdrant** quedó como alternativa dedicada, si el volumen o las funciones lo piden (capítulo 7).
- **Reordenador:** un modelo abierto que corre local (capítulo 9).
- **Generación:** `enterprise-fast`, por la puerta de modelos de la plataforma (capítulo 5 de [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/05-puerta-a-los-modelos.html)).

*Diagrama: **La opción elegida: a la medida con piezas abiertas.** Dentro de la infraestructura de la empresa, el extractor, la partición, el modelo de embeddings, PostgreSQL con pgvector, texto y ACL, y el reordenador. A la derecha de la fila, la evaluación. Abajo, el único paso que sale de casa: la generación, por la puerta de modelos, hacia un proveedor con contrato sin retención. La línea punteada indica que a la puerta solo llegan los cinco fragmentos elegidos y la pregunta.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-4))

Qué ganas: control sobre cada dato y cada pieza, y la posibilidad de cambiar una sin tocar las otras. Qué resta: el equipo debe poder elegir, unir, probar y operar todas. Por eso este requisito aparece en la decisión: la opción a la medida exige al menos dos personas que puedan dedicarle tiempo.

*Diagrama: **Qué queda de tu lado en cada opción.** Siete filas (extracción, partición, embeddings, almacén vectorial, conector de permisos, evaluación y operación) y las cuatro opciones en columnas. «Lo trae otro»: lo pone y lo opera el proveedor; «lo configuras»: viene hecho y tú lo ajustas y lo operas; «lo programas»: lo escribes tú. El lado tuyo crece hacia la opción a la medida, y los permisos y la evaluación son tuyos en las cuatro.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-1))

## Dónde viven los datos en cada opción: residencia, retención del proveedor y quién puede leerlos

Todo RAG hace copias del texto: el documento original, el fragmento en el índice, el vector, la consulta, la respuesta, los registros. Cada opción reparte esas copias de otra manera. La figura muestra, para el texto de un documento confidencial, **en qué lugar ocurre cada paso**.

*Diagrama: **Dónde vive el texto en cada opción.** Siete pasos en filas (extracción, partición, embeddings, almacén, reordenador, generación, registros) y las cuatro opciones en columnas. Cada color es un lugar: en casa, en una nube de la empresa (en su cuenta) o en un proveedor. La generación es la única fila igual en las cuatro, porque el modelo siempre es de un proveedor aprobado. Con embeddings y reordenador por API, esas dos filas pasan a «proveedor» en las opciones B, C y D.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-5))

Para cada paso que sale de tu infraestructura hay cuatro preguntas, y las respuestas están en el contrato y la documentación del proveedor, no en este curso:

1. **Residencia:** ¿en qué región se procesa y se guarda? ¿se puede fijar? Una región de la nube no es lo mismo que «dentro del país».
2. **Retención:** ¿qué conserva el proveedor (la consulta, la respuesta, los registros) y por cuánto tiempo? ¿se puede pedir cero?
3. **Lectura:** ¿quién del proveedor puede leerlo y en qué condiciones (soporte, revisión de abuso)?
4. **Uso:** ¿se usa para entrenar o mejorar modelos? ¿bajo qué condiciones por defecto?

Para dar un ejemplo de dónde mirar: la documentación de Bedrock tiene una sección de [protección de datos](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html); la de los otros servicios, la suya. Si la respuesta a una de las cuatro no está escrita, no se asume.

> **Laboratorio interactivo: Mapa de datos: elige una opción y mira por dónde pasa el texto de un documento confidencial y quién lo puede ver**
>
> Elige la opción D y el documento confidencial `POL-FIN-013`: solo la generación sale de casa. Cambia a la A y mira qué pasos salen. Vuelve a D y desmarca «modelos propios»: ¿qué pasos pasan a un proveedor y qué requisito se rompe? Después elige el documento con los datos de Fabián Lugo y desmarca la puerta de modelos: ¿qué cambia en el mensaje?
>
> Ilustrativo: la ubicación de cada paso es la de la configuración típica de cada categoría; en un producto real se comprueba en su documentación y en el contrato.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-lab-1

Hay un dato que este capítulo deja fijado para el resto del curso: **la clasificación decide qué se puede enviar a dónde**. Lo `restringido` no entra al índice. Lo `confidencial` solo viaja a los modelos aprobados por la puerta, con contrato sin retención. Lo `interno` puede ir al proveedor aprobado. La política de clasificación de la empresa es de [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/17-seguridad.html), y los principios generales de privacidad, de [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).

## Modelos propios o por API: embeddings, reordenadores y generación sin que el texto salga de casa

Un RAG usa tres tipos de modelos, y cada uno se puede correr en casa o llamar por API (un servicio externo):

| Modelo | Qué recibe | En casa | Por API |
|---|---|---|---|
| **Embeddings** | cada fragmento (al indexar) y cada pregunta | modelo abierto multilingüe; la indexación toca **todo** el texto | todo el texto de la base viaja al proveedor, y otra vez cuando se reindexa |
| **Reordenador** | la pregunta y 50 candidatos, en cada consulta | modelo abierto local; añade latencia | los fragmentos candidatos viajan al proveedor en cada pregunta |
| **Generación** | la pregunta y 5 fragmentos | pocas veces (exige una GPU, *graphics processing unit*, y operación) | por la puerta de modelos, con contrato sin retención |

Es una buena idea darse cuenta de qué ve cada uno. El modelo de embeddings ve **todo** el texto de la base, no solo lo que se pregunta; por eso, para lo confidencial, la decisión se toma una vez y con cuidado. El reordenador ve los candidatos de cada pregunta. El modelo de generación ve cinco fragmentos por consulta: es lo que menos texto toca, pero también lo que más cerca está de la respuesta que lee una persona.

La regla del **ADR** (*architecture decision record*, registro de decisión de arquitectura; el de este capítulo está más abajo): **embeddings y reordenador en casa; la generación, por la puerta**. Los embeddings propios cuestan infraestructura (una máquina que los calcule al indexar y a cada consulta) pero no cuestan por token; y **no sacan texto de casa**. En el capítulo 6 se comparan tres candidatos anónimos con la partición del capítulo 5: uno abierto y multilingüe, uno por API y uno entrenado solo en inglés; la diferencia entre el abierto y el de la API, de 2 puntos de exhaustividad sobre 100 preguntas, es menor que el ruido de la medición. Los costos y los tamaños de los modelos abiertos y cerrados se comparan en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/10-abiertos-cerrados-y-costo.html).

## La matriz de decisión y los requisitos que se filtran antes de puntuar

Una matriz de decisión con pesos engaña si se usa primero: una opción que viola un requisito de seguridad puede ganar por sumar puntos en velocidad y costo. Por eso se hace en dos pasos:

1. **Se filtra** con los requisitos **excluyentes**: los que no se negocian. Una opción que no los cumple se descarta, sin importar sus puntos. Una que los cumple «con condiciones» queda, y las condiciones se anotan.
2. **Se puntúa** entre las que quedan, con pesos explícitos.

Los excluyentes que fijó Irene Castaño el 12 de marzo:

- Lo `restringido` no entra al índice.
- Lo `confidencial` solo viaja a los modelos aprobados por la puerta, con contrato sin retención.
- Permisos por documento, sincronizados cada 15 minutos.
- Borrado verificable en todas las copias en 30 días o menos.

Y uno que no es de seguridad, pero que también excluye: **el equipo disponible**. La plataforma tiene dos personas con tiempo para esto, no cinco. Los pesos del equipo para puntuar son: control de los datos y los permisos 30; velocidad de arranque 15; esfuerzo de operación (más puntos, menos esfuerzo) 20; poder ajustar la recuperación 20; costo con 52.000 fragmentos 15.

*Diagrama: **La matriz en dos pasos.** Cuatro opciones entran a un filtro con los excluyentes (restringido, confidencial a modelos aprobados, permisos por documento, borrado verificable y equipo disponible). Las que quedan se puntúan con pesos: control 30, arranque 15, operación 20, ajuste 20, costo 15. En el ejemplo gana la opción D con 76, la C con 73, la B con 72 y la A con 70.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-diagrama-6))

> **Laboratorio interactivo: Elige la opción: marca tus requisitos (residencia de datos, permisos por documento, equipo disponible, volumen) y mira qué opciones quedan**
>
> Parte con los requisitos de Irene y un equipo de «2 o más»: quedan las cuatro, con distintas condiciones. Cambia dónde puede vivir el texto a «solo en infraestructura propia»: ¿cuál cae? Baja el equipo a «1 persona»: ¿cuál cae ahora? ¿Qué pasa con el puntaje de las que quedan, y qué te dice que sea tan parecido entre ellas? El deslizador de fragmentos solo cambia la memoria que ocupan los vectores en la lectura (1.024 dimensiones en float32); no cambia qué opciones quedan ni su puntaje, porque el volumen entra a la matriz solo a través del criterio de costo, que el laboratorio no recalcula.
>
> El deslizador solo cambia la memoria de los vectores que muestra la lectura: no cambia qué opciones quedan ni su puntaje. Ilustrativo: las celdas son valores de ejemplo para cada categoría, no de un producto; antes de decidir se comprueba cada celda en la documentación del candidato. Las ponderaciones son las del equipo de la plataforma.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html#02-lab-2

### Práctica (en la terminal): Una matriz de decisión que filtra antes de puntuar

Vas a correr el mismo cálculo del laboratorio en un script de Python que no necesita instalar nada (solo la biblioteca estándar). Los valores de cada celda son del equipo de la plataforma sobre la **categoría**, no sobre un producto: cada celda se comprueba contra la documentación del candidato. Guarda esto como `elegir.py`:

```
"""Matriz de decision: primero se filtran los requisitos excluyentes, despues se puntua (datos sinteticos)."""

# Que tan bien cumple cada opcion un requisito: 2 = cumple, 1 = con condiciones, 0 = no cumple.
OPCIONES = {
    "A servicio administrado": {
        "residencia": {"sin restriccion": 2, "region": 1, "propia": 0},
        "puerta": 1,      # usa modelos de su catalogo; la puerta de la empresa no los intermedia
        "permisos": 1,    # hay filtros por metadatos, pero el conector de ACL lo escribes tu
        "borrado": 1,     # depende de que copias guarda el servicio fuera de tu cuenta
        "personas_min": 0,
        "puntos": {"control": 3, "arranque": 5, "operacion": 5, "ajuste": 2, "costo": 3},
    },
    "B plataforma abierta": {
        "residencia": {"sin restriccion": 2, "region": 2, "propia": 2},
        "puerta": 2, "permisos": 1, "borrado": 2,
        "personas_min": 1,
        "puntos": {"control": 4, "arranque": 4, "operacion": 3, "ajuste": 3, "costo": 4},
    },
    "C framework": {
        "residencia": {"sin restriccion": 2, "region": 2, "propia": 2},
        "puerta": 2, "permisos": 1, "borrado": 2,
        "personas_min": 1,
        "puntos": {"control": 4, "arranque": 3, "operacion": 3, "ajuste": 4, "costo": 4},
    },
    "D a la medida": {
        "residencia": {"sin restriccion": 2, "region": 2, "propia": 2},
        "puerta": 2, "permisos": 2, "borrado": 2,   # la ACL y los vectores viven en la misma base
        "personas_min": 2,
        "puntos": {"control": 5, "arranque": 2, "operacion": 2, "ajuste": 5, "costo": 4},
    },
}
PESOS = {"control": 30, "arranque": 15, "operacion": 20, "ajuste": 20, "costo": 15}  # suman 100

# ---- Cambia estos valores para probar otros escenarios ----
RESIDENCIA = "region"        # "sin restriccion", "region" o "propia"
EXIGE_PUERTA = True          # lo confidencial solo viaja a modelos aprobados por la puerta
EXIGE_PERMISOS = True        # permisos por documento, sincronizados cada 15 minutos
EXIGE_BORRADO = True         # borrado verificable en todas las copias
PERSONAS = 2                 # ingenieros que pueden dedicarse a operarlo
# ------------------------------------------------------------

resultados = []
for nombre, o in OPCIONES.items():
    niveles = [o["residencia"][RESIDENCIA]]
    if EXIGE_PUERTA:
        niveles.append(o["puerta"])
    if EXIGE_PERMISOS:
        niveles.append(o["permisos"])
    if EXIGE_BORRADO:
        niveles.append(o["borrado"])
    if PERSONAS < o["personas_min"]:
        niveles.append(0)
    estado = "DESCARTADA" if min(niveles) == 0 else ("queda, con condiciones" if min(niveles) == 1 else "queda")
    puntaje = sum(PESOS[c] * v for c, v in o["puntos"].items()) / 5
    resultados.append((nombre, estado, puntaje))

print(f"Escenario: residencia={RESIDENCIA}, puerta={EXIGE_PUERTA}, permisos={EXIGE_PERMISOS}, borrado={EXIGE_BORRADO}, personas={PERSONAS}\n")
print(f"{'Opcion':26} {'Filtro':24} Puntaje (0 a 100)")
for nombre, estado, puntaje in sorted(resultados, key=lambda r: (r[1] == "DESCARTADA", -r[2])):
    texto = "-" if estado == "DESCARTADA" else f"{puntaje:.0f}"
    print(f"{nombre:26} {estado:24} {texto}")
```

```
# Windows
python elegir.py

# macOS y Linux
python3 elegir.py
```

1. Mira la tabla: qué opción queda sin condiciones y cuáles con condiciones.
2. Cambia `RESIDENCIA = "region"` a `"propia"` y `PERSONAS = 2` a `1`, y vuelve a correrlo.
3. Pon `EXIGE_PERMISOS = False` y mira qué pasa con el estado de B y C, y con el puntaje de todas: ¿decide el puntaje o decide el filtro?

**Qué observar:** con el escenario del 12 de marzo (el texto puede vivir en una nube de la región, los cuatro excluyentes y dos personas), la salida es: D «queda» con 76, C «queda, con condiciones» con 73, B con 72 y A con 70. Solo D queda sin condiciones porque la ACL y los vectores viven en la misma base. Con `RESIDENCIA = "propia"` y una sola persona, A y D quedan descartadas: A porque corre en la nube de un proveedor, y D porque exige dos personas; sobreviven C (73) y B (72). Con `EXIGE_PERMISOS = False`, B y C pasan a «queda» y solo A conserva condiciones, pero los puntajes no cambian. Los puntajes están a 3 o 4 puntos unos de otros: una valoración cualitativa no distingue esa diferencia, así que lo que decide es el filtro. Las cifras son de ejemplo y cambian si cambias las celdas o los pesos.

El resultado del 12 de marzo, escrito como el ADR que firmó Valeria. Es un formato corporativo propuesto, no un estándar:

```
adr: 0008
titulo: "Base de conocimiento a la medida con piezas abiertas"
estado: aceptado
fecha: 2027-03-12
propone: raldana
decide: vquintero
requisitos_excluyentes:
  - lo restringido no entra al índice
  - lo confidencial solo viaja a modelos aprobados por la puerta, con contrato sin retención
  - permisos por documento, sincronizados cada 15 minutos
  - borrado verificable en todas las copias en 30 días o menos
decision:
  extractor: abierto (ejemplo: Docling)
  embeddings: modelo abierto multilingüe, en la infraestructura de la empresa
  indice: PostgreSQL con pgvector y búsqueda de texto completo
  reordenador: abierto, local
  generacion: enterprise-fast por la puerta de modelos
alternativa_documentada: servicio administrado de una nube
revisar_si: cambia el equipo disponible o la puerta admite embeddings administrados
```

La alternativa queda escrita con la condición que la reabriría. Un ADR que no dice qué lo haría cambiar es una opinión con fecha.

> **Un caso real.** Un operador de fibra hasta el hogar (*fiber to the home*, FTTH) de la región eligió un servicio administrado porque «en una semana había un asistente funcionando». Funcionó, y a los dos meses la delegada de protección de datos preguntó dónde estaban las copias de los documentos de clientes: en el almacén del servicio, en los registros de la nube y en el modelo de embeddings de un tercero. Nadie había anotado esos tres lugares. No cambiaron de opción: documentaron cada copia, fijaron la región y acordaron plazos de borrado con cada proveedor. La lección es que la opción no era el problema; lo era no haber escrito antes dónde se permite que viva cada dato.

> **En la práctica.** **La hoja de Rubén.** Antes del viernes, Rubén Aldana lee la documentación de cada candidato, no su publicidad, y escribe en cada celda de la matriz de dónde salió: el enlace y la fecha. Irene Castaño revisa las cuatro filas de los excluyentes y pide una más: que el ADR diga quién del equipo vuelve a mirar la elección y cuándo. Valeria Quintero decide el viernes 12 y lo registra como el ADR 0008. Esa misma semana Rubén y Celia empiezan a juntar las preguntas reales del centro de atención: antes de construir nada, el equipo escribe con qué se va a medir (capítulo 3).

## La práctica recomendada

La práctica recomendada: **Antes de elegir dónde se busca, decide dónde se permite que viva cada dato.**

La elección entre las cuatro maneras no es técnica primero: es un conjunto de requisitos escritos. Lo que no cumple un excluyente se descarta; entre las que quedan, se puntúa.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una plataforma abierta y un framework?**
  Respuesta: La plataforma se instala y se opera como un servicio con interfaz y trae casi toda la tubería; el framework es una biblioteca dentro de tu aplicación y tú programas la tubería uniendo componentes.
- **¿Por qué los permisos por documento son tuyos en las cuatro opciones?**
  Respuesta: Porque ninguna trae resuelto el conector que lee en cada fuente quién puede abrir cada documento y lo traduce a los grupos de la empresa; algunas ofrecen filtros por metadatos o ACL nativas para ciertas fuentes, pero el resto hay que programarlo y probarlo.
- **¿Qué texto ve el modelo de embeddings y por qué importa para lo confidencial?**
  Respuesta: Todo el texto de la base, al indexar, y cada pregunta. Si es por API, todo el texto sale de casa; por eso para lo confidencial se decide una vez y con cuidado.
- **¿Por qué se filtra con los excluyentes antes de puntuar?**
  Respuesta: Porque una opción que viola un requisito de seguridad podría ganar por sumar puntos en velocidad o costo; los excluyentes no se compensan con puntos.
- **¿Cuáles son las cuatro preguntas que se le hacen a cada paso que sale de casa?**
  Respuesta: Residencia (dónde se procesa y se guarda), retención (qué conserva y cuánto), lectura (quién del proveedor puede leerlo) y uso (si se emplea para entrenar o mejorar modelos).
- **¿Qué debe decir un ADR además de la decisión?**
  Respuesta: Los requisitos que la condicionaron, la alternativa documentada y qué cambio la haría reabrir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la residencia de datos y en qué se diferencia de la soberanía de datos?
   Pista: busca «data residency vs data sovereignty».
2. ¿Qué es un contrato de procesamiento de datos y qué cláusulas importan para un proveedor de IA?
   Pista: busca «data processing agreement AI provider retention».
3. ¿Qué rubros forman el costo total de propiedad de un servicio administrado frente a uno autoalojado y cuáles se olvidan con más frecuencia?
   Pista: busca «total cost of ownership managed vs self-hosted».
4. ¿Qué significa que un software de código abierto tenga licencia MIT, Apache-2.0 o una «basada en Apache 2.0 con condiciones adicionales»?
   Pista: busca «MIT vs Apache 2.0 license differences».
5. ¿Qué es una cuenta de servicio de solo lectura y por qué se prefiere para leer las fuentes?
   Pista: busca «read-only service account principle of least privilege».

## Para saber más

### Para saber más

- [Amazon Bedrock: cómo funcionan las bases de conocimiento](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html) · documentación oficial, en inglés
- [Azure AI Search (Foundry IQ): introducción](https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search) · documentación oficial, en inglés
- [Google Cloud: descripción general de RAG Engine](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-overview) · documentación oficial, en inglés
- [RAGFlow](https://github.com/infiniflow/ragflow) · repositorio y documentación de la plataforma, en inglés
- [Docling](https://github.com/docling-project/docling) · el extractor abierto del ejemplo, en inglés
- [Plataforma agéntica empresarial: conocimiento y memoria](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html) · el RAG con permisos dentro de la plataforma
- [IA en la empresa: comprar o construir](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html) · la decisión de fondo, a nivel de organización
