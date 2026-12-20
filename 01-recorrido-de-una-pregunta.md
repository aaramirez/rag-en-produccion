---
titulo: "El recorrido de una pregunta: del prototipo de una tarde al sistema en producción"
curso: "RAG en producción"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El recorrido de una pregunta: del prototipo de una tarde al sistema en producción

*Un prototipo de generación aumentada por recuperación (RAG) se arma en una tarde y funciona en la demostración. Llevarlo a producción es otra cosa: tiene dos tuberías, cada pieza falla a su manera y los datos, los permisos y las instrucciones viajan juntos. Este capítulo sigue una sola pregunta de punta a punta y deja el mapa del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html.

*Una nota antes de empezar. Hoy es diciembre de 2026. La historia de este curso ocurre entre marzo y junio de 2027: es ficción, igual que la empresa, las personas y todas las cifras, que son sintéticas. Los productos que se nombran son ejemplos públicos del mercado a diciembre de 2026, no recomendaciones.*

**Lunes 1 de marzo de 2027.** Adrián Cuéllar, desarrollador de backend de la empresa de servicios ficticia, termina antes de las cinco el prototipo que prometió esa mañana. Copió a mano 30 PDF de los manuales de atención y de las políticas de finanzas, los partió en trozos, los convirtió en vectores y escribió cincuenta líneas de Python. Celia Bastidas, supervisora del centro de atención, lo prueba con la pregunta que más le hacen sus agentes: «¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?». El asistente responde con aplomo: **50 USD**, y cita la política de reembolsos. Celia sabe que desde febrero el tope es de 100 USD. Rubén Aldana, ingeniero de plataforma, recibe esa tarde el encargo de llevar el prototipo a producción. Este curso es lo que Rubén hace en los cien días siguientes.

## El prototipo de una tarde y las diez cosas que no hace

> **Imagínalo así.** Un prototipo de RAG es un puesto de limonada: con una jarra, un cartel y un buen día vende. Una fábrica de bebidas necesita proveedores, control de calidad, etiquetas con fecha, refrigeración y que alguien responda si una botella enferma a un cliente. La receta es la misma; lo que cambia es todo lo que rodea a la receta.

La **generación aumentada por recuperación** (*retrieval-augmented generation*, RAG) combina un modelo de lenguaje con una búsqueda en documentos propios: ante cada pregunta se recuperan los fragmentos más útiles y se le entregan al modelo para que redacte con ellos. El término viene de Lewis y otros (2020), «Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks» ([arXiv 2005.11401](https://arxiv.org/abs/2005.11401), NeurIPS 2020). Qué es un RAG y su recorrido en un capítulo está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html); aquí no se repite. Este curso empieza donde ese termina: cuando el prototipo funciona y hay que decidir qué falta.

El prototipo de Adrián hace lo mínimo: parte cada documento en **fragmentos** (*chunks*) de 1.000 caracteres, calcula un **embedding** (un vector de números que representa el significado del texto; el detalle está en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/02-embeddings.html)) por fragmento, los guarda en memoria y, ante una pregunta, toma los 3 más parecidos y se los pasa a `enterprise-fast`, el alias de la puerta de modelos para tareas simples. Con esos tres pasos la demostración sale bien. Lo que **no** hace es lo que separa un juguete de un servicio:

*Diagrama: **El prototipo de una tarde y lo que no hace.** Diez capacidades que el prototipo no tiene, cada una con el capítulo del curso que la resuelve. Todas están en trazo cálido porque, si faltan, no avisan: el asistente responde igual de fluido, y se equivoca sin que se note.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-2))

