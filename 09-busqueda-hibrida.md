---
titulo: "Búsqueda híbrida, fusión y reordenamiento"
curso: "RAG en producción"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Búsqueda híbrida, fusión y reordenamiento

*El miércoles 28 de abril de 2027 Germán Toledo le pregunta al piloto qué significa el error E-214 y recibe, con mucha seguridad, la explicación de otro código. Los vectores entienden de qué se habla y se confunden con lo exacto; las palabras hacen lo contrario. Este capítulo junta las dos búsquedas, las fusiona sin discutir escalas y deja que un reordenador lea los 50 candidatos y elija los 5 que llegan al modelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html.

## Lo que los vectores no encuentran: códigos de error, números de factura y siglas

Miércoles 28 de abril de 2027. La tubería de indexación ya extrae con estructura y parte por encabezados (la v1 de los capítulos 4 y 5). Su **exhaustividad@5** (*recall@5*, la fracción de preguntas cuyo fragmento correcto queda entre los 5 primeros) es de 0,66 en las 100 preguntas con respuesta del **conjunto dorado** (*golden set*, las preguntas con respuesta conocida del capítulo 3), el `conjunto-dorado-v1`. Germán Toledo, jefe de técnicos, prueba el piloto con la pregunta Q-014 del conjunto: «¿Qué significa el error E-214?». La respuesta es fluida y falsa: explica que hay que restablecer la contraseña de la red inalámbrica, que es lo que significa **E-205**. Los dos códigos están en el mismo documento, `MAN-TEC-044`, uno al lado del otro, y la búsqueda trajo el equivocado.

> **Imagínalo así.** Un bibliotecario que atiende por el sentido de lo que le piden encuentra «el libro sobre cómo devolver dinero» aunque no se llame así, pero si le pides «el expediente 214» te trae el 205: para él, los dos son «un expediente». Otro, que solo mira etiquetas, te trae el 214 exacto y se queda sin palabras cuando preguntas «¿cómo le devuelvo la plata a un cliente?». Necesitas a los dos en el mismo mostrador.

La **búsqueda vectorial** o **semántica** (*vector search*, *semantic search*) convierte la pregunta y cada **fragmento** (*chunk*) en un **embedding**, una lista de números, y devuelve los más cercanos. Es buena para el sentido y mala para lo exacto, por una razón de diseño: el modelo de embeddings comprime el texto en unos cientos de dimensiones y reparte esas dimensiones entre los temas que vio al entrenarse. «E-214», «E-205» y «E-241» son, para él, casi el mismo objeto: un código de error de un equipo. Lo que los distingue es un dígito, y un dígito pesa poco en el vector. Lo mismo pasa con tres familias de textos de la empresa ficticia:

- **Códigos y números de serie**: `E-214`, `MAN-TEC-044`, el número de serie de un equipo.
- **Identificadores**: un número de factura como `FAC-2027-004512` o de cliente como `CLI-104233`. El vector sabe que hay una «factura», no cuál.
- **Siglas**: «NC» (nota de crédito) se parece, para el modelo, a cualquier otra sigla de dos letras que haya visto, y en un manual técnico «NC» podría ser otra cosa.

La **búsqueda léxica** o **por palabras** (*lexical search*, *keyword search*) tiene los defectos contrarios: encuentra el código exacto y no sabe que «devolver la plata» y «reembolso» son lo mismo. De ahí la **búsqueda híbrida** (*hybrid search*): correr las dos y fusionar las listas, con la **fusión por rango recíproco** (*Reciprocal Rank Fusion*, RRF), que se explica más abajo. Combinar métodos de búsqueda es una idea anterior a los vectores, y la mezcla de palabras y vectores es hoy un punto de partida habitual en los sistemas de generación aumentada por recuperación (*retrieval-augmented generation*, RAG), como muestran las herramientas del mercado que se citan más adelante.

*Diagrama: **La misma pregunta, dos maneras de mirar.** A la izquierda, el espacio de vectores: los códigos E-205, E-241 y E-214 caen juntos, y la pregunta cae cerca del grupo, de modo que el orden entre ellos es casi una moneda. A la derecha, el índice de palabras de BM25 (la búsqueda por palabras de la sección siguiente): «e-214» aparece en un solo fragmento y lo devuelve primero. El mapa es esquemático, no una proyección real.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-diagrama-1))

No es una rareza de un código en particular. Lo primero que hace Rubén Aldana es lo que enseña el capítulo 3: apartar del conjunto dorado las preguntas que traen un código, una sigla o un número de factura, y mirar sus fallas por separado, porque en el promedio de las 100 preguntas se diluyen. Esa lectura de las fallas, y no una moda, es lo que justifica el trabajo del capítulo.

> **Laboratorio interactivo: Híbrida contra vectorial: prueba preguntas con códigos y con conceptos y mira qué encuentra cada método y la fusión**
>
> Empieza con Q-014 y cambia entre «solo palabras», «solo vectores» e «híbrida con RRF»: mira en qué lugar queda el fragmento correcto (resaltado en verde). Sigue con «devolver la plata» y con la sigla NC. Después mueve la constante k de RRF (la fusión por rango recíproco de la sección 3) y prueba «híbrida sumando puntajes». ¿En qué pregunta gana cada método? ¿Qué le pasa a la pregunta con otras palabras en la fusión, aunque los vectores la encuentren primero?
>
> Es una simulación didáctica: 15 fragmentos del minicorpus, un BM25 calculado de verdad y un «modelo de embeddings» de juguete (un diccionario de conceptos hecho a mano). Un modelo real se parece en lo que importa aquí: entiende sinónimos y casi no distingue un código de otro.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-lab-1

## BM25 (*Best Matching 25*): la búsqueda por palabras que sigue vigente

**BM25** (*Best Matching 25*, «mejor coincidencia 25») es una función de puntaje de la familia **Okapi**, desarrollada por Stephen Robertson y colaboradores en los años noventa y probada en las evaluaciones TREC (*Text REtrieval Conference*, una serie anual de pruebas públicas de sistemas de búsqueda). Treinta años después sigue siendo el estándar de la búsqueda por palabras porque es barata, no necesita entrenamiento y se explica con tres ideas, que se aplican a cada palabra de la pregunta y se suman:

1. **Rareza**, que en la fórmula se llama **IDF** (*inverse document frequency*, frecuencia inversa de documento). Una palabra que está en pocos fragmentos dice mucho; una que está en todos, nada. En el minicorpus de la práctica, `e-214` está en 1 de 15 fragmentos y vale 2,37; `reembolso`, en 4, y vale 1,27. En los 52.000 fragmentos reales la diferencia es mucho mayor.
2. **Saturación de la frecuencia**. Repetir una palabra suma cada vez menos: con el parámetro `k1 = 1,2`, que aparezca 2 veces vale 1,38 veces lo que vale 1, no el doble; 10 veces, 1,96.
3. **Longitud**. El mismo término pesa menos en un fragmento largo que en uno corto; el parámetro `b = 0,75` fija cuánto.

La fórmula es la suma, sobre las palabras de la pregunta, de `IDF × frecuencia × (k1 + 1) / (frecuencia + k1 × (1 − b + b × largo / largo_promedio))`. Es el cálculo que implementa `hibrida.py` más abajo, y que explican con detalle Robertson y Zaragoza en [*The Probabilistic Relevance Framework: BM25 and Beyond*](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf).

