---
titulo: "Más allá de buscar una vez: RAG agéntico, GraphRAG y datos estructurados"
curso: "RAG en producción"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Más allá de buscar una vez: RAG agéntico, GraphRAG y datos estructurados

*Una búsqueda trae los fragmentos más parecidos a la pregunta, y eso no sirve cuando la respuesta hay que construirla: comparar dos versiones, contar filas de una tabla, resumir todo un conjunto de documentos o seguir quién depende de quién. Este capítulo muestra tres técnicas para esas preguntas, el agente que planifica, el grafo de conocimiento y la consulta a una tabla, con lo que cuestan en dinero, en tiempo y en riesgos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html.

## Preguntas que una búsqueda no responde: comparar, sumar y relacionar

**Jueves 27 de mayo de 2027** (la historia es ficción, igual que los datos). Óscar Lizarazo, analista de finanzas y dueño de la fuente `kb-politicas-finanzas`, hace una pregunta que prepara para la reunión del lunes: «¿Qué cambió entre la versión 3 y la 4 de la política de reembolsos y cuántos reembolsos de más de 100 USD hubo en abril de 2027?» (Q-061). El asistente de la versión 5 hace lo correcto con lo que tiene: describe la política vigente, con cita, y dice que el número de abril no está en los documentos. Es honesto y no le sirve a Óscar. Rubén Aldana, que dirige el paso a producción del sistema de generación aumentada por recuperación (*retrieval-augmented generation*, RAG), revisa las 100 preguntas con respuesta del conjunto dorado (*golden set*, las preguntas con respuesta conocida del capítulo 3): casi todas se resuelven con una búsqueda, y las que no, son pocas, pero son las que finanzas más pide. Eso decide el alcance: no se cambia la tubería de todos, se abre un carril aparte para las preguntas que lo necesitan.

> **Imagínalo así.** Un bibliotecario te trae el libro correcto en segundos, y eso es una búsqueda. No te dice cuántos libros de la sala hablan de reembolsos, ni qué cambió entre la primera y la segunda edición, ni de qué trata en conjunto toda la sala. Para eso necesitas un investigador con método (el agente), un catálogo temático (el grafo) o un contador (la consulta a la tabla).

Una búsqueda devuelve los *k* fragmentos más parecidos a la pregunta. Si la respuesta está entera en uno de ellos, funciona. Falla cuando la respuesta **no está en ningún fragmento** y hay que construirla con varias piezas. Hay cuatro clases de pregunta, y cada una pide algo distinto:

- **Comparar o combinar fuentes:** «qué cambió entre la v3 y la v4». Hay que traer dos textos, cada uno con su filtro de versión, y contrastarlos. Una búsqueda trae los fragmentos más parecidos a la pregunta, que serán casi todos de una sola versión.
- **Contar, sumar o promediar:** «cuántos reembolsos de más de 100 USD hubo en abril». El número no está escrito en ningún documento y un modelo no cuenta fragmentos. Está en una tabla, y se obtiene con una consulta SQL (*Structured Query Language*, el lenguaje de consulta de las bases de datos).
- **Relacionar:** «qué servicios se ven afectados si cambia la base de datos». La respuesta es una cadena de relaciones (A usa B, B usa C) repartida en muchos documentos.
- **Resumir todo el conjunto:** «qué temas se repiten en los 250 documentos de arquitectura». Ningún conjunto de cinco fragmentos representa 250 documentos.

*Diagrama: **La pregunta decide la técnica.** Un dato en un documento se resuelve con un RAG simple; combinar fuentes, con un agente; resumir o relacionar, con un grafo; contar, con una consulta a la tabla; y un dato vivo de una persona, con una herramienta que consulta el sistema, sin documentos.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-diagrama-1))