1. **Leer escaneos.** Un PDF que es una foto de una hoja sale vacío.
2. **Conservar tablas.** La tabla de cargos por reconexión se convierte en una línea de palabras.
3. **Partir por sentido.** Un corte cada 1.000 caracteres parte frases y tablas por la mitad.
4. **Saber qué versión rige.** Dos versiones de la misma política compiten por ser la respuesta.
5. **Aplicar permisos.** Cualquiera que pregunte recibe cualquier fragmento.
6. **Encontrar códigos exactos.** Un código de error o un número de factura se parece a todos los demás.
7. **Reordenar.** El orden de la primera búsqueda es el orden final.
8. **Citar y abstenerse.** No comprueba que la cita respalde la respuesta ni sabe decir «no lo encontré».
9. **Aplicar cambios y borrados.** Si un documento cambia o una persona pide que la borren, el índice no se entera.
10. **Medir y registrar.** Nadie sabe si va mejor o peor que ayer, ni qué se preguntó.

Ese es el mapa del curso. El capítulo 3 empieza por la medición porque sin ella cada mejora es una opinión; los capítulos 4 a 8 arreglan la indexación; del 9 al 12, la consulta; del 13 al 15, los permisos, los datos personales y los ataques, y el 16 lo opera.

### Práctica (en la terminal): Arma el prototipo de una tarde y reproduce el «50 USD»

Vas a construir, en un solo archivo, el prototipo de Adrián con un minicorpus sintético: seis documentos, entre ellos las **dos versiones** de la política de reembolsos. En lugar de una API (*application programming interface*, interfaz de programación) de embeddings usa vectores TF-IDF (*term frequency–inverse document frequency*) de scikit-learn, que cuentan palabras y pesan más las raras, que corren en tu computadora sin claves; hace el papel de «buscar los más parecidos». El «modelo» es una regla fija que toma la cifra del primer fragmento: simula lo que hace un modelo cuando confía en lo que le dieron. Crea una carpeta y prepara el entorno:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install scikit-learn

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install scikit-learn
```

1. Guarda este programa como `prototipo.py`:

```
"""Prototipo de una tarde (sintetico): particion fija, vectores TF-IDF en memoria, los 3 mas parecidos."""
import re
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

TAM = 1000   # caracteres por fragmento, sin solapamiento
K = 3        # fragmentos que se le pasan al modelo

RELLENO = (
    "Para cada caso, el agente registra el motivo en el ticket y adjunta el comprobante del cobro. "
    "El supervisor revisa semanalmente los casos cerrados y devuelve los incompletos al agente. "
)

DOCUMENTOS = [
    # (id, version, vigencia, texto)
    ("POL-FIN-012", 3, "2026-01-15 a 2027-01-31",
     "Politica de reembolsos. Version 3. Un reembolso es la devolucion de dinero a un cliente. "
     "Cuando un cliente reclama un reembolso por cobro duplicado, el centro de atencion revisa el cobro, "
     "el cobro duplicado y el reembolso del cobro duplicado en la factura. "
     + RELLENO * 4 +
     "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 50 USD; "
     "los mayores los aprueba finanzas. Para aprobar un reembolso sin autorizacion de finanzas, "
     "el monto del reembolso no puede pasar del limite de la politica. " + RELLENO * 2),
    ("POL-FIN-012", 4, "desde 2027-02-01",
     "Politica de reembolsos. Version 4. "
     "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado; "
     "los mayores los aprueba finanzas con el comprobante del cobro. "
     "Para pequenos comercios, el reembolso se hace como nota de credito en la factura siguiente, con el mismo tope. "
     + RELLENO * 3),
    ("POL-FIN-013", 1, "vigente",
     "Reembolsos mayores. Los reembolsos de mas de 100 USD requieren aprobacion de finanzas, "
     "el comprobante y, por encima de 1.000 USD, la firma de la jefatura de finanzas. " + RELLENO * 3),
    ("POL-FIN-020", 1, "vigente",
     "Cargos por reconexion. Hogar basico 5 USD, Hogar plus 5 USD, Comercio 12 USD. "
     "El plazo de reconexion es de 24 h despues del pago. " + RELLENO * 2),
    ("MAN-AT-021", 1, "vigente",
     "Guia de atencion de reclamos. Ante un reclamo, abre un ticket, saluda a la persona y explica los plazos. " + RELLENO * 3),
    ("MAN-TEC-044", 1, "vigente",
     "Codigos de error del equipo del cliente. E-214: sin sincronia con la red; revisar el cable de entrada "
     "y reiniciar el equipo. Si persiste, abrir una orden de trabajo. " + RELLENO * 2),
]