*Diagrama: **BM25 en tres ingredientes.** Arriba, la rareza: «e-214» pesa más que «reembolso» o «equipo» porque está en menos fragmentos. En el medio, la saturación: las barras suben cada vez menos al repetir la palabra. Abajo, la longitud: un fragmento más largo que el promedio diluye la palabra. Los números salen del minicorpus de 15 fragmentos de la práctica.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-diagrama-2))

Lo que BM25 no hace es tan importante como lo que hace:

- **No entiende sinónimos ni variaciones.** «Reconectar» no coincide con «reconexión». Los analizadores de texto mitigan parte de eso con **derivación** (*stemming*, reducir cada palabra a su raíz) y con quitar tildes y palabras vacías; el laboratorio usa una derivación mínima, que solo quita la «s» del plural, y por eso falla en «reconectar».
- **Depende del analizador.** Cómo se parte `E-214` en palabras (¿«e-214», o «e» y «214»?) cambia lo que se encuentra. Si el analizador la parte en «e» y «214», la búsqueda sigue funcionando porque «214» es rara, pero un código como «E-2» se pierde. Conviene probar los códigos reales de la empresa contra el analizador antes de confiar.
- **Se calcula sobre el corpus.** Su IDF y su largo promedio salen de todos los fragmentos: cambian cuando el índice cambia (capítulo 8) y, en un índice con filtros de permisos, conviene decidir si se calculan sobre todo el corpus o solo sobre lo visible.

Dónde vive BM25 depende de la base elegida (la matriz está en el [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html)). Ejemplos del mercado, a diciembre de 2026:

| Opción | Qué ofrece para búsqueda por palabras | Detalle que conviene saber |
|---|---|---|
| PostgreSQL, búsqueda de texto completo | `tsvector`, `ts_rank` y `ts_rank_cd`, con diccionarios de español | Su ranking **no es BM25**: usa la frecuencia de las palabras y su cercanía, y su documentación aclara que no usa información global del corpus ([documentación](https://www.postgresql.org/docs/current/textsearch-controls.html)) |
| Extensiones de PostgreSQL con BM25, como `pg_search` de ParadeDB | Índice BM25 dentro de PostgreSQL | Hay que revisar licencia y operación; la edición comunitaria de ParadeDB es AGPLv3 ([repositorio](https://github.com/paradedb/paradedb)) |
| SQLite FTS5 (*Full-Text Search 5*, búsqueda de texto completo) | Función `bm25()`, con `k1 = 1,2` y `b = 0,75` fijos | Devuelve valores negativos: mejor es más negativo ([documentación](https://www.sqlite.org/fts5.html)). Sirve para las prácticas |
| Elasticsearch (sobre Lucene) | BM25 es su algoritmo de similitud por defecto ([documentación](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/similarity)) | Otro servicio que operar; conviene si ya existe |
| `rank-bm25` (Python) | Biblioteca en memoria | Para prototipos y pruebas, no para 52.000 fragmentos con permisos |

El ADR 0008 (*Architecture Decision Record*, registro de decisión de arquitectura) de la empresa ficticia eligió PostgreSQL con pgvector y la búsqueda de texto completo. Rubén anota la salvedad de la tabla: el ranking nativo no es BM25. Para esta tubería la consecuencia es menor de lo que parece, porque la búsqueda por palabras entrega **candidatos** (el código exacto aparece, sea cual sea el orden fino entre las coincidencias) y quien ordena al final es el reordenador. Si el conjunto dorado mostrara que el orden importa, la decisión se revisa con datos: es un cambio de pieza detrás de la misma consulta.

## Fusión por rango recíproco (*Reciprocal Rank Fusion*, RRF)

Hay dos listas, una de BM25 y otra de vectores, y hay que hacer una. Sumar los puntajes parece natural y no funciona: BM25 devuelve números abiertos (en el laboratorio pasan de 5) y el coseno entre vectores nunca pasa de 1. Si se suman, manda BM25 y los vectores casi no cuentan; si se normalizan, la normalización depende de qué más haya en la lista. **La fusión por rango recíproco** (*Reciprocal Rank Fusion*, RRF), de Cormack, Clarke y Büttcher (SIGIR 2009, una conferencia internacional de recuperación de información), evita el problema ignorando los puntajes y mirando solo el **lugar** que ocupa cada fragmento en cada lista:

`puntaje(fragmento) = suma, sobre las listas, de 1 / (k + lugar)`

con `k = 60`, el valor que los autores fijaron en un estudio piloto y que mostró ser casi óptimo sin ser crítico. Un fragmento que aparece en las dos listas suma dos términos; uno que aparece en una sola, uno. Con Q-014: `MAN-TEC-044#1` (el fragmento del error E-214) está primero en BM25 y cuarto en vectores y suma 1/61 + 1/64 = 0,03202; `MAN-TEC-044#3` (el de la temperatura alta), que los vectores ponen primero y BM25 ni ve, suma 1/61 = 0,01639. Gana el que las dos listas respaldan.

*Diagrama: **RRF sobre Q-014, con k = 60.** Arriba, las dos listas: BM25 trae solo `MAN-TEC-044#1`; los vectores traen `MAN-TEC-044#3`, `MAN-TEC-044#2`, `POL-FIN-012#2` y `MAN-TEC-044#1`. En el centro, cada lugar vale 1 dividido por 60 más el lugar. Abajo, la lista fusionada: `MAN-TEC-044#1` suma las dos contribuciones y queda primero, aunque los vectores lo pusieron cuarto.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-diagrama-3))

Dos ideas para dominar la perilla `k`. Con un `k` chico (5, por ejemplo), el primer lugar pesa mucho más que el segundo y la fusión se parece a «el mejor de cada lista». Con un `k` grande (100), los lugares casi pesan igual y lo que importa es en cuántas listas aparece el fragmento. El laboratorio lo muestra moviendo el deslizador. Lo recomendable es dejar `k = 60` y cambiarlo solo si el conjunto dorado lo pide, y recordar que es una regla simple: no sabe cuál de las dos listas es más confiable para esta pregunta. Si tu motor permite **pesos** por lista, antes de tocarlos, mide.

RRF no arregla todo, y el laboratorio lo muestra. En la pregunta con otras palabras («devolver la plata»), BM25 no trae el fragmento correcto, los vectores lo ponen primero y la fusión lo deja **sexto**: un fragmento que solo una lista respalda queda detrás de los que respaldan las dos. Para esa clase de casos está el reordenador, que se verá enseguida.

RRF está en las herramientas que probablemente ya tengas, como ejemplos públicos a diciembre de 2026: la [documentación de Elasticsearch](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) lo describe con la misma fórmula y una constante por defecto de 60; la [consulta híbrida de Qdrant](https://qdrant.tech/documentation/concepts/hybrid-queries/) combina búsquedas densas y dispersas con `rrf` (y con otra fusión basada en la distribución de los puntajes, `dbsf`, *Distribution-Based Score Fusion*), y su `k` es configurable desde la versión 1.16 pero **vale 2 por omisión**, no 60: si quieres el valor de los autores de RRF, hay que fijarlo; y el [README de pgvector](https://github.com/pgvector/pgvector) tiene una sección de búsqueda híbrida que sugiere usar la búsqueda de texto completo de Postgres junto con RRF o un codificador cruzado. En el PostgreSQL de la empresa ficticia, la fusión es una consulta. Así se ve su forma (no la ejecutes tal cual: es el esqueleto, con los parámetros como `:consulta`):

```
WITH lex AS (
  SELECT chunk_id, row_number() OVER (ORDER BY ts_rank_cd(tsv, q) DESC) AS lugar
  FROM chunks, websearch_to_tsquery('spanish', :consulta) q
  WHERE tsv @@ q
    AND grupos && :grupos_del_usuario
    AND valid_from <= :fecha AND (valid_to IS NULL OR valid_to >= :fecha)
  ORDER BY lugar LIMIT 50),
vec AS (
  SELECT chunk_id, row_number() OVER (ORDER BY embedding <=> :vector) AS lugar
  FROM chunks
  WHERE grupos && :grupos_del_usuario
    AND valid_from <= :fecha AND (valid_to IS NULL OR valid_to >= :fecha)
  ORDER BY embedding <=> :vector LIMIT 50)
SELECT COALESCE(lex.chunk_id, vec.chunk_id) AS chunk_id,
       COALESCE(1.0 / (60 + lex.lugar), 0) + COALESCE(1.0 / (60 + vec.lugar), 0) AS rrf
FROM lex FULL OUTER JOIN vec ON lex.chunk_id = vec.chunk_id
ORDER BY rrf DESC
LIMIT 50;
```

Fíjate en los filtros de permisos (`grupos && :grupos_del_usuario`) y de vigencia (`valid_from`, `valid_to`) en **las dos** búsquedas: van dentro del `WHERE` de cada una, antes de puntuar (capítulos 8 y 13), y nunca después de fusionar ni de reordenar. Por eso la tabla `chunks` trae copiados del documento los grupos y las fechas de vigencia: se filtra sin `JOIN`. (`chunks` está particionada por clasificación, con un índice HNSW por partición y un índice GIN sobre `tsv`, como en el ADR 0009 del capítulo 7.)

### Práctica (en la terminal): Búsqueda híbrida con BM25, vectores de juguete y RRF

Vas a calcular BM25 con la fórmula, buscar con un «modelo de embeddings» de juguete (un diccionario de conceptos hecho a mano que se comporta como uno real en lo que importa aquí: entiende sinónimos y no distingue un código de otro), fusionar con RRF y probar un reordenador simulado, sobre las seis preguntas del laboratorio. No instalas nada: usa solo la biblioteca estándar de Python. Guarda este programa como `hibrida.py`:

```
"""Busqueda hibrida sobre el minicorpus: BM25 + vectores de juguete + fusion RRF.
Todo con la biblioteca estandar (sin instalar nada)."""
import math
import re
import unicodedata

# ---------------------------------------------------------------- corpus
# (id del fragmento = documento#n, documento, texto). Es el minicorpus del curso; los
# textos son sinteticos y algunos son de relleno.
CORPUS = [
    ("POL-FIN-012#1", "POL-FIN-012 v4", "El centro de atención aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado. Los reembolsos mayores los aprueba finanzas con el comprobante del cobro."),
    ("POL-FIN-012#2", "POL-FIN-012 v4", "Para pequeños comercios, el reembolso se hace como nota de crédito (NC) en la factura siguiente, con el mismo tope."),
    ("POL-FIN-020#1", "POL-FIN-020", "Cargos por reconexión. Hogar básico: 5 USD. Hogar plus: 5 USD. Comercio: 12 USD. Plazo de reconexión: 24 h después del pago."),
    ("MAN-AT-021#1", "MAN-AT-021", "Guía de atención de reclamos. Ante un reclamo por cobro duplicado, abre un ticket, registra el motivo y explica a la cliente el plazo del reembolso. Ejemplo: la factura FAC-2027-004512 muestra dos cobros del mismo día."),
    ("MAN-AT-087#1", "MAN-AT-087", "Casos resueltos de facturación. Un cliente reclamó dos cobros iguales; atención aprobó el reembolso dentro de su tope y cerró el ticket."),
    ("MAN-TEC-044#1", "MAN-TEC-044", "E-214: sin sincronía con la red; revisar el cable de entrada y reiniciar el equipo. Si persiste, abrir una orden de trabajo."),
    ("MAN-TEC-044#2", "MAN-TEC-044", "E-205: contraseña de la red inalámbrica no válida; restablecer la contraseña desde el panel del equipo."),
    ("MAN-TEC-044#3", "MAN-TEC-044", "E-241: temperatura alta del equipo; moverlo a un lugar ventilado y reiniciar."),
    ("MAN-TEC-099#1", "MAN-TEC-099", "Procedimiento de cambio de equipo. Apaga el equipo, retira el cable de entrada, instala el nuevo, registra el número de serie y verifica la sincronía con la red."),
    ("MAN-TEC-051#1", "MAN-TEC-051", "Hoja de instalación. Verifica la señal de entrada, registra la serie del equipo y pide la firma del cliente."),
    ("MAN-AT-030#1", "MAN-AT-030", "Guía del chat. El chat con clientes atiende hasta las 22:00; si el cliente pide hablar con una persona, deriva el ticket al turno siguiente."),
    ("MAN-AT-031#1", "MAN-AT-031", "Registro de contactos. Cada contacto se registra en el CRM con el motivo, el canal (teléfono, chat o correo) y el resultado."),
    ("MAN-AT-052#1", "MAN-AT-052", "Planes para comercios. El plan Comercio incluye dos líneas y soporte prioritario; la factura se emite a nombre de la razón social."),
    ("MAN-TEC-060#1", "MAN-TEC-060", "Instalación en comercios. El técnico coordina el horario de la visita para no interrumpir la atención al público."),
    ("MAN-AT-040#1", "MAN-AT-040", "Cómo leer la factura. La factura muestra el cargo mensual, los cargos extra y la fecha de vencimiento; el total a pagar aparece primero."),
]

# ---------------------------------------------------------------- texto
PARADAS = set("a al algo con como cual cuales de del el en es esta este la las le les lo los me mi no o para por que se si sin su sus un una uno unos unas y ya ha hay son ser puedo puede".split())

def quitar_tildes(s):
    return "".join(c for c in unicodedata.normalize("NFD", s) if unicodedata.category(c) != "Mn")

def tokens(texto):
    """minusculas, sin tildes, sin palabras vacias y con un derivador minimo (quita la «s» final)"""
    out = []
    for t in re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", quitar_tildes(texto.lower())):
        if t in PARADAS:
            continue
        if len(t) > 3 and t.endswith("s") and not t[-2].isdigit():
            t = t[:-1]
        out.append(t)
    return out

# ---------------------------------------------------------------- BM25
K1, B = 1.2, 0.75
DOCS = [tokens(t) for _, _, t in CORPUS]
N = len(DOCS)
AVGDL = sum(len(d) for d in DOCS) / N
DF = {}
for d in DOCS:
    for t in set(d):
        DF[t] = DF.get(t, 0) + 1

def bm25(consulta):
    q = tokens(consulta)
    out = []
    for d in DOCS:
        s = 0.0
        for t in set(q):
            n = DF.get(t, 0)
            if n == 0:
                continue
            idf = math.log(1 + (N - n + 0.5) / (n + 0.5))
            tf = d.count(t)
            s += idf * tf * (K1 + 1) / (tf + K1 * (1 - B + B * len(d) / AVGDL))
        out.append(s)
    return out

# ---------------------------------------------------------------- «embedding» de juguete
# Cada palabra apunta a uno o dos conceptos. No es un modelo real: es un diccionario
# a mano que se comporta como uno en lo que importa para este capítulo (entiende
# sinónimos y no distingue un código de otro).
CONCEPTOS = ["reembolso", "cobro", "duplicado", "monto", "aprobar", "comercio", "nota_credito",
             "reconexion", "precio", "equipo", "error", "red", "cable", "orden_trabajo",
             "factura", "cliente", "codigo", "plazo"]
LEXICO = {
    "reembolso": ["reembolso"], "devolver": ["reembolso"], "devuelvo": ["reembolso"], "devolucion": ["reembolso"],
    "plata": ["reembolso", "monto"], "dinero": ["reembolso", "monto"],
    "cobro": ["cobro"], "cobraron": ["cobro"], "cobrar": ["cobro"], "pago": ["cobro"], "cargo": ["cobro", "precio"],
    "duplicado": ["duplicado"], "doble": ["duplicado"], "dos": ["duplicado"], "veces": ["duplicado"], "iguale": ["duplicado"],
    "monto": ["monto"], "usd": ["monto"], "hasta": ["monto"], "tope": ["monto"], "mayore": ["monto"],
    "aprueba": ["aprobar"], "aprobar": ["aprobar"], "aprobo": ["aprobar"], "autorizacion": ["aprobar"], "finanzas": ["aprobar", "monto"],
    "comercio": ["comercio"], "negocio": ["comercio"], "tienda": ["comercio"],
    "nota": ["nota_credito"], "credito": ["nota_credito"],
    "reconexion": ["reconexion"], "reconectar": ["reconexion"], "reconecto": ["reconexion"], "restablecer": ["reconexion"],
    "cuesta": ["precio"], "costo": ["precio"], "precio": ["precio"], "cuanto": ["precio"], "tarifa": ["precio"], "basico": ["precio"], "plus": ["precio"],
    "equipo": ["equipo"], "router": ["equipo"], "modem": ["equipo"],
    "error": ["error"], "falla": ["error"], "significa": ["error"], "codigo": ["error", "codigo"],
    "sincronia": ["red"], "red": ["red"], "senal": ["red"], "conexion": ["red"], "internet": ["red"], "conecta": ["red"],
    "cable": ["cable"], "entrada": ["cable"],
    "orden": ["orden_trabajo"], "trabajo": ["orden_trabajo"], "tecnico": ["orden_trabajo"], "instalacion": ["orden_trabajo"], "instala": ["orden_trabajo"],
    "factura": ["factura"], "facturacion": ["factura"], "vencimiento": ["factura"],
    "cliente": ["cliente"], "reclamo": ["cliente"], "ticket": ["cliente"], "contacto": ["cliente"], "caso": ["cliente"], "cliente": ["cliente"],
    "plazo": ["plazo"], "horas": ["plazo"], "h": ["plazo"], "dia": ["plazo"],
}

def es_codigo(t):
    return bool(re.fullmatch(r"[a-z]{1,4}-[a-z0-9-]*\d[a-z0-9-]*", t)) or t == "nc"

def vector(texto):
    v = [0.0] * len(CONCEPTOS)
    for t in tokens(texto):
        if es_codigo(t):
            v[CONCEPTOS.index("codigo")] += 1
        for c in LEXICO.get(t, []):
            v[CONCEPTOS.index(c)] += 1
    n = math.sqrt(sum(x * x for x in v))
    return [x / n for x in v] if n else v

VECS = [vector(t) for _, _, t in CORPUS]

def coseno(a, b):
    return sum(x * y for x, y in zip(a, b))

def vectorial(consulta):
    q = vector(consulta)
    return [coseno(q, v) for v in VECS]

# ---------------------------------------------------------------- fusión
def orden(puntajes):
    """índices de mayor a menor puntaje (los de puntaje 0 no entran a la lista)"""
    idx = [i for i, s in enumerate(puntajes) if s > 0]
    return sorted(idx, key=lambda i: (-puntajes[i], i))

def rrf(listas, k=60):
    s = [0.0] * N
    for lista in listas:
        for r, i in enumerate(lista, start=1):
            s[i] += 1 / (k + r)
    return s

# ---------------------------------------------------------------- reordenador de juguete
def reordenador(consulta, i):
    """Simula un codificador cruzado: lee la pregunta y el fragmento JUNTOS.
    Premia cubrir las palabras y los conceptos de la pregunta, y castiga un código distinto."""
    q, d = set(tokens(consulta)), set(DOCS[i])
    if not q:
        return 0.0
    palabras = len(q & d) / len(q)
    cq = {c for t in q for c in LEXICO.get(t, [])}
    cd = {c for t in d for c in LEXICO.get(t, [])}
    conceptos = len(cq & cd) / len(cq) if cq else 0.0
    codq = {t for t in q if es_codigo(t)}
    codd = {t for t in d if es_codigo(t)}
    exacto = 1.0 if codq and codq <= codd else 0.0
    ajeno = -0.4 if codq and not codq <= codd and codd else 0.0
    return 0.4 * palabras + 0.4 * conceptos + 0.3 * exacto + ajeno

def reordenar(consulta, candidatos):
    return sorted(candidatos, key=lambda i: (-reordenador(consulta, i), i))

def rango(lista, i):
    return lista.index(i) + 1 if i in lista else None

PREGUNTAS = [
    ("Q-014", "¿Qué significa el error E-214?", "MAN-TEC-044#1"),
    ("Q-001", "¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?", "POL-FIN-012#1"),
    ("concepto", "¿Cómo le devuelvo la plata a un cliente al que le cobraron dos veces?", "POL-FIN-012#1"),
    ("Q-027", "¿Cuánto cuesta reconectar a un comercio?", "POL-FIN-020#1"),
    ("sigla", "¿Qué es una NC?", "POL-FIN-012#2"),
    ("factura", "¿Qué pasó con la factura FAC-2027-004512?", "MAN-AT-021#1"),
]

if __name__ == "__main__":
    print(f"{N} fragmentos, longitud media {AVGDL:.1f} palabras\n")
    print(f"{'pregunta':9} {'correcto':14} {'BM25':>5} {'vector':>7} {'RRF':>5} {'reordenado':>11}")
    suma = {"bm25": 0, "vec": 0, "rrf": 0, "reord": 0}
    top3 = {"bm25": 0, "vec": 0, "rrf": 0, "reord": 0}
    for nombre, texto, bueno in PREGUNTAS:
        ib = CORPUS.index(next(c for c in CORPUS if c[0] == bueno))
        lb = orden(bm25(texto))
        lv = orden(vectorial(texto))
        lf = orden(rrf([lb, lv]))
        rb, rv, rf = rango(lb, ib), rango(lv, ib), rango(lf, ib)
        lr = reordenar(texto, lf[:8])      # candidatos: los 8 primeros de la fusión
        rr = rango(lr, ib)
        print(f"{nombre:9} {bueno:14} {str(rb):>5} {str(rv):>7} {str(rf):>5} {str(rr):>11}")
        for m, r in (("bm25", rb), ("vec", rv), ("rrf", rf), ("reord", rr)):
            suma[m] += 1 / r if r else 0
            top3[m] += 1 if r and r <= 3 else 0
    print("\nSobre las 6 preguntas (MRR = rango recíproco medio):")
    for m, v in suma.items():
        print(f"  {m:5} MRR {v / len(PREGUNTAS):.2f}   correcto entre los 3 primeros: {top3[m]} de {len(PREGUNTAS)}".replace(".", ","))
    print("\nLas tres listas para Q-014 (primeros 4):")
    q = PREGUNTAS[0][1]
    lb, lv = orden(bm25(q)), orden(vectorial(q))
    for nombre, lista in (("BM25", lb), ("vector", lv), ("RRF", orden(rrf([lb, lv])))):
        print(f"  {nombre:7}", [CORPUS[i][0] for i in lista[:4]])
```

```
# Windows
python hibrida.py

# macOS y Linux
python3 hibrida.py
```

1. Mira la tabla: en qué lugar queda el fragmento correcto con BM25, con vectores, con la fusión y con el reordenador simulado.
2. Cambia el `k=60` de la definición `def rrf(listas, k=60)` (la llamada `rrf([lb, lv])` usa ese valor) a `k=5` y a `k=100`, y vuelve a correr.
3. Agrega una pregunta propia a `PREGUNTAS` con el fragmento que esperas.

**Qué observar:** (los ids son `documento#n`: el fragmento n de ese documento en el minicorpus.) Q-014 (el error E-214) queda en el lugar 1 con BM25, en el 4 con vectores (los tres códigos se ven casi iguales) y en el 1 con RRF. «Devolver la plata» no aparece en BM25 (ninguna palabra coincide), queda en el lugar 1 con vectores y en el 6 con RRF (el reordenador simulado lo sube al 3). La sigla NC queda en el 1 con BM25 y en el 3 con vectores. Ningún método gana en todo: sobre las 6 preguntas, el correcto queda entre los 3 primeros en 4 con BM25, 4 con vectores, 5 con RRF y 6 con el reordenador, y el MRR (*Mean Reciprocal Rank*, rango recíproco medio) es 0,71, 0,62, 0,67 y 0,89. RRF no mejora el MRR de BM25 en esta muestra tan chica, pero deja menos preguntas fuera del top 3: es la ventaja de no depender de un solo método. Con `k=5` solo cambia la pregunta de la factura (el correcto pasa del lugar 3 al 2) y el MRR de RRF sube a 0,69; con `k=100` no cambia ninguno de los lugares (el MRR sigue en 0,67): en este minicorpus la perilla casi no importa, que es lo que cabe esperar de una constante «casi óptima sin ser crítica». Son 6 preguntas y 15 fragmentos: sirven para ver el mecanismo, no para decidir nada. Lo que decide es el conjunto dorado (capítulo 3).

### Práctica (en la terminal): La fusión dentro de SQL con SQLite FTS5

SQLite (que ya viene con Python) trae búsqueda de texto completo con `bm25()`. Vas a hacer la fusión como en el esqueleto de PostgreSQL de arriba: una consulta con una tabla para cada lista y `FULL OUTER JOIN` (SQLite 3.39 o posterior; el Python reciente la trae). Necesita `hibrida.py` en la misma carpeta, de la práctica anterior. Guarda este programa como `fts5_rrf.py`:

```
"""RRF dentro de SQL: BM25 de SQLite FTS5 + vectores de juguete, fusionados con una consulta.
Necesita hibrida.py en la misma carpeta (usa su minicorpus y sus vectores)."""
import sqlite3
from hibrida import CORPUS, vectorial, orden

db = sqlite3.connect(":memory:")
db.execute("CREATE VIRTUAL TABLE frag USING fts5(id UNINDEXED, texto, tokenize='unicode61 remove_diacritics 2')")
db.executemany("INSERT INTO frag VALUES (?, ?)", [(i, t) for i, _, t in CORPUS])

PREGUNTAS = {
    "Q-014": ('"E-214"', "¿Qué significa el error E-214?"),            # frase: «e» seguido de «214»
    "sigla": ("nc", "¿Qué es una NC?"),
}
K = 60
for nombre, (match, texto) in PREGUNTAS.items():
    # lista vectorial: los lugares de los fragmentos según los vectores de juguete
    db.execute("DROP TABLE IF EXISTS vec")
    db.execute("CREATE TEMP TABLE vec (id TEXT, lugar INTEGER)")
    db.executemany("INSERT INTO vec VALUES (?, ?)",
                   [(CORPUS[i][0], r) for r, i in enumerate(orden(vectorial(texto)), start=1)])
    filas = db.execute(f"""
        WITH lex AS (
            SELECT id, row_number() OVER (ORDER BY bm25(frag)) AS lugar
            FROM frag WHERE frag MATCH ?
        )
        SELECT COALESCE(lex.id, vec.id) AS id,
               lex.lugar, vec.lugar,
               COALESCE(1.0 / ({K} + lex.lugar), 0) + COALESCE(1.0 / ({K} + vec.lugar), 0) AS rrf
        FROM lex FULL OUTER JOIN vec ON lex.id = vec.id
        ORDER BY rrf DESC LIMIT 4""", (match,)).fetchall()
    print(f"== {nombre}: {texto}   (MATCH {match})")
    print(f"   {'id':14} lugar BM25  lugar vector   RRF")
    for i, a, b, s in filas:
        print(f"   {i:14} {str(a):>10} {str(b):>13}   {s:.5f}")
```

```
# Windows
python fts5_rrf.py

# macOS y Linux
python3 fts5_rrf.py
```

1. Mira los lugares de cada fragmento en cada lista y su puntaje RRF.
2. Cambia `MATCH` de Q-014 a `e-214` sin comillas y vuelve a correr.
3. Cambia `K = 60` a `K = 1`.

**Qué observar:** para Q-014, `MAN-TEC-044#1` queda primero con 0,03202 (lugar 1 en BM25 y 4 en vectores) y detrás vienen `MAN-TEC-044#3`, `MAN-TEC-044#2` y `POL-FIN-012#2`, que solo los vectores respaldan (0,01639, 0,01613 y 0,01587). Para la sigla `nc`, `POL-FIN-012#2` queda primero con 0,03227. El tokenizador `unicode61` de FTS5 parte `E-214` en «e» y «214»: por eso se busca la frase entre comillas (`"E-214"`); sin comillas, SQLite interpreta el guion como un operador y falla con `no such column: 214`. Con `K = 1`, los primeros lugares pesan muchísimo más que los siguientes. Es el mismo cálculo que la práctica anterior, pero con el BM25 de SQLite, que no es idéntico al de `hibrida.py` (su IDF es otra fórmula y no usa derivación), por eso los lugares de BM25 pueden diferir en otras preguntas.

## Reordenadores (*rerankers*): recuperar 50, quedarse con 5

La búsqueda híbrida trae candidatos; no los ordena con cuidado, porque está hecha para mirar 52.000 fragmentos en 60 milisegundos. Esa velocidad viene de una decisión: la pregunta y cada fragmento se codifican **por separado**, y compararlos es una cuenta barata. Un **reordenador** (*reranker*) cambia la decisión: recibe la pregunta y un fragmento **juntos** y devuelve un puntaje de pertinencia. El modelo que hace eso se llama **codificador cruzado** (*cross-encoder*), y lee cada par palabra por palabra: puede ver que la pregunta dice E-214 y el fragmento dice E-205, o que «hasta 100 USD» responde «¿hasta qué monto?». Esa lectura conjunta es más cara y mejor, y no se puede indexar de antemano, porque depende de la pregunta (la [documentación de Sentence Transformers](https://www.sbert.net/examples/cross_encoder/applications/README.html) lo explica con la misma comparación entre *bi-encoder* y *cross-encoder*).

Por eso se usan en cascada: la búsqueda barata **recupera de más** (50 candidatos, con los dos métodos y la fusión) y el reordenador caro **elige** (los 5 que llegan al modelo). Es la v3 del curso, medida en las mismas 100 preguntas:

| Versión | Qué cambió | Exhaustividad@5 | MRR | Fidelidad |
|---|---|---|---|---|
| v1 | Extracción con estructura y partición por encabezados | 0,66 | 0,55 | 0,78 |
| v2 | Búsqueda híbrida con RRF (k = 60) | 0,74 | 0,61 | 0,80 |
| v3 | Reordenador: recuperar 50, entregar 5 | 0,83 | 0,71 | 0,86 |

La **exhaustividad@5** es la que se definió al comienzo del capítulo; el **MRR** (*Mean Reciprocal Rank*), el promedio de 1 sobre el lugar del correcto; **fidelidad** (*faithfulness*), qué parte de la respuesta respalda lo recuperado (capítulo 3). La híbrida suma 8 puntos de exhaustividad y el reordenador, 9 más; y como el modelo recibe fragmentos mejores, la fidelidad sube de 0,78 a 0,86 sin tocar la generación. Son los datos sintéticos del curso, no una promesa para tu corpus: el orden de magnitud depende de tus documentos, y por eso la regla del capítulo 3 manda medir.

*Diagrama: **Recuperar 50, entregar 5.** De arriba abajo: la pregunta se convierte en embedding (30 ms); la búsqueda híbrida trae 50 candidatos (60 ms); el reordenador lee los 50 pares pregunta-fragmento (250 ms); los 5 mejores llegan a la generación (1.800 ms). Total típico: 2.140 ms. Al pie, la diferencia entre el modelo de embeddings, que mira pregunta y fragmento por separado, y el codificador cruzado, que los lee juntos.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-diagrama-4))

Tres cuidados al usar un reordenador:

- **Reordena solo lo permitido.** Los 50 candidatos ya pasaron por el filtro de permisos dentro de cada búsqueda; un reordenador que viera fragmentos de otras áreas los estaría leyendo, aunque después los descarte.
- **El puntaje sirve para ordenar, no siempre para decidir.** Algunos reordenadores devuelven puntajes calibrados entre 0 y 1, otros no; un umbral para «no hay nada pertinente» se calibra con el conjunto dorado, y es el insumo de la abstención del capítulo 11.
- **Cada modelo tiene un máximo de texto por par.** Un fragmento más largo se trunca o se parte; la partición del capítulo 5 (hasta 300 palabras) lo respeta.

> **Laboratorio interactivo: Reordena: elige cuántos candidatos recuperar y cuántos entregar, y mira cómo cambian la exhaustividad, la latencia y el costo**
>
> Empieza con N = 50 y K = 5, la v3 del curso. Baja N a 10 y súbelo a 200: mira cuándo deja de subir la exhaustividad y cuánto tiempo cuesta cada decisión (es una simulación calibrada con las cifras del curso, no una medición de un sistema real). Cambia K y pasa del reordenador abierto al de una API con precio hipotético. Apaga el reordenador: ¿cuánto te da realmente? ¿Cuántos puntos de diferencia entre dos configuraciones son ruido con 100 preguntas?
>
> Simulación didáctica, no una medición. Las exhaustividades salen de `reordenar.py` (100 preguntas sintéticas calibradas con las del curso: 0,74 sin reordenar y 0,83 con N = 50 y K = 5); con 100 preguntas, una diferencia de 2 a 4 puntos es ruido. Los tiempos son los típicos del curso (30 ms el embedding, 60 ms la búsqueda, 250 ms por cada 50 candidatos, 1.800 ms la generación) y se supone que cada fragmento de más suma 20 ms a la generación.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-lab-2

### Práctica (en la terminal): El reordenador en cifras: recuperar N, entregar K

Esta práctica simula, con una semilla fija, 100 preguntas: dónde queda el fragmento correcto en la lista de la búsqueda híbrida (74 de 100 entre los 5 primeros, como en la v2) y cómo lo puntúa un reordenador que acierta con ruido. Calibramos una sola perilla para que N = 50 y K = 5 dé 0,83, el valor del curso; el resto es la consecuencia. Necesita NumPy. Crea un entorno virtual:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install numpy

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install numpy
```

1. Guarda este programa como `reordenar.py`:

```
"""Simula recuperar N candidatos y entregar K: exhaustividad (recall@K) con y sin reordenador.
No hay modelos: 100 preguntas sintéticas, un reordenador que acierta con ruido y una semilla fija."""
import numpy as np

# 1) La búsqueda híbrida (v2): en qué lugar de la lista queda el fragmento correcto.
#    Supuesto calibrado con el curso: 74 de 100 entre los 5 primeros (recall@5 = 0,74).
GRUPOS = [  # (primer lugar, último lugar, cuántas preguntas)
    (1, 1, 49), (2, 2, 12), (3, 3, 7), (4, 4, 4), (5, 5, 2),       # 74 en los 5 primeros
    (6, 10, 10), (11, 20, 7), (21, 50, 5), (51, 100, 2), (101, 400, 2),
]
rng = np.random.default_rng(2027)
lugar = []
for a, b, n in GRUPOS:
    lugar += list(rng.integers(a, b + 1, size=n))
lugar = np.array(lugar)

# 2) El reordenador: puntúa el fragmento correcto con media D y a cada distractor con una media
#    que baja con su lugar en la lista (desviación 1). Más candidatos = más distractores que pueden colarse.
D = 2.30  # calibrado para que N = 50, K = 5 dé 0,83
medias = 1.0 - 1.0 * np.log10(np.arange(1, 400) + 1)   # cuanto más abajo, menos se parece a la pregunta
dist = rng.normal(0, 1, size=(100, 399)) + medias   # los mismos distractores para todo N
bueno = rng.normal(D, 1, size=100)

def recall(N, K):
    """fracción de preguntas cuyo fragmento correcto queda entre los K entregados"""
    if K >= N:                              # sin reordenar: vale el orden de la búsqueda
        return float(np.mean(lugar <= K))
    dentro = lugar <= N                     # ¿entró entre los N candidatos?
    puesto = 1 + (dist[:, : N - 1] > bueno[:, None]).sum(axis=1)   # lugar tras reordenar
    return float(np.mean(dentro & (puesto <= K)))

if __name__ == "__main__":
    print("recall@5 sin reordenar (v2):", f"{recall(5, 5):.2f}".replace(".", ","))
    print("recall@5 con N = 50 (v3)   :", f"{recall(50, 5):.2f}".replace(".", ","))
    print()
    Ns, Ks = [5, 10, 20, 30, 50, 100, 200], [1, 3, 5, 10, 20]
    print("recall@K tras reordenar (filas: candidatos N; columnas: entregados K)")
    print("   N   " + "".join(f"K={k:<5}" for k in Ks))
    for N in Ns:
        fila = [f"{recall(N, K):.2f}".replace(".", ",") if K <= N else "  -  " for K in Ks]
        print(f"{N:4}   " + "  ".join(f"{x:>4}" for x in fila))
    print("\nsin reordenar (entregar los K primeros de la búsqueda):")
    print("   " + "  ".join(f"K={k}: " + f"{recall(k, k):.2f}".replace(".", ",") for k in [1, 3, 5, 10, 20, 50]))
    # costo y tiempo de reordenar N candidatos: 250 ms por cada 50 (el curso)
    print()
    for N in (20, 50, 200):
        print(f"reordenar {N:3} candidatos: {250 * N / 50:.0f} ms")
```

2. Córrelo:

```
# Windows
python reordenar.py

# macOS y Linux
python3 reordenar.py
```

3. Cambia `D = 2.30` a `2.0` y a `2.6`, y vuelve a correr.

**Qué observar:** sin reordenar, los 5 primeros contienen el fragmento correcto en 0,74 de las preguntas; con N = 50 y K = 5, en 0,83. La tabla muestra que, con esta simulación, pasar de N = 10 a N = 50 no cambia casi nada (0,83 en los dos casos; 0,85 y 0,86 con N = 20 y 30) mientras el tiempo de reordenar se quintuplica (50 ms frente a 250 ms): con 100 preguntas, esas diferencias de 2 a 4 puntos son ruido. Lo que sí se ve es que K cuenta: con K = 1 la exhaustividad cae a 0,56 y con K = 10 sube a 0,92, a cambio de más tokens. Y que subir D (un reordenador mejor) mueve más la cifra que subir N. Moraleja: elige N y K con tu conjunto dorado, y si dos configuraciones empatan dentro del ruido, quédate con la más barata.

## Reordenadores abiertos y por API, y su costo en latencia

Un reordenador es un modelo más que hay que alojar o contratar. Las opciones, como ejemplos del mercado a diciembre de 2026 (la lista completa de opciones de implementación es del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html)):

| Opción | Ejemplos | Qué implica |
|---|---|---|
| **Abierto, en tu infraestructura** | [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3), un codificador cruzado multilingüe de licencia Apache-2.0 que devuelve un puntaje de relevancia, y los codificadores cruzados de la biblioteca Sentence Transformers | El texto no sale de casa; pagas servidores (CPU, el procesador común, o GPU, el procesador gráfico que acelera cálculos en paralelo) y su operación |
| **Por API (*Application Programming Interface*, interfaz de programación) de una nube o de un proveedor** | La operación `Rerank` de Amazon Bedrock ([documentación](https://docs.aws.amazon.com/bedrock/latest/userguide/rerank.html)) y [Cohere Rerank](https://docs.cohere.com/docs/rerank) | Sin servidores propios; **cada fragmento candidato viaja al proveedor**: cuenta como texto que sale de casa |
| **Integrado en un servicio administrado** | Amazon Bedrock Knowledge Bases permite usar un modelo de reordenamiento al consultar | Cómodo; revisa dónde corre y qué retiene |

En la empresa ficticia la decisión salió de los requisitos excluyentes de Irene Castaño, que el ADR 0008 ya fijó (capítulo 2): lo `confidencial` solo viaja a los modelos aprobados por la puerta, con contrato sin retención. Los 50 candidatos incluyen fragmentos de `kb-politicas-finanzas`, y mandarlos a una API de reordenamiento sería sacar ese texto; por eso el reordenador es **abierto y corre en la infraestructura de la empresa**. Un servicio de una nube puede ser la alternativa documentada, si el contrato cumple los excluyentes.

El costo de un reordenador se paga en **latencia** (*latency*) y en infraestructura, no en tokens del modelo de lenguaje. El curso usa estas cifras típicas para una consulta: 30 ms el embedding de la pregunta, 60 ms la búsqueda híbrida, **250 ms reordenar 50 candidatos** (unos 5 ms por candidato, lineal), 1.800 ms la generación; en total unos 2.140 ms, dentro del criterio de producción de p95 ≤ 3 s (el **p95** es el tiempo que el 95 % de las consultas no supera; el capítulo 16 mide el presupuesto completo). Reordenar 200 candidatos costaría un segundo entero y se llevaría casi todo el margen. Para bajar ese tiempo hay cuatro perillas:

1. **Menos candidatos.** Lo que muestra la simulación del laboratorio, calibrada para que N = 50 y K = 5 dé 0,83: pasado cierto N, casi no se gana. En tu corpus, el punto donde deja de ganarse lo marca el conjunto dorado, no esta curva.
2. **Fragmentos más cortos o truncados** para el reordenador (el costo crece con el texto de cada par).
3. **Lotes en paralelo** en una GPU o varios hilos de CPU: reordenar 50 pares es un trabajo en paralelo.
4. **Reordenar solo cuando hace falta:** si la fusión ya dejó una coincidencia exacta con mucha ventaja, el reordenador puede saltarse. Se mide con el conjunto dorado antes de adoptarlo.

El generador y el reordenador no se mezclan: el reordenador **ordena**, no escribe. Sus puntajes no son probabilidades de que la respuesta sea correcta ni se muestran al usuario.

## Cuántos fragmentos dar al modelo

El último número de la cascada es **K**, cuántos fragmentos llegan al modelo, y tiene dos fuerzas que tiran en sentidos contrarios. Más fragmentos suben la exhaustividad (el correcto tiene más oportunidades de estar), cuestan más tokens y pueden meter ruido: ya en 2023, [Liu y otros](https://arxiv.org/abs/2307.03172) mostraron que los modelos usan peor la información que está en el medio de un contexto largo (*lost in the middle*, el capítulo 11 es el dueño del tema). Menos fragmentos son más baratos y más legibles y se arriesgan a dejar afuera la evidencia.

*Diagrama: **Más fragmentos, más exhaustividad, más tokens.** En la simulación del curso sin reordenador, la exhaustividad pasa de 0,49 con 1 fragmento a 0,74 con 5, 0,84 con 10, 0,91 con 20 y 0,96 con 50, mientras la entrada al modelo pasa de 1.000 a 20.600 tokens (600 de instrucciones y pregunta más 400 por fragmento). Una línea marca el criterio de producción de 0,80.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html#09-diagrama-5))

Las cuentas de la empresa ficticia: con K = 5 la entrada son 2.600 tokens (5 fragmentos de unos 400 tokens, más instrucciones y pregunta) y, con `enterprise-fast` (0,20 USD por millón de tokens de entrada y 0,80 de salida) y 300 tokens de salida, la consulta cuesta 0,00076 USD; con K = 10 serían 4.600 tokens de entrada y 0,00116 USD. A 60.000 consultas al mes, la diferencia entre K = 5 y K = 10 es de 24 USD, un costo menor que el de elegir mal. Por eso K no se decide por precio sino por calidad. Tres reglas prácticas:

- **K chico y bien ordenado le gana a K grande y desordenado.** Con un buen reordenador, 5 suele bastar; si las respuestas necesitan varias fuentes (la comparación del capítulo 12), se sube.
- **Un fragmento ya es una unidad de sentido.** Si el correcto queda partido en dos fragmentos, no se arregla subiendo K: se arregla la partición (capítulo 5) o se entrega el padre (*parent-child*).
- **Un corte por puntaje puede ser mejor que un K fijo**, pero es una decisión de abstención y de armado de contexto, que se calibra en el capítulo 11.

> **En la práctica.** **Q-014, otra vez.** El jueves 29 de abril, Rubén Aldana vuelve a correr el conjunto dorado con la v2 (búsqueda híbrida con RRF) y luego con la v3 (recuperar 50, entregar 5). Para Germán, el fragmento de `E-214` ahora llega primero: BM25 lo trae por la palabra exacta y el reordenador descarta a `E-205` y `E-241`, que solo se parecen. Los números del conjunto confirman lo que esperaba: la exhaustividad@5 sube de 0,66 a 0,74 y a 0,83. Rubén no se detiene en la cifra más alta: anota que el reordenador cuesta 250 ms y que la latencia típica queda en unos 2.140 ms, dentro del criterio de producción (p95 de 3 s). Antes de cerrar, Irene Castaño pregunta por una cosa: si el reordenador corre en la infraestructura de la empresa. Corre allí, y no se envía ningún fragmento fuera.

## La práctica recomendada

La búsqueda híbrida junta lo que los vectores entienden con lo que las palabras encuentran, la fusión por rango recíproco las une sin discutir escalas y el reordenador lee los candidatos junto con la pregunta para quedarse con los pocos que valen. Cada pieza se justifica con el conjunto dorado, y el filtro de permisos va dentro de cada búsqueda, no al final.

La práctica recomendada: **Recupera de más con métodos distintos y deja que el reordenador elija.**

## Pruébate

### Pruébate

- **¿Por qué una búsqueda vectorial confunde E-214 con E-205?**
  Respuesta: El modelo de embeddings comprime el texto en unas pocas ideas y ve los dos como «un código de error de un equipo»; el dígito que los distingue pesa poco en el vector. Una búsqueda por palabras, en cambio, encuentra el término exacto.
- **¿Qué tres ideas combina BM25 para puntuar una palabra?**
  Respuesta: La rareza de la palabra en el corpus (IDF), la saturación de su frecuencia en el fragmento (repetirla suma cada vez menos, con k1) y la longitud del fragmento frente al promedio (con b).
- **¿Por qué RRF usa el lugar en cada lista y no el puntaje?**
  Respuesta: Porque los puntajes de BM25 y de los vectores tienen escalas distintas y sumarlos deja mandar a uno solo. Con el lugar, ambas listas pesan en una escala común, 1/(k + lugar).
- **Un fragmento está primero en BM25 y cuarto en vectores; otro, primero en vectores y ausente de BM25. Con k = 60, ¿cuál gana y cuánto vale cada uno?**
  Respuesta: El primero: 1/61 + 1/64 = 0,03202, frente a 1/61 = 0,01639 del segundo. Gana el respaldado por las dos listas.
- **¿Qué diferencia hay entre un modelo de embeddings y un codificador cruzado?**
  Respuesta: El de embeddings codifica pregunta y fragmento por separado y se comparan vectores (barato, se puede indexar). El codificador cruzado lee el par junto y devuelve un puntaje (más preciso, más lento, no se puede indexar).
- **¿Por qué en la empresa ficticia el reordenador corre en casa y no por una API?**
  Respuesta: Porque los candidatos incluyen texto confidencial de finanzas y los requisitos excluyentes solo permiten que viaje a modelos aprobados por la puerta, con contrato sin retención; un reordenador abierto local no saca texto de casa.
- **Con 100 preguntas, la configuración A da 0,83 y la B, 0,85. ¿Cuál eliges?**
  Respuesta: No se puede distinguir: 2 puntos con 100 preguntas están dentro del ruido. Elige la más barata o más simple, o amplía el conjunto dorado antes de decidir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se parte «E-214» en palabras con el analizador estándar de tu motor de búsqueda y qué consecuencias tiene para la búsqueda exacta?
   Pista: busca «PostgreSQL ts_debug» o «Elasticsearch analyze API standard tokenizer».
2. ¿Qué es la fusión basada en la distribución de los puntajes (DBSF) de Qdrant y cuándo podría preferirse a RRF?
   Pista: busca «Qdrant hybrid queries dbsf».
3. ¿Qué es la interacción tardía (*late interaction*) de ColBERT y por qué se considera un punto medio entre un modelo de embeddings y un codificador cruzado?
   Pista: busca «ColBERT late interaction retrieval».
4. ¿Qué es una representación dispersa aprendida (como SPLADE) y en qué se parece y en qué se diferencia de BM25?
   Pista: busca «SPLADE learned sparse retrieval» (el capítulo 6 trata los embeddings densos y dispersos).
5. ¿Cómo se calibra un umbral de puntaje del reordenador para decidir que no hay nada pertinente?
   Pista: busca «reranker score threshold calibration abstention».

## Para saber más

### Para saber más

- [Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf) · el artículo de Cormack, Clarke y Büttcher (SIGIR 2009) donde se propone RRF con k = 60, en inglés
- [The Probabilistic Relevance Framework: BM25 and Beyond](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf) · Robertson y Zaragoza explican BM25 y su familia, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · la extensión de PostgreSQL, con su sección de búsqueda híbrida, en inglés
- [PostgreSQL: clasificar los resultados de búsqueda](https://www.postgresql.org/docs/current/textsearch-controls.html) · ts_rank y ts_rank_cd, en inglés
- [SQLite FTS5](https://www.sqlite.org/fts5.html) · la búsqueda de texto completo de SQLite y su función bm25(), en inglés
- [Elasticsearch: Reciprocal rank fusion](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) · RRF en un motor de búsqueda, en inglés
- [Qdrant: consultas híbridas](https://qdrant.tech/documentation/concepts/hybrid-queries/) · fusión de búsquedas densas y dispersas, en inglés
- [Sentence Transformers: recuperar y reordenar](https://www.sbert.net/examples/cross_encoder/applications/README.html) · bi-encoders y cross-encoders, en inglés
- [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3) · un reordenador abierto multilingüe, en inglés
- [Recuperación con contexto](https://www.anthropic.com/engineering/contextual-retrieval) · el artículo de Anthropic (septiembre de 2024) que combina embeddings, BM25 y reordenamiento, en inglés
- [Capítulo 5 de este curso](https://aaramirez.github.io/rag-en-produccion/05-particion.html) · la partición y la recuperación con contexto
- [Aplicaciones con IA, capítulo 8](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html) · el RAG en un recorrido, si necesitas el repaso