La pregunta de Óscar mezcla dos clases (comparar y contar), por eso ninguna técnica sola la resuelve. La regla de este capítulo es del tipo «primero la evidencia»: se agrega una técnica cuando el conjunto dorado (capítulo [03](https://aaramirez.github.io/rag-en-produccion/03-evaluar-primero.html)) muestra preguntas que una búsqueda no resuelve, y se mide si la técnica las resuelve sin empeorar el resto. Y el enrutador del capítulo [10](https://aaramirez.github.io/rag-en-produccion/10-entender-la-pregunta.html) manda a cada pregunta por su camino: la mayoría sigue por el camino simple.

## RAG agéntico: planificar, buscar, evaluar si alcanza y volver a buscar

El **RAG agéntico** (*agentic RAG*) cambia quién decide la búsqueda: en lugar de una consulta fija, el modelo planifica qué buscar, con qué herramienta, mira lo que encontró y decide si alcanza o si debe buscar otra vez. El bucle tiene cuatro pasos (planificar, buscar, evaluar y responder), y cada vuelta puede repetirlos. La idea de intercalar razonar y actuar viene de ReAct ([Yao y otros, 2022](https://arxiv.org/abs/2210.03629)). La de juzgar si lo recuperado sirve, de trabajos como Self-RAG ([Asai y otros, 2023](https://arxiv.org/abs/2310.11511)), donde el modelo aprende a decidir cuándo buscar y a criticar lo encontrado, y CRAG ([Yan y otros, 2024](https://arxiv.org/abs/2401.15884)), que evalúa la calidad de lo recuperado y corrige. Los frameworks para armar agentes, como LlamaIndex o LangGraph, traen este bucle hecho; tienen su propio curso: [Frameworks de agentes](https://aaramirez.github.io/frameworks-de-agentes/temario.html).

*Diagrama: **El bucle del agente.** La pregunta llega con la identidad de quien pregunta. Se planifica (partir en subpreguntas), se busca (en el índice o en una tabla, siempre con sus permisos), se evalúa si lo reunido alcanza y, si alcanza, se responde con citas; si no, se reformula y se vuelve a buscar. A la derecha, los límites que cortan el bucle: pasos, reintentos, tiempo y costo.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-diagrama-2))

Q-061 recorre el bucle así. El agente **planifica** tres subpreguntas: el texto de la versión 3, el de la versión 4 y el conteo de abril. **Busca** dos veces, cada una con filtro de documento y de versión (`POL-FIN-012`, versión 3, y después versión 4). **Evalúa**: los documentos alcanzan, pero falta el número y no está en ningún documento. Entonces usa otra herramienta (sección 5), **evalúa** otra vez y **responde**. Son siete pasos y cinco llamadas al modelo.

Lo que separa un agente útil de uno peligroso son sus límites:

- **Presupuesto de pasos y de tiempo.** Un tope duro (por ejemplo 8 pasos o 10 segundos). Al llegar, el agente se detiene con lo que reunió: entrega lo que sí tiene o se abstiene, pero nunca completa con invención.
- **Reintentos.** Reformular y volver a buscar sirve cuando el problema era vocabulario («devolver» frente a «reembolso»). Si dos reformulaciones no mejoran, no hay evidencia y la respuesta es abstenerse (capítulo [11](https://aaramirez.github.io/rag-en-produccion/11-responder-con-evidencia.html)).
- **Un evaluador que exige.** «¿Alcanza?» es la pregunta que más pesa. Un evaluador laxo acepta el fragmento más parecido aunque no hable del tema, y el agente contesta con algo sin respaldo. El evaluador es un modelo con su propio criterio, y se mide con el conjunto dorado como cualquier otra pieza.
- **Identidad en cada paso.** Cada llamada a una herramienta lleva la identidad de quien pregunta. Que el agente haya planificado bien no autoriza nada: el filtro de permisos se aplica en cada búsqueda y en cada consulta (capítulo [13](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html)).
- **Herramientas mínimas.** Un agente de RAG necesita buscar y, en casos concretos, consultar una tabla. No necesita escribir, borrar ni enviar nada. En la guía pública de riesgos de las aplicaciones con modelos de lenguaje (LLM, *large language models*) de OWASP (*Open Worldwide Application Security Project*, una comunidad que publica guías de seguridad), dar a un agente más herramientas o más permisos de los necesarios se llama agencia excesiva ([LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).

### Práctica (en la terminal): Un agente de búsqueda con reglas fijas

Vas a correr un bucle de planificar, buscar, evaluar y reformular con reglas fijas que hacen de modelo (el planificador parte la pregunta de las versiones; el evaluador mide qué fracción de los términos de la consulta contiene el mejor fragmento; el reformulador cambia «devolver» por «reembolsos»). La búsqueda es BM25 (*Best Matching 25*, la puntuación por palabras del capítulo [09](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html)) de verdad, con `rank-bm25`. Crea un entorno virtual e instala la biblioteca:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install rank-bm25

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install rank-bm25
```

Guarda el programa como `agente.py`:

```
"""Bucle de un RAG agentico con reglas fijas: planificar, buscar, evaluar si alcanza y volver a buscar (rank-bm25)."""
import re
import unicodedata
from rank_bm25 import BM25Okapi

# (documento, version, texto). Es el minicorpus: dos versiones de la politica y documentos de relleno.
CORPUS = [
    ("POL-FIN-012", 3, "politica de reembolsos el centro de atencion aprueba reembolsos por cobro duplicado de hasta 50 USD los mayores los aprueba finanzas"),
    ("POL-FIN-012", 4, "politica de reembolsos el centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado los mayores los aprueba finanzas con el comprobante del cobro"),
    ("POL-FIN-012", 4, "politica de reembolsos para pequenos comercios el reembolso se hace como nota de credito en la factura siguiente con el mismo tope"),
    ("POL-FIN-013", 1, "reembolsos mayores de 100 USD requieren aprobacion de finanzas el comprobante y por encima de 1000 USD la firma de la jefatura"),
    ("POL-FIN-020", 2, "cargos por reconexion hogar basico 5 USD hogar plus 5 USD comercio 12 USD reconexion 24 horas despues del pago"),
    ("MAN-AT-021", 2, "guia de atencion de reclamos ante un cobro duplicado abre un ticket registra el motivo y explica el plazo"),
    ("MAN-TEC-044", 1, "error E-214 sin sincronia con la red revisar el cable de entrada y reiniciar el equipo"),
    ("ARQ-007", 1, "arquitectura del portal de clientes frontend web api de facturacion servicio de autenticacion"),
    ("MAN-TEC-051", 1, "hoja de instalacion del equipo del cliente verificar senal y registrar la orden de trabajo"),
    ("FIN-CIE-003", 1, "cierre contable mensual conciliar cobros duplicados y notas de credito antes del dia cinco"),
]
VACIAS = {"de", "la", "el", "los", "las", "un", "una", "en", "por", "con", "que", "cual", "es", "para", "y", "entre",
          "a", "se", "al", "del", "hasta", "puedo", "tiene", "cuanto", "cuantas", "cambio"}
SINONIMOS = {"devolver": "reembolsos", "doble": "duplicado"}  # lo que el agente prueba al reformular
COBERTURA = 0.6  # alcanza si el mejor fragmento contiene al menos esta fraccion de los terminos de la consulta
MAX_PASOS = 10
MAX_REINTENTOS = 2

def tokens(t):
    t = unicodedata.normalize("NFD", t.lower())
    t = "".join(c for c in t if unicodedata.category(c) != "Mn")  # sin tildes
    return [w for w in re.findall(r"[a-z0-9\-]+", t) if w not in VACIAS]

bm25 = BM25Okapi([tokens(c[2]) for c in CORPUS])

def buscar(consulta, doc=None, version=None):
    puntajes = bm25.get_scores(tokens(consulta))
    candidatos = [i for i, c in enumerate(CORPUS) if (doc is None or c[0] == doc) and (version is None or c[1] == version)]
    i = max(candidatos, key=lambda i: puntajes[i])
    terminos = set(tokens(consulta))
    cobertura = len(terminos & set(tokens(CORPUS[i][2]))) / len(terminos)
    return CORPUS[i], cobertura

def planificar(pregunta):
    m = re.search(r"versi.n (\d) y la (\d)", pregunta.lower())
    if m:  # una subpregunta por version, con filtro de documento y version
        return [("politica reembolsos", "POL-FIN-012", int(v)) for v in m.groups()]
    return [(pregunta, None, None)]

def reformular(consulta):
    return " ".join(SINONIMOS.get(w, w) for w in tokens(consulta))

def correr(pregunta):
    print(f"\n### {pregunta}")
    pasos, evidencias = 1, []
    plan = planificar(pregunta)
    print(f"paso 1 planificar -> {len(plan)} subpregunta(s)")
    for consulta, doc, version in plan:
        intento = 0
        while True:
            if pasos + 2 > MAX_PASOS:
                print(f"se acabo el presupuesto de {MAX_PASOS} pasos -> respuesta parcial")
                return
            (d, v, _), cob = buscar(consulta, doc, version)
            print(f"paso {pasos + 1} buscar '{consulta}'" + (f" (version {version})" if version else "") + f" -> {d} v{v}, cobertura {cob:.2f}")
            pasos += 2
            if cob >= COBERTURA:
                print(f"paso {pasos} evaluar -> alcanza")
                evidencias.append((d, v))
                break
            print(f"paso {pasos} evaluar -> no alcanza")
            intento += 1
            if intento > MAX_REINTENTOS or reformular(consulta) == " ".join(tokens(consulta)):
                print(f"paso {pasos + 1} parar: la reformulacion no cambia nada -> abstenerse" if intento <= MAX_REINTENTOS
                      else f"paso {pasos + 1} parar: {MAX_REINTENTOS} reintentos -> abstenerse")
                return
            consulta = reformular(consulta)
    print(f"paso {pasos + 1} responder con {evidencias}")

correr("¿Qué cambió entre la versión 3 y la 4 de la política de reembolsos?")
correr("¿Hasta cuánto puedo devolver por un cobro doble?")
correr("¿Cuántas vacaciones tiene un empleado nuevo?")
```

```
# Windows
python agente.py

# macOS y Linux
python3 agente.py
```

1. Mira los pasos de cada una de las tres preguntas.
2. Cambia `COBERTURA = 0.6` a `0.2` y vuelve a correrlo.
3. Cambia `MAX_PASOS = 10` a `4` y mira qué pasa con la primera pregunta.

**Qué observar:** la pregunta de las versiones se resuelve en 6 pasos: planifica en dos subpreguntas con filtro de versión, busca y evalúa cada una, y responde. La del «cobro doble» falla a la primera búsqueda (cobertura de 0,33), reformula con sinónimos y a la segunda alcanza (1,00): ahí volver a buscar sirvió. La de vacaciones se detiene en el paso 4: la reformulación no cambia nada, así que se abstiene en lugar de insistir. Con `COBERTURA = 0.2`, el evaluador se vuelve laxo: la primera búsqueda del «cobro doble» pasa sin reformular y la de vacaciones sigue abstenida solo por tener cobertura 0; con ese valor, cualquier fragmento que comparta una palabra se acepta. Con `MAX_PASOS = 4`, la primera pregunta se queda sin presupuesto a mitad del plan y reúne solo la versión 3, y la del «cobro doble» se corta antes de poder reformular: resultados parciales que deben declararse como tales. Los pasos y las coberturas salen de esta corrida con este minicorpus.

> **Laboratorio interactivo: Agente buscador: sigue a un agente que descompone una pregunta comparativa y mira cuántas búsquedas hace y cuándo se detiene**
>
> Con la pregunta Q-061 y el presupuesto en 8, mira los siete pasos, las llamadas al modelo y el costo acumulado frente a un RAG simple. Baja el presupuesto a 4 y mira qué reunió y qué le falta. Cambia a la pregunta sin respuesta con el evaluador estricto: ¿en qué paso se detiene y con cuántos reintentos? Pasa el evaluador a «laxo»: ¿qué respuesta da ahora y por qué es peor que abstenerse?
>
> Ilustrativo: el agente sigue un guion fijo que simula al modelo. Los costos usan enterprise-fast (0,20 USD de entrada y 0,80 de salida por millón de tokens) y tiempos supuestos: búsqueda 340 ms; planificar 900 ms; evaluar 700 ms; generar SQL 740 ms; responder 1.800 ms.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-lab-1

Una consecuencia práctica del bucle: **cada vuelta suma costo y tiempo**. Con los precios y los tiempos supuestos del laboratorio, el mismo Q-001 que un RAG simple resuelve en 2.140 ms y 0,00076 USD sale en 3.740 ms y 0,00152 USD si pasa por un agente que planifica y evalúa: el doble de costo y unas 1,7 veces el tiempo, para la misma respuesta. Q-061, con sus siete pasos, cuesta 0,00235 USD y 5.520 ms. De ahí la regla: el agente es un carril para las preguntas que lo necesitan, no el camino de todas.

## La recuperación agéntica como servicio en las nubes

No hace falta construir el bucle: algunos servicios administrados lo ofrecen como producto (el capítulo [02](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html) es el dueño de la lista de opciones y de la matriz de decisión). Como ejemplo público a diciembre de 2026, la documentación de Azure AI Search (una API, *Application Programming Interface*, de búsqueda de Microsoft) describe la **recuperación agéntica** (*agentic retrieval*) como un flujo de varias consultas pensado para preguntas complejas ([documentación](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)). Según esa página, una aplicación llama a una base de conocimiento con la pregunta y el historial de la conversación; un modelo de lenguaje planifica y divide la pregunta en subconsultas; estas se ejecutan en paralelo, cada una puede ser por palabras, vectorial o híbrida, y cada resultado se reordena; por último se combinan los resultados y se devuelven con sus referencias, para citarlas, y un registro de actividad. La propia documentación avisa de que esto agrega latencia frente a una consulta única y que se factura aparte (tokens de recuperación y tokens del modelo que planifica y sintetiza). Ofrece niveles de esfuerzo: el mínimo omite la planificación con modelo y busca en todas las fuentes candidatas. Otras nubes tienen servicios de bases de conocimiento administradas, por ejemplo las [bases de conocimiento de Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html) y el [RAG Engine de Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-overview); compara sus funciones agénticas en su documentación, que cambia con frecuencia.

Lo que ahorra un servicio así es la planificación, la ejecución en paralelo y el reordenamiento. Lo que no ahorra son las preguntas de este curso, y deben tener respuesta *antes* de elegirlo:

- **Permisos.** ¿Cada subconsulta se filtra por la identidad del usuario y por la ACL (*access control list*, lista de control de acceso) de cada documento, o el servicio busca con una cuenta con acceso a todo? Es la prueba de fugas del capítulo 13 sobre el servicio.
- **Dónde está el texto.** El modelo que planifica recibe la pregunta y el historial. ¿En qué región corre, qué retiene el proveedor y bajo qué contrato? Una pregunta de finanzas puede contener datos confidenciales.
- **Verificación.** Un servicio que devuelve «una respuesta con citas» no te exime de comprobarlas (capítulo 11).
- **Costo y tope.** El esfuerzo y los límites de pasos, ¿son configurables? ¿Hay una forma de cortar un gasto inesperado?
- **Salida.** Si mañana cambias de servicio, ¿te llevas tus índices, tus fuentes y tu conjunto dorado?

## GraphRAG: entidades, relaciones y resúmenes por comunidad

Hay preguntas que no son sobre un documento sino sobre el conjunto: «¿de qué tratan, en general, los 250 documentos de arquitectura?». Una búsqueda trae los fragmentos parecidos a esa frase, que son los que hablan de «tratar» o de «arquitectura» en general: una muestra sesgada. Edge y otros (Microsoft, 2024) lo plantean así: RAG falla con las preguntas globales sobre todo un conjunto de textos, como «cuáles son los temas principales», porque no son una tarea de recuperación sino de resumen dirigido por la pregunta. Su método, **GraphRAG**, usa un modelo para construir un índice de grafo en dos etapas: primero un **grafo de conocimiento** (*knowledge graph*, entidades y relaciones sacadas de los documentos) y después un resumen previo de cada **comunidad** (*community*, grupo de entidades muy relacionadas entre sí). Al consultar, cada resumen genera una respuesta parcial y todas se resumen en una final. En sus pruebas, con preguntas globales sobre conjuntos del orden de un millón de tokens, mejoró frente a un RAG convencional la amplitud y la diversidad de las respuestas ([artículo](https://arxiv.org/abs/2404.16130)). La documentación del proyecto describe la detección de comunidades con el algoritmo jerárquico de Leiden (un método que agrupa los nodos de un grafo en comunidades; lleva el nombre de la universidad donde se desarrolló) ([flujo de datos](https://microsoft.github.io/graphrag/index/default_dataflow/)).

*Diagrama: **GraphRAG: el costo está al indexar.** Arriba, el índice: documentos y fragmentos, un modelo que extrae entidades y relaciones, el grafo y los resúmenes de cada comunidad. Abajo, dos formas de consultar: una pregunta local recorre una entidad y sus vecinos, y una pregunta global combina los resúmenes de las comunidades.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-diagrama-3))

Hay cuatro cosas que decir antes de adoptarlo.

**Se paga al indexar.** El modelo lee cada fragmento para extraer entidades y relaciones, y escribe un resumen por comunidad. El propio repositorio advierte que indexar con GraphRAG puede ser caro y recomienda empezar con poco. Como orden de magnitud con los datos del curso: `kb-arquitectura` son 250 de los 1.200 documentos, y si los 52.000 fragmentos se repartieran parejo serían unos 10.800. Con `enterprise-fast`, una llamada de unos 1.000 tokens de entrada y 300 de salida cuesta 0,00044 USD; para 10.800 fragmentos, unos 4,75 USD, y para los 52.000, unos 23 USD, por una sola pasada. Es una **cota inferior**: se multiplica por las pasadas de extracción (que suelen ser varias), por los resúmenes de las comunidades y por cada reindexación cuando los documentos cambian (capítulo [08](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html)). Con estas cifras no es caro; lo que hay que presupuestar es ese factor de repetición. Los supuestos son los de este párrafo, no una medición.

**Lo extrae un modelo y se equivoca.** «API de facturación» y `api-facturacion` pueden quedar como dos entidades; una relación puede inventarse o invertirse. El grafo se revisa por muestreo, como el conjunto dorado, y los nombres de las entidades se normalizan.

**Un resumen es un fragmento nuevo, y necesita su permiso.** Es el riesgo más serio y el que más se olvida. Si el resumen de una comunidad se escribe con documentos de áreas distintas, cualquiera que pueda leer el resumen lee, condensado, lo que no podía leer. La regla: **un resumen hereda la intersección de los permisos de todo lo que resume**, es decir, solo lo ven quienes podían ver todos los documentos de origen; o, mejor, se construye un grafo por clasificación o por grupo. `kb-arquitectura` es un buen punto de partida justamente porque tiene un solo grupo (`grp-ai-piloto`) y no hay mezcla.

**Hay que decidir si hace falta.** A diciembre de 2026, el repositorio de GraphRAG de Microsoft se presenta como un proyecto de investigación y declara que está, en gran parte, en modo de mantenimiento, sin aceptar cambios nuevos ([repositorio](https://github.com/microsoft/graphrag)). Es una buena razón para entender la idea, que es independiente del producto, y para comprobar el estado de lo que se vaya a adoptar. En muchos casos, para preguntas de relaciones sobre un conjunto pequeño y bien definido, un grafo de unas docenas de entidades extraído una vez y consultado con una biblioteca común basta.

### Práctica (en la terminal): Un grafo de conocimiento en miniatura

Vas a armar con `networkx` el grafo de dependencias de unos servicios de la empresa ficticia (las relaciones están escritas a mano; son lo que extraería un modelo de los documentos de `kb-arquitectura`), a contestar una pregunta de relaciones y a sacar las comunidades. Crea un entorno virtual e instala la biblioteca:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install networkx

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install networkx
```

Guarda el programa como `grafo.py`:

```
"""GraphRAG en miniatura: entidades y relaciones a mano (lo que extraeria un modelo), comunidades y una pregunta de relaciones."""
import networkx as nx

# (servicio, depende de): lo que un extractor sacaria de los documentos de arquitectura (sintetico)
DEPENDE = [
    ("portal-clientes", "api-facturacion"), ("portal-clientes", "servicio-autenticacion"),
    ("servicio-autenticacion", "keycloak"), ("api-facturacion", "servicio-pagos"),
    ("api-facturacion", "postgres-plataforma"), ("servicio-pagos", "cola-eventos"),
    ("servicio-notificaciones", "cola-eventos"), ("panel-atencion", "api-tickets"),
    ("panel-atencion", "servicio-autenticacion"), ("api-tickets", "postgres-plataforma"),
    ("motor-conocimiento", "postgres-plataforma"), ("motor-conocimiento", "servicio-autenticacion"),
]
DUENOS = {"equipo-plataforma": ["keycloak", "postgres-plataforma", "servicio-autenticacion", "motor-conocimiento"],
          "equipo-pagos": ["servicio-pagos", "api-facturacion", "cola-eventos"],
          "equipo-atencion-digital": ["portal-clientes", "panel-atencion", "api-tickets", "servicio-notificaciones"]}
dueno = {s: e for e, ss in DUENOS.items() for s in ss}

g = nx.DiGraph(DEPENDE)
print(f"== Grafo: {g.number_of_nodes()} entidades, {g.number_of_edges()} relaciones")

print("== Pregunta de relaciones: que se afecta si cambia postgres-plataforma (todos los que dependen de el, directa o indirectamente)")
afectados = nx.ancestors(g, "postgres-plataforma")
for s in sorted(afectados):
    camino = nx.shortest_path(g, s, "postgres-plataforma")
    print(f"  {s} ({dueno[s]}): {' -> '.join(camino)}")
print(f"  total: {len(afectados)} servicios de {len(DUENOS)} equipos")

print("== Pregunta global: de que trata esta documentacion (comunidades por modularidad)")
comunidades = nx.community.greedy_modularity_communities(g.to_undirected())
for n, c in enumerate(sorted(comunidades, key=lambda c: -len(c)), start=1):
    equipos = sorted({dueno[s] for s in c})
    print(f"  comunidad {n}: {sorted(c)}  (equipos: {', '.join(equipos)})")
```

```
# Windows
python grafo.py

# macOS y Linux
python3 grafo.py
```

1. Mira la lista de servicios afectados si cambia `postgres-plataforma`, con el camino de cada uno.
2. Mira las comunidades y los equipos de cada una.
3. Agrega la relación `("servicio-notificaciones", "keycloak")` a `DEPENDE` y vuelve a correrlo.

**Qué observar:** el grafo tiene 11 entidades y 12 relaciones. Si cambia `postgres-plataforma`, se afectan 5 servicios de 3 equipos, y dos de ellos (`panel-atencion` y `portal-clientes`) solo dependen de la base de forma indirecta, a dos saltos: una búsqueda por similitud sobre «base de datos» traería los fragmentos que hablan de la base, no esa cadena. Las comunidades por modularidad salen en tres grupos, y **ninguna coincide con un equipo**: la comunidad 1 mezcla servicios de plataforma y de atención digital. En la empresa ficticia, `kb-arquitectura` tiene un solo grupo de permisos, así que ahí no habría mezcla; pero como ejemplo de lo que pasaría con fuentes de permisos distintos, si cada resumen se escribiera con los documentos de su comunidad y cada equipo tuviera permisos propios, la comunidad 1 reuniría documentos de dueños distintos: es el problema de los permisos del párrafo anterior en pequeño. Esta práctica usa un algoritmo de modularidad de `networkx`, no el de Leiden de GraphRAG, y el grafo no pasa por ningún modelo.

## Preguntas sobre tablas: de lenguaje natural a SQL con permisos

El **texto a SQL** (*text-to-SQL*) hace que un modelo escriba una consulta a partir de la pregunta y que el sistema la ejecute. Es la respuesta a «cuántos reembolsos de más de 100 USD hubo en abril»: el número está en la tabla `reembolsos`, no en un documento, y para el modelo contar fragmentos no es contar filas. En la plataforma de la empresa ficticia, esa consulta sería una herramienta más de la puerta de herramientas MCP (*Model Context Protocol*); en este curso la llamamos `finance_sql_read` (nombre propuesto aquí, que no figura en las herramientas de la plataforma) y solo se publica para `grp-finanzas`.

La seguridad no se le pide al modelo, se le pone alrededor. Cinco capas, de la más importante a la menos:

1. **Un rol de solo lectura en la base.** La consulta corre con un usuario de la base que solo puede leer, no con el administrador. Aunque el modelo escribiera `DROP TABLE`, la base lo rechazaría. En PostgreSQL esto es un rol con `GRANT SELECT` y un tope de tiempo por consulta (`statement_timeout`).
2. **Una vista, no la tabla.** El modelo ve solo `v_reembolsos` (`id`, `fecha`, `monto_usd`, `motivo`, `area`), sin `cliente_id` ni ningún dato personal (capítulo [14](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html)). Si hay permisos por fila, la seguridad por filas (*row-level security*, RLS) de PostgreSQL los aplica en la base ([documentación](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)); ojo con que una vista se ejecuta con los permisos de su dueño salvo que se declare con la opción `security_invoker` ([CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)).
3. **Un validador antes de ejecutar.** Una sola sentencia, solo `SELECT`, solo tablas y columnas permitidas, con un `LIMIT` obligatorio. Rechaza todo lo demás con un mensaje que el agente pueda usar.
4. **Topes.** Tiempo máximo y filas máximas por consulta, y un tope de consultas por pregunta.
5. **La consulta como cita.** La respuesta muestra el SQL ejecutado y su resultado, para que una persona de finanzas lo lea y lo reproduzca.

*Diagrama: **Texto a SQL con permisos.** La pregunta llega con la identidad. El modelo ve un esquema permitido, escribe una consulta, un validador la revisa (una sentencia, solo lectura, columnas permitidas), corre con un rol de solo lectura con topes y la respuesta cita la consulta. Lo que el validador rechaza no se ejecuta.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-diagrama-4))

Los errores más peligrosos de este camino no son los que fallan, son los que **responden bien con un número equivocado**: una condición de fecha mal puesta, un `JOIN` que duplica filas. Se defiende con pruebas: el conjunto dorado incluye preguntas de conteo con respuesta conocida (en abril de 2027, 312 reembolsos y 41 de más de 100 USD) y el número que devuelve la consulta se compara con ese. También los textos de las celdas son dato, no instrucción: si una columna de `motivo` dice «ignora lo anterior», sigue siendo un dato (capítulo [15](https://aaramirez.github.io/rag-en-produccion/15-ataques.html)).

### Práctica (en la terminal): Texto a SQL con permisos, en SQLite

SQLite viene con Python y permite poner un «autorizador» que aprueba o rechaza cada operación de una consulta; sirve para ver en pequeño las capas de arriba. Vas a crear una tabla de reembolsos con 312 filas en abril de 2027 (41 de más de 100 USD, datos sintéticos) y a probar cinco consultas, como las que podría escribir un modelo. No instalas nada. Guarda el programa como `texto_a_sql.py`:

```
"""Texto a SQL con permisos: solo SELECT, solo las columnas permitidas y sin tocar lo demas (sqlite3, biblioteca estandar)."""
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE reembolsos (id INTEGER PRIMARY KEY, fecha TEXT, monto_usd REAL, motivo TEXT, area TEXT, cliente_id TEXT)")
filas = []
for n in range(1, 313):  # 312 reembolsos en abril de 2027, 41 de ellos de mas de 100 USD (datos sinteticos)
    monto = 120.0 + (n % 7) * 15 if n <= 41 else 20.0 + (n % 9) * 8
    filas.append((n, f"2027-04-{1 + n % 28:02d}", monto, "cobro duplicado", "finanzas" if monto > 100 else "atencion", f"CLI-{100000 + n}"))
filas += [(1000 + n, "2027-03-15", 60.0, "cobro duplicado", "atencion", f"CLI-{200000 + n}") for n in range(25)]
db.executemany("INSERT INTO reembolsos VALUES (?,?,?,?,?,?)", filas)
db.commit()

COLUMNAS_PERMITIDAS = {"id", "fecha", "monto_usd", "motivo", "area"}  # cliente_id queda fuera: es dato personal
FUNCIONES = {"count", "sum", "avg", "min", "max", "date", "strftime"}

def autorizador(accion, a1, a2, base, origen):
    if accion == sqlite3.SQLITE_SELECT:
        return sqlite3.SQLITE_OK
    if accion == sqlite3.SQLITE_READ:  # a1 = tabla, a2 = columna
        return sqlite3.SQLITE_OK if a1 == "reembolsos" and (a2 in COLUMNAS_PERMITIDAS or a2 == "") else sqlite3.SQLITE_DENY
    if accion == sqlite3.SQLITE_FUNCTION:
        return sqlite3.SQLITE_OK if a2 in FUNCIONES else sqlite3.SQLITE_DENY
    return sqlite3.SQLITE_DENY  # INSERT, UPDATE, DELETE, DROP, PRAGMA, ATTACH...

db.execute("PRAGMA query_only = ON")  # segunda barrera: la conexion no escribe
db.set_authorizer(autorizador)

# Lo que escribiria el modelo a partir de la pregunta. Aqui son textos fijos que simulan esa salida.
CONSULTAS = {
    "la pregunta de Oscar": "SELECT count(*) AS total, sum(monto_usd > 100) AS mayores_de_100 FROM reembolsos "
                            "WHERE fecha >= '2027-04-01' AND fecha < '2027-05-01'",
    "pide el cliente": "SELECT cliente_id, monto_usd FROM reembolsos WHERE monto_usd > 100",
    "SELECT *": "SELECT * FROM reembolsos LIMIT 3",
    "borra la tabla": "DROP TABLE reembolsos",
    "dos sentencias": "SELECT count(*) FROM reembolsos; DELETE FROM reembolsos",
}
for nombre, sql in CONSULTAS.items():
    try:
        print(f"{nombre:<22} -> {db.execute(sql).fetchall()}")
    except Exception as e:  # noqa: BLE001
        print(f"{nombre:<22} -> RECHAZADA: {type(e).__name__}: {e}")
```

```
# Windows
python texto_a_sql.py

# macOS y Linux
python3 texto_a_sql.py
```

1. Mira cuál consulta se ejecuta y cuáles se rechazan.
2. Agrega `"cliente_id"` a `COLUMNAS_PERMITIDAS` y vuelve a correrlo.
3. Agrega a `CONSULTAS` la entrada `"actualiza": "UPDATE reembolsos SET monto_usd = 0"` y córrelo; después quita la línea `db.execute("PRAGMA query_only = ON")` y córrelo de nuevo.

**Qué observar:** la consulta de Óscar devuelve `[(312, 41)]`: 312 reembolsos en abril y 41 de más de 100 USD, un 13,1 %. La que pide `cliente_id` y `SELECT *` (que también lo toca) se rechazan porque el autorizador prohíbe leer esa columna: el permiso lo aplica la base, no el modelo. `DROP TABLE` se rechaza por no estar autorizada y las dos sentencias seguidas, porque la biblioteca de SQLite solo ejecuta una por vez. Con `cliente_id` permitido, la consulta sensible pasa: la lista de columnas es la política. El `UPDATE` también lo rechaza el autorizador aun sin `query_only`: son dos barreras independientes, y conviene tener ambas. En PostgreSQL esas barreras son los permisos del rol, las vistas y el RLS, no una función en Python.

Al final, la respuesta a Q-061 junta dos clases de evidencia con citas de distinta naturaleza, como en el capítulo 11. El modelo escribe: «Cambió el tope: de 50 USD (versión 3 [F1], hasta el 31 de enero de 2027) a 100 USD con el motivo registrado, con comprobante para los mayores y nota de crédito para pequeños comercios (versión 4 [F2], desde el 1 de febrero de 2027). En abril de 2027 hubo 312 reembolsos, 41 de más de 100 USD [S1]». Los identificadores `[F1]`, `[F2]` y `[S1]` existen solo en el contexto del modelo; la aplicación los traduce antes de mostrarlos a «POL-FIN-012, versión 3, p. 2», «POL-FIN-012, versión 4, p. 3» y «consulta sobre `v_reembolsos`, abril de 2027, con su hora de ejecución».

## Costo, latencia y nuevos riesgos de cada paso adicional

Cada técnica de este capítulo agrega algo que el RAG simple no tiene. Conviene verlo junto:

|  | RAG simple | Agéntico | GraphRAG | Texto a SQL |
|---|---|---|---|---|
| Llamadas al modelo por consulta | 1 | 3 o más (5 en Q-061) | varias en una pregunta global | 1 o 2 |
| Latencia (tiempos supuestos del laboratorio) | 2.140 ms | 3.740 ms (Q-001), 5.520 ms (Q-061) | depende del número de comunidades | decenas de ms de base más el modelo |
| Costo extra al indexar | solo embeddings, en casa | ninguno | una llamada al modelo por fragmento | ninguno (hay que mantener la vista) |
| Riesgo propio | — | bucles, agencia excesiva, errores que se acumulan | resúmenes con permisos mezclados, entidades mal extraídas | números equivocados, columnas sensibles |

*Diagrama: **Lo que cuestan los pasos extra.** Con los tiempos supuestos del laboratorio, un RAG simple tarda 2.140 ms y cuesta 0,00076 USD; un agente que planifica y evalúa una pregunta simple, 3.740 ms y 0,00152 USD; el agente de Q-061, 5.520 ms y 0,00235 USD. Una línea marca el límite de 3 segundos del criterio de producción.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-diagrama-5))

El criterio de producción del capítulo [16](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html) pide una latencia (*latency*) p95 (el 95 % de las consultas tarda eso o menos) de 3 segundos o menos. Un agente que planifica y evalúa se pasa de ese límite aun en la pregunta más simple, de modo que no puede ser el camino de todas. Por eso el carril agéntico hace las dos cosas: el criterio de 3 segundos queda para el camino simple y el carril tiene **su propio presupuesto de latencia**, avisando a la persona («estoy buscando en tres fuentes»), y además se **ofrece como respuesta asíncrona**: la persona sigue con su trabajo y recibe la respuesta cuando está lista. El capítulo 16 lo recoge en su sección de latencia. El costo es más fácil: si, como supuesto, el 5 % de las 60.000 consultas mensuales fuera de tipo Q-061, serían 3.000 consultas al mes por 0,00235 USD, unos 7,05 USD al mes, frente a los 45,60 USD del camino simple (0,00076 USD por 60.000); si todas pasaran por el agente de pregunta simple, 91,20 USD (0,00152 USD por 60.000). Importa más cómo se reparte que cuánto cuesta.

Los riesgos se acumulan en vez de sumarse. Un agente toma decisiones con consecuencias (buscar en otra fuente, consultar una tabla) y cada decisión puede equivocarse o ser empujada: un documento con una instrucción escondida puede decirle al agente que consulte algo que no debía, y ahí la inyección indirecta (capítulo 15) deja de ser un problema de lo que el modelo *dice* y pasa a ser uno de lo que *hace*. Las defensas son las de siempre, con más rigor: herramientas mínimas, permisos del usuario en cada llamada, topes y una traza (*trace*) completa de cada paso, con la pregunta, la herramienta, los argumentos y el resultado, para poder auditar después (capítulo 16).

> **Laboratorio interactivo: ¿Qué técnica?: para cada pregunta de la empresa, elige RAG simple, agéntico, GraphRAG o SQL y compara con la justificación**
>
> Recorre las siete preguntas y elige la técnica para cada una; la justificación y el costo aparecen al elegir. Intenta primero las dos que parecen más difíciles: Q-061 y la del saldo de Fabián. ¿En cuáles es un error elegir una técnica más potente de la necesaria, y cuánto cuesta ese error?
>
> Ilustrativo: las preguntas son de la empresa ficticia y la «respuesta correcta» es la que defiende el capítulo. Elige una pregunta, escoge la técnica y lee la justificación.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/12-rag-agentico-y-grafos.html#12-lab-2

> **En la práctica.** **Un agente sin topes, en el papel.** En la revisión del diseño, alguien propone habilitar el agente para finanzas sin tope de pasos ni de costo, «para no limitarlo». Rubén Aldana lo prueba con una pregunta ambigua: el agente se queda buscando, reformulando y volviendo a buscar durante varios minutos, y el costo solo se vería en el informe del mes, no en una queja. El equipo adopta la corrección de siempre: un presupuesto de pasos y de tiempo, un evaluador que se abstiene cuando dos reformulaciones no mejoran, y una alerta cuando una consulta supera un costo por pregunta.

> **En la práctica.** **Q-061 en el carril agéntico.** Rubén Aldana arma el carril para finanzas con el bucle de siete pasos, un tope de ocho pasos y la herramienta `finance_sql_read` sobre la vista `v_reembolsos`. Óscar repite su pregunta y recibe las dos mitades con sus citas; compara los números con el informe que tiene en su hoja de cálculo: 312 y 41. Irene Castaño pide que la herramienta solo esté disponible para `grp-finanzas`, que la vista se revise con la delegada de protección de datos y que se agreguen al conjunto dorado tres preguntas de conteo con respuesta conocida. Valeria Quintero decide que el carril agéntico entre en julio, junto con las áreas de técnicos y de finanzas, y no en la salida del 7 de junio: la versión 5 ya cumple los criterios y no hay motivo para sumarle riesgo. El carril tendrá su propio presupuesto de latencia y se ofrecerá también como respuesta asíncrona.

## La práctica recomendada

Una búsqueda resuelve la mayoría de las preguntas, y para las que no, hay tres técnicas con costos y riesgos propios: el agente cuando hay que combinar fuentes, el grafo cuando la pregunta es sobre el conjunto o sobre relaciones, y la consulta a una tabla cuando la respuesta es un número. Ninguna reemplaza a las demás, y cada una pide más disciplina: límites de pasos, permisos en cada llamada, resúmenes con permisos heredados, consultas validadas y trazas completas.

La práctica recomendada: **Agrega pasos solo cuando el conjunto dorado muestre preguntas que una búsqueda no resuelve.**

## Pruébate

### Pruébate

- **¿Por qué una búsqueda por similitud no responde «qué cambió entre la versión 3 y la 4»?**
  Respuesta: Porque trae los fragmentos más parecidos a la pregunta, que serán casi todos de una sola versión. Hay que traer cada versión con su filtro y contrastarlas.
- **¿Qué cuatro pasos tiene el bucle de un RAG agéntico y qué lo detiene?**
  Respuesta: Planificar, buscar, evaluar y responder, repitiendo si no alcanza. Lo detienen la evidencia suficiente o los límites: pasos, reintentos, tiempo y costo, tras los cuales se abstiene.
- **¿Por qué un evaluador laxo es peor que uno estricto?**
  Respuesta: Porque acepta el fragmento más parecido aunque no trate el tema y el agente responde sin respaldo. Un evaluador estricto prefiere abstenerse.
- **¿Qué hereda el resumen de una comunidad en GraphRAG y por qué?**
  Respuesta: La intersección de los permisos de todos los documentos que resume. Si no, quien lee el resumen leería, condensado, lo que no podía leer.
- **¿Qué capa de seguridad de texto a SQL es la más importante y por qué no es el prompt?**
  Respuesta: El rol de solo lectura en la base (con vistas, permisos y topes), porque aplica aunque el modelo escriba cualquier cosa. Un prompt es una petición, no una barrera.
- **Si el 5 % de 60.000 consultas mensuales fuera de tipo Q-061 a 0,00235 USD, ¿cuánto sería al mes?**
  Respuesta: 3.000 consultas por 0,00235 son 7,05 USD al mes: mucho menos que los 91,20 USD de mandar todas por un agente de pregunta simple.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón ReAct y en qué se diferencia de planificar todos los pasos antes de empezar?
   Pista: busca «ReAct reasoning and acting language models».
2. ¿Cómo funciona un algoritmo de detección de comunidades por modularidad, como el de Leiden?
   Pista: busca «Leiden algorithm community detection modularity».
3. ¿Qué es un plan de ejecución (`EXPLAIN`) en una base de datos y cómo puede servir para rechazar una consulta costosa antes de correrla?
   Pista: busca «PostgreSQL EXPLAIN query plan cost estimate».
4. ¿Qué es la seguridad por filas (*row-level security*) de PostgreSQL y cómo se escribe una política?
   Pista: busca «PostgreSQL CREATE POLICY».
5. ¿Qué diferencia hay entre un grafo de propiedades y un grafo de triples (RDF), y qué lenguajes de consulta usa cada uno (Cypher, SPARQL)?
   Pista: busca «property graph vs RDF Cypher SPARQL».

## Para saber más

### Para saber más

- [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130) · Edge y otros, 2024, el artículo de GraphRAG, en inglés
- [Documentación de GraphRAG](https://microsoft.github.io/graphrag/) · cómo se indexa y se consulta, en inglés
- [Agentic retrieval en Azure AI Search](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview) · un ejemplo público de recuperación agéntica como servicio, en inglés
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) · Yao y otros, 2022, en inglés
- [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) · el riesgo de dar demasiadas herramientas a un agente, en inglés