def partir(texto, tam=TAM):
    return [texto[i:i + tam] for i in range(0, len(texto), tam)]

fragmentos = []
for doc, version, vigencia, texto in DOCUMENTOS:
    for n, trozo in enumerate(partir(texto), start=1):
        fragmentos.append({"doc": doc, "version": version, "vigencia": vigencia, "n": n, "texto": trozo})

vectorizador = TfidfVectorizer(lowercase=True)
matriz = vectorizador.fit_transform([f["texto"] for f in fragmentos])
print(f"Indexados {len(fragmentos)} fragmentos de {len(DOCUMENTOS)} documentos (tamano {TAM} caracteres)")

def buscar(pregunta, k=K, solo_vigentes=False):
    puntajes = cosine_similarity(vectorizador.transform([pregunta]), matriz)[0]
    orden = sorted(range(len(fragmentos)), key=lambda i: -puntajes[i])
    if solo_vigentes:
        orden = [i for i in orden if fragmentos[i]["version"] != 3]  # metadato: la v3 ya no rige
    return [(puntajes[i], fragmentos[i]) for i in orden[:k]]

def responder(pregunta, recuperados):
    """Regla fija que simula al modelo: toma el monto del primer fragmento que lo trae."""
    for _, f in recuperados:
        m = re.search(r"hasta (\d+) USD", f["texto"])
        if m:
            return f"{m.group(1)} USD (fuente: {f['doc']} v{f['version']})"
    return "No lo encontre"

Q001 = "¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?"
for titulo, filtro in (("Prototipo (sin filtro de version)", False), ("Con el metadato de vigencia", True)):
    print(f"\n== {titulo}")
    recuperados = buscar(Q001, solo_vigentes=filtro)
    for puntaje, f in recuperados:
        print(f"  {puntaje:.3f}  {f['doc']} v{f['version']} fragmento {f['n']}")
    print("  Respuesta:", responder(Q001, recuperados))
```

2. Córrelo:

```
# Windows
python prototipo.py

# macOS y Linux
python3 prototipo.py
```

3. Cambia `TAM = 1000` a `400` y a `3000` y vuelve a correrlo; mira cuántos fragmentos se indexan y qué fragmento queda primero.
4. Deja `TAM = 1000` y, en la última línea del bucle, pasa `False` en lugar de `filtro` (`buscar(Q001, solo_vigentes=False)`): las dos secciones de la salida dan ahora 50 USD, porque ya no se descarta la versión vieja.

**Qué observar:** con el programa tal como está, el prototipo indexa 7 fragmentos y devuelve primero dos fragmentos de la versión 3 (puntajes 0,355 y 0,184) y recién tercero el de la versión 4 (0,111): la versión vieja, más larga y con más veces las palabras «reembolso» y «cobro duplicado», se parece más a la pregunta. La regla responde **50 USD** y cita la versión 3. Con el metadato de vigencia (descartar la versión que ya no rige), el primero es la versión 4 (0,111) y la respuesta es **100 USD**. Dos cosas: el error no estuvo en el «modelo» sino en lo que se le dio, y el arreglo no fue un modelo mejor sino un dato que el prototipo no tenía. Los puntajes dependen del texto del minicorpus; con una API de embeddings real serían otros, pero la causa se repite. Con `TAM = 400` se indexan 15 fragmentos y el primero sigue siendo de la versión 3 (fragmento 3, puntaje 0,511); con `TAM = 3000` quedan 6 fragmentos, uno por documento, y el primero es otra vez la versión 3 (0,272). En los dos casos la regla responde **50 USD**: cambiar el tamaño del fragmento mueve los puntajes, pero no arregla un problema de versiones, que es de metadatos y no de partición.

## La tubería de indexación: documentos, partición, embeddings e índice

Un RAG son dos programas que comparten una base. El primero, la **tubería de indexación** (*indexing pipeline*), corre cuando los documentos cambian y deja listo el terreno. El segundo, la **tubería de consulta** (*query pipeline*), corre en cada pregunta y usa lo que dejó el primero. Que sean dos tiene una consecuencia práctica: se pueden fallar, medir, escalar y reemplazar por separado.

*Diagrama: **Las dos tuberías de un RAG.** Arriba, la indexación, que corre cuando cambian los documentos: fuentes, extracción, partición, embeddings e índice. Abajo, la consulta, que corre en cada pregunta: la pregunta con la identidad de quien la hace, la recuperación con filtro de permisos, el reordenamiento, el armado del contexto y la respuesta con citas. Se encuentran en el índice. Al pie, lo que cubre las dos: la medición y la protección.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-1))

Cada etapa de la indexación decide algo que después no se puede recuperar:

- **Documentos y fuentes.** Qué entra. Cada fuente tiene un dueño, una clasificación y una lista de quién puede verla. Lo que no entra no se puede filtrar mal ni hay que borrarlo después. Lo `restringido` (por ejemplo, las evaluaciones de desempeño) no entra al índice.
- **Extracción.** El texto, los encabezados y las tablas que salen de un PDF, un Word o un escaneo. Un **extractor** o **parser** (*parser*) que pierde una tabla la pierde para siempre; un escaneo exige **reconocimiento óptico de caracteres** (*optical character recognition*, OCR). Es el capítulo 4.
- **Partición.** Cómo se cortan los textos en fragmentos y con cuánto **solapamiento** (*overlap*). El fragmento ideal se encuentra solo y se entiende solo. Es el capítulo 5.
- **Embeddings.** El modelo que convierte cada fragmento en un vector. Si se cambia el modelo, hay que **reindexar** (*reindex*) todo. Es el capítulo 6.
- **Índice.** La **base vectorial** (*vector database*, *vector store*) o el índice dentro de una base que ya tienes guarda los vectores, el texto y los **metadatos** (*metadata*: fuente, dueño, fecha, versión, clasificación, permisos). Es el capítulo 7; mantenerlo vivo, el 8.

La tubería de indexación tiene una propiedad incómoda: sus errores son silenciosos. Un fragmento mal cortado no lanza una excepción; solo no aparece cuando alguien lo necesita.

## La tubería de consulta: pregunta, recuperación, reordenamiento, contexto y respuesta

La consulta recorre cinco etapas en menos de tres segundos (el criterio del capítulo 16 es una **latencia** (*latency*, el tiempo entre la pregunta y la respuesta) p95 de 3 s; p95 es el tiempo que el 95 % de las consultas no supera):

1. **La pregunta, con su dueño.** La pregunta llega con la identidad de quien la hace y sus grupos, tomados del token de la plataforma. Aquí puede **reescribirse** («¿y para los comercios?» no se entiende sin la pregunta anterior): capítulo 10. La identidad no se reescribe nunca.
2. **Recuperación.** Hay dos maneras de buscar. La **búsqueda léxica** o por palabras (*keyword*, *lexical search*) compara términos: encuentra «E-214» exacto. La **búsqueda vectorial** o semántica (*vector*, *semantic search*) compara significados: encuentra «devolver plata» al buscar «reembolso». La **búsqueda híbrida** (*hybrid search*) hace las dos y fusiona las listas. El permiso y la vigencia son parte de la consulta, no un paso posterior. Es el capítulo 9 (y el 13 para los permisos).
3. **Reordenamiento.** Un **reordenador** (*reranker*) relee los candidatos junto con la pregunta y deja unos pocos: recuperar 50, entregar 5. Capítulo 9.
4. **Contexto.** Los fragmentos que llegan al modelo se ordenan, se quitan los duplicados y se marcan con su fuente, página y versión. Capítulo 11.
5. **Respuesta.** El modelo redacta solo con lo recibido, cita, y si la evidencia no alcanza, se **abstiene** (*abstention*): dice «no lo encontré». Después se comprueba que la cita respalde la respuesta.

> **Laboratorio interactivo: Sigue una pregunta: recorre la tubería paso a paso y mira qué se guarda, qué se busca y qué llega al modelo**
>
> Empieza con la consulta de Celia y el prototipo (v0): avanza con el deslizador o con los botones y mira qué hace cada paso, cuáles no existen (en trazo cálido) y qué llega al modelo. Cambia a «Producción» y compara. Después cambia a la tubería de indexación y mira qué se guarda en cada paso: ¿en qué paso se decide que la versión 3 ya no debe aparecer?
>
> Ilustrativo: los pasos y las cifras son los del ejemplo del curso (sintético). Las tres puntuaciones del prototipo salen de la práctica de este capítulo.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-lab-1

Hay algo que el recorrido hace evidente: **las dos tuberías no se parecen en cuándo corren, pero se parecen en que cada decisión de la primera condiciona a la segunda.** Si el índice no sabe la vigencia de un fragmento, ningún reordenador ni ningún modelo la va a inventar.

## Dónde falla un RAG: no encuentra, encuentra lo que no debe o responde lo que no dice el documento

Cuando un RAG se equivoca, la respuesta equivocada rara vez delata la pieza que falló. Conviene clasificar las fallas en tres familias, porque cada una se mide con un instrumento distinto:

*Diagrama: **Tres familias de falla.** «No encuentra»: la respuesta está en los documentos pero no llega al modelo (extracción, partición o búsqueda). «Encuentra lo que no debe»: llega algo que la persona no podía ver o que ya no rige (permisos, metadatos, duplicados). «Responde lo que no dice»: el modelo inventa, mezcla o obedece una instrucción escondida (contexto o generación). Debajo de cada columna, el instrumento que la detecta.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-3))

- **No encuentra** se mide con la **exhaustividad** (*recall*): de las preguntas con respuesta en los documentos, cuántas traen el fragmento correcto entre los primeros 5. El prototipo de este curso (versión v0) llega a 0,58 sobre las 100 preguntas con respuesta del conjunto dorado: de cada 100 preguntas, 42 no traen el fragmento correcto. Esa cifra, y la de las demás versiones, es sintética y se construye en el capítulo 3.
- **Encuentra lo que no debe** se mide con preguntas de permisos cruzados: el prototipo deja pasar 7 de 20, y es un fallo de seguridad, no de calidad.
- **Responde lo que no dice** se mide con la **fidelidad** (*faithfulness*, qué parte de la respuesta respalda la evidencia) y con la abstención: ante 20 preguntas sin respuesta en los documentos, el prototipo se abstiene correctamente solo 8 veces (40 %).

La tabla de resultados completa, versión por versión, está en el capítulo 3. Lo importante aquí es el método: **no se arregla lo que no se sabe que falló, y no se sabe qué falló sin saber en qué pieza**. Un modelo más grande no arregla un fragmento que no se recuperó.

> **Laboratorio interactivo: Encuentra la falla: para cada respuesta equivocada, marca la pieza que falló**
>
> Hay ocho respuestas equivocadas, todas con el mismo asistente. Elige un caso, marca qué pieza falló (extracción, partición, metadatos y versiones, búsqueda, permisos, contexto o generación) y compara con la explicación. ¿Hay algún caso en que dos piezas parezcan explicar el error? ¿Qué dato extra te haría decidir?
>
> Haz clic (o Tab y Enter) sobre la pieza que crees que falló.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-lab-2

## RAG, contexto largo, búsqueda clásica o ajuste del modelo (*fine-tuning*): cuándo cada uno

Un RAG no es la única manera de que un modelo use los documentos de la empresa, ni siempre la mejor. Antes de construir dos tuberías conviene preguntarse si hacen falta.

*Diagrama: **Cuatro enfoques.** RAG: los documentos cambian, hay que citar y cada persona ve lo suyo. Contexto largo: pocos documentos estables que caben enteros en la petición. Búsqueda clásica: la persona solo necesita encontrar y leer el documento. Ajuste del modelo: cambiar estilo, formato o una tarea que se repite, no cargar datos que cambian. Cada tarjeta dice lo que cuesta.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-4))

**Contexto largo** (*long context*): meter los documentos enteros en la petición. Con los 1.200 documentos de la empresa ficticia (unas 42.000 páginas, a unos 500 tokens por página, una estimación) serían unos 21 millones de tokens por pregunta: con `enterprise-fast` (0,20 USD por millón de tokens de entrada) costaría unos 4,20 USD de entrada **cada vez**, frente a unos 0,00076 USD de una consulta RAG (la cuenta está en el capítulo 16). Y no hay permisos: todo lo que entra, entra para todos. Sirve para un conjunto pequeño, estable y de un solo dueño: un contrato que se analiza una vez.

**Búsqueda clásica** (*classic search*): un buscador de palabras (el texto completo de una base, por ejemplo) que devuelve documentos, no respuestas. Si la persona quiere abrir la política y leerla, es más barato, más simple y no inventa nada. Es también la mitad de la búsqueda híbrida: no se descarta, se combina.

**Ajuste del modelo** (*fine-tuning*): entrenar el modelo con ejemplos propios. Sirve para cambiar un estilo o un formato y para tareas repetitivas. No sirve para cargarle conocimiento que cambia cada semana: no cita la fuente, no se puede borrar un dato de un modelo ya entrenado y no distingue qué ve cada usuario. Cómo y cuándo ajustar está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/14-ajustar-un-modelo.html).

La regla práctica: **RAG cuando la respuesta está en documentos que cambian, hay que citar la fuente y cada persona debe ver lo suyo**; las otras tres, cuando se cumple su condición. Y se combinan: dentro de un RAG hay una búsqueda clásica, y el modelo que genera puede venir ajustado.

## Seguridad y privacidad desde el diseño: los datos, los permisos y las instrucciones viajan por la misma tubería

Un RAG pone en un solo lugar cosas que antes estaban separadas: los documentos de todas las áreas, los datos de los clientes y un modelo que lee texto y lo obedece. Tres cosas viajan por la misma tubería y cada una abre un riesgo propio:

*Diagrama: **Datos, permisos e instrucciones por la misma tubería.** Siete etapas: documento, fragmento, vector, consulta, contexto, respuesta y registro. Una fila por cada cosa que viaja: los datos personales dejan una copia en cada etapa; los permisos nacen con el documento y deben conservarse hasta el contexto; las instrucciones entran por el contenido del documento y llegan hasta el modelo. Abajo, qué cambia en el diseño y qué no se le confía a un documento.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-5))

- **Los datos.** Un dato personal no vive solo en el documento: queda en el fragmento, en el vector, en la consulta, en la respuesta, en los registros y, si hay, en la caché. Para borrarlo hay que borrar en todas esas copias (capítulos 8 y 14). La **inversión de embeddings** (*embedding inversion*, por ejemplo Vec2Text, Morris y otros, 2023, [arXiv 2310.06816](https://arxiv.org/abs/2310.06816)) muestra que un vector puede revelar parte del texto original, así que un vector se protege como el texto.
- **Los permisos.** Cada fragmento nace con una **lista de control de acceso** (*access control list*, ACL) copiada de su fuente, y el filtro va dentro de la búsqueda: la **recuperación autorizada** (*permission-aware retrieval*) del capítulo 13. Después de que un fragmento llega al modelo, ya no se puede retirar.
- **Las instrucciones.** Un documento puede traer texto escrito para el modelo y no para las personas: la **inyección indirecta de instrucciones** (*indirect prompt injection*), el **envenenamiento** (*poisoning*) del índice con documentos plantados. Todo lo recuperado es dato, nunca instrucción (capítulo 15).

Las guías públicas lo nombran así: la inyección de instrucciones es [LLM01 del Top 10 de OWASP (*Open Worldwide Application Security Project*) para aplicaciones con modelos de lenguaje](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) y las «debilidades de vectores y embeddings» (control de acceso mal alineado, fuga entre inquilinos, envenenamiento de datos, inversión de embeddings) son [LLM08:2025](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/). La razón de decirlo en el capítulo 1 es de método: la seguridad de un RAG **no se agrega al final**; cambia dónde se aplica el filtro, qué se guarda y qué se registra, y ya no se puede cambiar sin reindexar.

> **Un caso real.** Un operador de fibra hasta el hogar (*fiber to the home*, FTTH) de la región armó un asistente interno sobre las carpetas compartidas del área comercial. Funcionó bien en la demostración y a la tercera semana una persona de ventas recibió, citado, un margen de negociación que solo la gerencia debía ver. El índice se había construido con una cuenta que leía todo y no copió los permisos de cada archivo. No hubo ataque: el diseño nunca tuvo un lugar donde preguntar quién puede ver qué. Reconstruyeron el índice con permisos por documento y agregaron una prueba nocturna con dos usuarios de ensayo.

## La base de conocimiento de la empresa ficticia y sus primeras preguntas

La empresa de servicios ficticia (800 empleados, 150.000 clientes, un centro de atención con 90 agentes y 120 técnicos) es la misma de [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html), que explica la base de conocimiento como pieza de una plataforma interna de IA. Este curso lleva esa pieza a producción.

*Diagrama: **La base de conocimiento.** Cuatro fuentes con su dueño y los grupos que las ven alimentan el índice `knowledge-main`: 1.200 documentos, unas 42.000 páginas y, con la partición final del curso, 52.000 fragmentos. Lo restringido no entra. A la derecha, la configuración con que arrancó el piloto de la plataforma, la que este curso va a mejorar.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/01-recorrido-de-una-pregunta.html#01-diagrama-6))

| Fuente | Dueño | Documentos | Clasificación | La ven |
|---|---|---|---|---|
| `kb-manuales-atencion` | `cbastidas` | 420 | interno | `grp-atencion` |
| `kb-manuales-tecnicos` (incluye la wiki, editable por todos los técnicos) | `gtoledo` | 380 | interno | `grp-tecnicos`, `grp-atencion` |
| `kb-politicas-finanzas` | `olizarazo` | 150 | interno y confidencial | `grp-finanzas`; lo interno, también `grp-atencion` |
| `kb-arquitectura` | `raldana` | 250 | interno | `grp-ai-piloto` |

El piloto de la plataforma partió con esta configuración, y es la que el curso va a mejorar pieza por pieza:

```
index: knowledge-main
chunking: {max_words: 300, overlap_words: 40}
acl_sync: every_15_minutes
pii_scan: required
```

Las preguntas que recorren el curso salen de lo que de verdad pregunta la gente:

- **Q-001** (Celia): «¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?». La respuesta correcta es **100 USD** (`POL-FIN-012`, versión 4, vigente desde el 1 de febrero de 2027). Es la pregunta del prototipo.
- **Q-014** (Germán Toledo, jefe de técnicos): «¿Qué significa el error E-214?». Un código exacto: la búsqueda solo vectorial falla (capítulo 9).
- **Q-027:** «¿Cuánto cuesta reconectar a un comercio?». 12 USD, en una tabla (capítulo 4).
- **Q-061** (Óscar Lizarazo, de finanzas): una comparación entre dos versiones y una cuenta de reembolsos (capítulo 12).
- Y una pregunta que **no** se responde con documentos: «¿cuál es el saldo de la cuenta de un cliente?» se consulta al sistema con permisos (capítulo 11).

Para saber si el RAG mejora hace falta un **conjunto dorado** (*golden set*): las preguntas reales con su respuesta esperada y el fragmento que debe aparecer. El del curso es de 150 preguntas y se arma el viernes 19 de marzo (capítulo 3). En el camino, las versiones de la tubería suben la exhaustividad de 0,58 a 0,87 y la fidelidad de 0,71 a 0,93, y eso es lo que decide si se puede abrir a los 90 agentes del centro de atención el lunes 7 de junio.

> **En la práctica.** **El encargo de Rubén.** Esa misma tarde del lunes 1 de marzo, Rubén Aldana escribe tres líneas en el tablero del proyecto. Primera: Q-001 devuelve la cifra de la versión vieja; antes de tocar nada, hay que poder medirlo. Segunda: quién puede ver qué lo decide el dueño de cada fuente, no el índice. Tercera: antes de elegir herramientas, escribir los requisitos que las filtran. Valeria Quintero, la dueña de la plataforma, responde con una sola condición: que el viernes 12 haya una decisión por escrito. Es el capítulo 2.

## La práctica recomendada

La práctica recomendada: **Un RAG no es un modelo con documentos: son dos tuberías, y cada pieza tiene su forma de fallar.**

Por eso el curso avanza por piezas y por eso cada mejora se justifica con una medición: el prototipo de una tarde ya tiene todas las piezas, pero ninguna está hecha para fallar a la vista.

## Pruébate

### Pruébate

- **¿Cuáles son las dos tuberías de un RAG y cuándo corre cada una?**
  Respuesta: La de indexación (documentos, extracción, partición, embeddings e índice) corre cuando cambian los documentos; la de consulta (pregunta, recuperación, reordenamiento, contexto y respuesta) corre en cada pregunta. Se encuentran en el índice.
- **En el prototipo del capítulo, ¿por qué la respuesta fue «50 USD» si el modelo no se equivocó?**
  Respuesta: Porque lo que se le entregó eran dos versiones de la política y la vieja, más larga y con más veces las palabras de la pregunta, quedó primero. Faltaban metadatos de versión y vigencia: es un error de indexación y de recuperación, no del modelo.
- **Un RAG no encuentra el código E-214 aunque el manual lo explica. ¿En qué familia de fallas está y qué pieza se sospecha?**
  Respuesta: En «no encuentra»; la pieza es la búsqueda (solo vectores). La búsqueda por palabras encuentra el código exacto y se combina con la vectorial.
- **¿Por qué el contexto largo no reemplaza a un RAG con 42.000 páginas?**
  Respuesta: Por tamaño y costo (unos 21 millones de tokens por pregunta, unos 4,20 USD de entrada con el alias barato, cada vez) y porque no hay permisos ni citas por fragmento.
- **¿Por qué no se usa el ajuste del modelo para que «sepa» las políticas?**
  Respuesta: Porque las políticas cambian, el modelo ajustado no cita la fuente, no se le puede borrar un dato y no distingue qué ve cada usuario.
- **¿Por qué el filtro de permisos va dentro de la búsqueda y no después de la respuesta?**
  Respuesta: Porque lo que llega al modelo ya no se puede retirar, y filtrar después de elegir los mejores puede dejar a la persona con menos fragmentos de los que existían para ella.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ventana de contexto de un modelo de lenguaje y qué determina cuántos tokens admite?
   Pista: busca «context window tokens».
2. ¿Cómo convierte un modelo un texto en tokens y por qué «reembolso» y «cobro duplicado» no cuestan lo mismo?
   Pista: busca «tokenization byte pair encoding».
3. ¿Qué hace un modelo de embeddings con una frase en español y en qué se diferencia de un modelo que genera texto?
   Pista: busca «embedding model vs generative model».
4. ¿Cuánto cuesta buscar entre N vectores comparando la pregunta con todos y por qué, a escala, se usan índices aproximados?
   Pista: busca «exact vs approximate nearest neighbor search».
5. ¿Qué es la similitud del coseno entre dos vectores y qué mide?
   Pista: busca «cosine similarity vectors».

## Para saber más

### Para saber más

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) · el artículo de Lewis y otros (2020) que dio nombre al RAG, en inglés
- [Aplicaciones con IA: RAG](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html) · qué es un RAG y su recorrido en un capítulo
- [Plataforma agéntica empresarial: conocimiento y memoria](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html) · la base de conocimiento como pieza de la plataforma, con permisos
- [OWASP: LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) · riesgos propios de los vectores y los embeddings, en inglés
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) · cómo los modelos usan peor lo que queda en el medio de un contexto largo, en inglés
