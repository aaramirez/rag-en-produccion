---
titulo: "Partir sin romper el sentido: estrategias de fragmentación"
curso: "RAG en producción"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/rag-en-produccion/05-particion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Partir sin romper el sentido: estrategias de fragmentación

*El modelo no lee documentos: lee fragmentos, y cada corte decide qué idea llega entera y cuál llega mutilada. Este capítulo recorre las estrategias de partición (tamaño fijo, recursiva, por estructura, semántica y padre e hijo), la recuperación con contexto que le pone a cada pedazo una frase que lo sitúa, y cómo elegir entre ellas con datos y no con costumbre.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/05-particion.html.

## Qué es un fragmento (*chunk*) y por qué su tamaño importa

**Viernes 2 de abril de 2027.** Adrián Cuéllar abre los resultados del prototipo sobre el `conjunto-dorado-v1` y lee, una por una, las preguntas que no encontró. La exhaustividad (*recall*) en los cinco primeros es de 0,58, así que son 42 de 100. En `Q-027` («¿Cuánto cuesta reconectar a un comercio?») el prototipo había partido el texto cada 1.000 caracteres: el encabezado de la tabla de cargos quedó en un fragmento y la fila «Comercio | 12» en el siguiente. Ninguno de los dos, solo, contesta. «No es que el modelo no entienda», le dice a Rubén Aldana. «Es que el corte cayó donde cayó».

> **Imagínalo así.** Piensa en un libro que hay que convertir en tarjetas para un fichero. Si cada tarjeta tiene una sola palabra, nadie sabe de qué trata. Si cada tarjeta tiene un capítulo entero, hay que leer veinte páginas para saber si era la tarjeta correcta. Y si las tarjetas se cortan con una tijera cada diez renglones, algunas parten una frase por la mitad. El tamaño y el lugar del corte deciden si el fichero sirve.

Un **fragmento** (*chunk*) es la unidad que el sistema guarda, busca y entrega al modelo. **Partición** (*chunking*) es el paso que convierte el texto de cada documento en fragmentos. Cada fragmento guarda cuatro cosas: el texto (lo que se entrega), un vector (con el que se busca), sus metadatos heredados del documento, incluida la ficha de permisos del [capítulo 4](https://aaramirez.github.io/rag-en-produccion/04-documentos.html), y un identificador para citarlo.

El tamaño importa porque el fragmento hace dos trabajos con la misma forma, y cada uno la quiere distinta:

- **Para buscar**, el fragmento se resume en **un** vector. Un fragmento chico tiene una sola idea y su vector la representa bien; uno grande mezcla varias y su vector es un promedio borroso que no se parece mucho a ninguna pregunta concreta.
- **Para responder**, el modelo necesita contexto. Un fragmento chico («con el mismo tope») no dice de qué hablaba; uno grande trae lo necesario, pero gasta espacio del contexto del modelo, que cuesta por token y distrae.

No hay un tamaño correcto universal: hay uno que gana con tus documentos y tus preguntas, y se encuentra midiendo. Para medir hace falta el **conjunto dorado** (*golden set*), algo que el [capítulo 3](https://aaramirez.github.io/rag-en-produccion/03-evaluar-primero.html) ya dejó resuelto: sus preguntas no apuntan a un identificador de fragmento, sino a **anclas**, frases que deben aparecer juntas en el fragmento recuperado. Así el conjunto sobrevive a un cambio de partición, y una tabla cortada entre su encabezado y su fila no cuenta como correcta.

*Diagrama: **Qué guarda un fragmento y por qué su tamaño decide si sirve.** Arriba, las cuatro cosas de un fragmento: texto, vector, metadatos e identificador. En el medio, tres tamaños: muy chico (la frase «con el mismo tope» no dice de qué monto), justo (una idea completa, se encuentra sola y se entiende sola) y muy grande (mezcla temas y su vector es un promedio borroso). Abajo, la regla de la tubería del curso: hasta 300 palabras, tablas enteras y cada fragmento con su ficha.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-1))

La configuración de partida del piloto, antes de este capítulo, era `chunking: {max_words: 300, overlap_words: 40}`: un máximo de 300 palabras y 40 de **solapamiento** (*overlap*), el texto que se repite entre un fragmento y el siguiente. Al final del curso la tubería tiene 52.000 fragmentos; cómo se llegó a esa partición es lo que sigue.

## Tamaño fijo y solapamiento: lo más simple y sus fallas

La estrategia más simple corta el texto cada N caracteres (o palabras, o **tokens**, los pedazos de palabra con que los modelos cuentan), sin mirar qué dice. Es lo que hizo el prototipo del 1 de marzo, con 1.000 caracteres. Es fácil de escribir, predecible en tamaño y rápida de ejecutar, y por eso es el punto de partida de casi todos los tutoriales. También es la que más rompe el sentido, de tres maneras:

- **Corta frases por la mitad.** El corte cae entre «hasta» y «100 USD», y ningún fragmento contiene el monto completo.
- **Separa lo que va junto.** El encabezado de una sección queda en un fragmento y su párrafo en otro; el encabezado de una tabla, lejos de sus filas.
- **Mezcla lo que no va junto.** Un fragmento puede terminar con el final de una política y empezar con el principio de otra.

El **solapamiento** es el parche clásico: cada fragmento repite el final del anterior, de modo que una frase cortada en la frontera aparece entera en alguno de los dos. Ayuda, pero tiene precio. Parte del texto se guarda dos veces, así que hay más vectores que calcular y almacenar (con 40 palabras de solape sobre 300 se repite más de un 13 % del texto). Y las repeticiones hacen que la búsqueda devuelva a veces dos fragmentos casi iguales que ocupan lugares del top 5 (el capítulo 11 trata cómo se quitan esos duplicados). Tampoco es una garantía: una frase más larga que el solape se corta igual.

*Diagrama: **Cortar por tamaño fijo, con y sin solapamiento.** Sin solapamiento, el corte cae entre «hasta» y «100 USD»: el fragmento 1 termina en «duplicado de hasta» y el 2 empieza en «100 USD con el motivo registrado», así que ninguno dice «hasta 100 USD». Con solapamiento, el segundo fragmento empieza antes y trae «de hasta 100 USD» completo, a costa de guardar «de hasta» dos veces. Abajo, por qué el solapamiento no es una garantía.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-2))

Hay una falla más sutil: **el corte depende de dónde esté, no de lo que diga**. Si alguien agrega una línea al principio de un documento, todos los cortes se corren y lo que antes quedaba entero hoy puede quedar partido. Una partición que funciona «por suerte» de posición deja de funcionar el día que se edita el documento.

### Práctica (en la terminal): Tamaño fijo contra estructura sobre el mismo minicorpus

Vas a partir tres documentos del minicorpus (la política de reembolsos, la tabla de reconexión y los códigos de error) con tamaño fijo y con estructura, y a medir cuántas de seis preguntas quedan con su respuesta entera en algún fragmento y cuántas se encuentran en el primer lugar. La búsqueda usa TF-IDF (*term frequency-inverse document frequency*, un puntaje que da más peso a las palabras raras), de `scikit-learn`, con un recorte de palabras a seis letras que hace de «stemmer» de juguete. Crea una carpeta y un entorno virtual:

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

1. Guarda este programa como `particion.py` (el siguiente ejercicio lo importa):

```
"""Tamano fijo contra estructura: el mismo minicorpus, las mismas preguntas, dos maneras de partir."""
import re
import unicodedata

from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# El minicorpus (sintetico). Ya salio de la extraccion con estructura: Markdown con encabezados y la tabla entera.
DOCUMENTOS = {
    "POL-FIN-012": """# POL-FIN-012 Política de reembolsos (versión 4)

Vigente desde el 1 de febrero de 2027.

## Reembolsos por cobro duplicado

El centro de atención aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado; los mayores los aprueba finanzas con el comprobante del cobro.

## Pequeños comercios

Para pequeños comercios, el reembolso se hace como nota de crédito en la factura siguiente, con el mismo tope.
""",
    "POL-FIN-020": """# POL-FIN-020 Cargos por reconexión

Reconectar un servicio cortado por falta de pago tiene un cargo que depende del plan.

| Plan | Cargo (USD) | Plazo |
|---|---|---|
| Hogar básico | 5 | 24 h después del pago |
| Hogar plus | 5 | 24 h después del pago |
| Comercio | 12 | 24 h después del pago |
""",
    "MAN-TEC-044": """# MAN-TEC-044 Códigos de error del equipo del cliente

## E-214

E-214: sin sincronía con la red; revisar el cable de entrada y reiniciar el equipo. Si persiste, abrir una orden de trabajo.

## E-210

E-210: equipo sin energía; revisar el cargador y la toma de corriente.
""",
}

# Mini conjunto dorado: cada pregunta dice que textos deben estar JUNTOS en un mismo fragmento.
PREGUNTAS = [
    ("¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?", ["hasta 100 USD"]),
    ("¿Cómo se reembolsa a un pequeño comercio y hasta qué monto?", ["nota de crédito", "100 USD"]),
    ("¿Cuánto cuesta reconectar a un comercio?", ["Comercio | 12"]),
    ("¿En cuánto tiempo se reconecta el servicio después del pago?", ["24 h"]),
    ("¿Qué significa el error E-214?", ["E-214", "sin sincronía"]),
    ("¿Qué hago si el error E-214 persiste?", ["E-214", "orden de trabajo"]),
]

def analizador(texto):
    """Palabras sin tildes y recortadas a 6 letras (un 'stemmer' de juguete), mas pares de palabras."""
    t = "".join(c for c in unicodedata.normalize("NFD", texto) if unicodedata.category(c) != "Mn").lower()
    palabras = [p[:6] for p in re.findall(r"[a-z0-9]+", t)]
    return palabras + [f"{x} {y}" for x, y in zip(palabras, palabras[1:])]

def partir_tamano_fijo(texto, tamano, solape):
    paso = tamano - solape
    return [texto[i:i + tamano] for i in range(0, len(texto), paso) if texto[i:i + tamano].strip()]

def partir_por_estructura(texto, maximo_palabras=300):
    """Corta en cada encabezado; un parrafo o una tabla nunca se parten (salvo que pasen del maximo)."""
    secciones = re.split(r"\n(?=#{1,3} )", texto.strip())
    titulo = secciones[0].splitlines()[0].lstrip("# ").strip()
    fragmentos = []
    for sec in secciones:
        lineas = sec.strip().splitlines()
        if len(lineas) == 1 and sec.startswith("# "):
            continue  # un titulo solo, sin cuerpo, no es un fragmento
        cuerpo = "\n".join(lineas).strip()
        if len(cuerpo.split()) > maximo_palabras:
            cuerpo = " ".join(cuerpo.split()[:maximo_palabras])
        fragmentos.append(cuerpo)
    return fragmentos

def evaluar(nombre, fragmentos):
    """fragmentos: lista de (id_documento, texto). Imprime cuantas respuestas quedaron enteras y cuantas se encuentran."""
    vectorizador = TfidfVectorizer(analyzer=analizador)
    matriz = vectorizador.fit_transform([t for _, t in fragmentos])
    enteras = acierto1 = acierto3 = 0
    for pregunta, debe in PREGUNTAS:
        buenos = {i for i, (_, t) in enumerate(fragmentos) if all(d in t for d in debe)}
        enteras += bool(buenos)
        puntajes = cosine_similarity(vectorizador.transform([pregunta]), matriz)[0]
        orden = puntajes.argsort()[::-1]
        acierto1 += orden[0] in buenos
        acierto3 += bool(buenos & set(orden[:3]))
    n = len(PREGUNTAS)
    print(f"{nombre:<34} fragmentos={len(fragmentos):>2}  respuesta entera={enteras}/{n}  acierto@1={acierto1}/{n}  acierto@3={acierto3}/{n}")

def entera(fragmentos):
    """Cuantas preguntas tienen su respuesta completa dentro de algun fragmento."""
    return sum(any(all(d in t for d in debe) for _, t in fragmentos) for _, debe in PREGUNTAS)

if __name__ == "__main__":
    for tamano, solape in [(150, 0), (150, 40), (300, 0), (300, 60)]:
        frags = [(d, f) for d, t in DOCUMENTOS.items() for f in partir_tamano_fijo(t, tamano, solape)]
        evaluar(f"tamaño fijo {tamano} caracteres, solape {solape}", frags)
    frags = [(d, f) for d, t in DOCUMENTOS.items() for f in partir_por_estructura(t)]
    evaluar("por estructura (encabezados y tablas)", frags)

    print("\nRespuestas enteras (de 6) al mover el tamaño, sin solape y con solape de 20 %:")
    for tamano in range(100, 401, 50):
        fila = []
        for solape in (0, tamano // 5):
            frags = [(d, f) for d, t in DOCUMENTOS.items() for f in partir_tamano_fijo(t, tamano, solape)]
            fila.append((entera(frags), len(frags)))
        print(f"  tamaño fijo {tamano:>3}: sin solape {fila[0][0]} ({fila[0][1]:>2} fragmentos)   con solape {fila[1][0]} ({fila[1][1]:>2} fragmentos)")
    frags_estructura = [(d, f) for d, t in DOCUMENTOS.items() for f in partir_por_estructura(t)]
    print(f"  por estructura: {entera(frags_estructura)} ({len(frags_estructura)} fragmentos)")
    print("\nFragmentos por estructura:")
    for i, (d, f) in enumerate(frags_estructura):
        print(f"  [{i}] {d}: {f[:60].replace(chr(10), ' / ')}...")
```

2. Córrelo:

```
# Windows
python particion.py

# macOS y Linux
python3 particion.py
```

3. Cambia la lista `[(150, 0), (150, 40), (300, 0), (300, 60)]` de la parte final del programa por otros pares de tamaño y solapamiento, y observa cuándo cambia la cuenta de respuestas enteras.

**Qué observar:** con tamaño fijo de 150 caracteres sin solapamiento, 4 de 6 respuestas quedan enteras en un fragmento y solo 3 de 6 se encuentran en el primer lugar; con 40 caracteres de solape siguen en 4 y 3. Con 300 caracteres suben a 5 de 6. Por estructura (un fragmento por sección, con la tabla entera) también dan 5 de 6 enteras y 5 de 6 en el primer lugar, con 6 fragmentos. Ojo: en un minicorpus de tres documentos cortos un tamaño fijo de 300 casi empata con la estructura (y con 400 caracteres cada documento cabe casi entero en una ventana y salen 6 de 6), porque ya no se está partiendo nada. No es una prueba de que el tamaño fijo funcione; muestra que **el tamaño que acierta depende de los documentos** y que con documentos de varias páginas ese margen desaparece. La pregunta que no queda entera, la de los pequeños comercios (necesita «nota de crédito» y «100 USD» juntos), es la que resuelve el resto del capítulo. Los puntajes dependen del recorte de palabras y de la versión de `scikit-learn`; el patrón no.

> **Laboratorio interactivo: Parte un documento: mueve el tamaño y el solapamiento y mira qué fragmento contiene la respuesta y cuál la corta a la mitad**
>
> Empieza con tamaño fijo, 120 caracteres y sin solapamiento: ¿queda entera la respuesta de Q-001? Sube el solapamiento de a 10 hasta que la respuesta quede entera y fíjate en cuánto texto se repite. Después cambia a «Por estructura» con el mismo tamaño: ¿qué pasa con la segunda respuesta, la de los comercios? Baja el tamaño máximo a 60 y mira cómo la estrategia por estructura baja a las oraciones.
>
> El documento es una versión corta de POL-FIN-012 (v4). Las frases subrayadas son las dos respuestas que se buscan. Es un modelo ilustrativo: el curso mide con el conjunto dorado, no con un documento.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-lab-1

## Partición recursiva y por estructura: encabezados, párrafos y tablas enteras

La mejora natural es cortar donde el autor ya cortó. La **partición recursiva** (*recursive chunking*) prueba una lista de separadores en orden, del más grande al más chico, y usa el primero que consigue fragmentos que caben: primero los dobles saltos de línea (los párrafos), luego los saltos simples, luego las oraciones y, en último caso, las palabras. La biblioteca LangChain la ofrece como `RecursiveCharacterTextSplitter`, cuya descripción es literal: «divide recursivamente por distintos caracteres para encontrar uno que funcione». La idea es que si un párrafo cabe, no se toca.

La **partición por estructura** (*structure-aware* o *document-based chunking*) va un paso más allá y usa lo que la extracción del capítulo 4 conservó: los encabezados, las tablas, las listas. El texto se corta primero por sección, y solo si una sección excede el máximo se baja al párrafo y a la oración. Varios proyectos lo traen resuelto: el partidor por encabezados de Markdown de LangChain, el partidor jerárquico y el híbrido de Docling (este último parte lo que excede un límite de tokens y fusiona los fragmentos chicos consecutivos que comparten encabezados), o la partición por título de Unstructured. Las reglas que se aplican en la tubería del curso son cuatro:

1. **Hasta 300 palabras** por fragmento. Si una sección cabe, es un fragmento.
2. **Se corta en un encabezado**, no en medio de una idea. Un encabezado nunca queda solo al final de un fragmento.
3. **Las tablas van enteras.** Una tabla que pasa del máximo se parte por filas y cada trozo repite la fila de encabezados.
4. **Cada fragmento recuerda su ruta de títulos**: «Política de reembolsos > Pequeños comercios». Va como metadato y puede anteponerse al texto al calcular el vector, para que «Pequeños comercios» cuente aunque el párrafo no lo repita.

*Diagrama: **Partir por estructura: si cabe, no cortes.** Se toma el documento en Markdown y se pregunta si cabe en 300 palabras. Si cabe, es un fragmento. Si no, se corta con el primer separador que sirva: encabezado, párrafo, oración y, como último recurso, palabra; cada pedazo que sigue grande repite la pregunta con el separador siguiente. Abajo, la excepción de las tablas, que no se cortan por la mitad de una fila, y la ruta de títulos que cada fragmento recuerda.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-3))

Con esta partición (y la extracción con estructura del capítulo 4), la `v1` de la tubería llegó a **0,66** de exhaustividad en los cinco primeros resultados, un **rango recíproco medio** (*Mean Reciprocal Rank*, **MRR**) de **0,55** y una fidelidad (*faithfulness*, qué tanto la respuesta se apoya en lo recuperado) de **0,78**, frente a 0,58, 0,49 y 0,71 del prototipo. En términos de preguntas son 8 más de las 100 con respuesta que ahora aparecen entre los cinco primeros. `Q-027` está entre ellas: la tabla de `POL-FIN-020` viaja ahora entera, con su encabezado, en un solo fragmento.

## Partición semántica: cortar donde cambia el tema

Una tercera idea es no usar la estructura que el autor puso sino la que tiene el significado. La **partición semántica** (*semantic chunking*) convierte cada oración en un vector, mide la similitud entre oraciones vecinas y corta donde esa similitud cae: donde la lectura pasa de un tema a otro. LlamaIndex la documenta como `SemanticSplitterNodeParser` y atribuye la idea a Greg Kamradt; elige los puntos de corte con un umbral sobre un percentil de las distancias entre oraciones consecutivas (95 en su ejemplo).

*Diagrama: **Cortar donde cambia el tema (valores ilustrativos).** Ocho oraciones: las cuatro primeras hablan de reembolsos y las cuatro últimas de cargos por reconexión. Las barras muestran la similitud entre cada oración y la siguiente: alta dentro de un tema y baja (0,31) entre la cuarta y la quinta, donde cambia. La partición semántica corta ahí y deja dos fragmentos.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-4))

Tiene sentido cuando **el texto no trae estructura**: la transcripción de una llamada, un correo largo, un manual escaneado y convertido a texto corrido. Tiene costos y riesgos: se calcula un vector por oración al indexar (más caro que contar caracteres); el umbral es una perilla que cambia los resultados y que hay que ajustar por corpus; produce fragmentos de tamaños muy dispares, algunos de una sola oración y otros de media página; y como ve solo el significado de las oraciones, ignora una tabla o un encabezado que la extracción ya había resuelto mejor.

Los documentos de la empresa ficticia, en cambio, **ya tienen estructura**: títulos, secciones, tablas. En el piloto la partición semántica no se probó, porque el conjunto dorado no mostraba preguntas perdidas por falta de estructura, y esa es la regla: entra como candidata cuando el análisis de fallas encuentra documentos sin títulos que se parten mal, no porque suene más inteligente. Que una estrategia use embeddings no la hace mejor: se compara contra la estructura con las mismas preguntas.

## Padre e hijo: buscar pedazos chicos y entregar la sección completa

Los dos trabajos del fragmento (buscar y responder) piden tamaños opuestos. **Padre e hijo** (*parent-child*, también *small-to-big*) resuelve la tensión con dos niveles: se parte el documento en **hijos** chicos, de una o dos frases, con los que se busca; cada hijo recuerda a su **padre**, la sección o el documento que lo contiene; y al modelo se le entrega el padre. Se busca con precisión y se responde con contexto.

El caso de los comercios lo muestra. El hijo «Para pequeños comercios, el reembolso se hace como nota de crédito en la factura siguiente, con el mismo tope» es el más parecido a la pregunta «¿y para los comercios?», pero **solo** no dice cuál es el tope. Su padre, la política completa, trae «hasta 100 USD».

*Diagrama: **Padre e hijo: se busca lo chico, se entrega lo completo.** La pregunta busca entre los hijos, pedazos chicos de una sección: el hijo 1 dice «hasta 100 USD», el 2 dice que los mayores los aprueba finanzas y el 3, el hallado, que los pequeños comercios reciben una nota de crédito con el mismo tope. Como cada hijo guarda la dirección de su padre, al modelo llega el padre entero, con el monto. Abajo, la diferencia entre entregar solo el hijo y entregar el padre.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-5))

Hay variantes que se parecen y conviene no confundir. LlamaIndex tiene un partidor jerárquico (`HierarchicalNodeParser`, con tamaños de 2048, 512 y 128 en su ejemplo) y un recuperador que fusiona automáticamente (`AutoMergingRetriever`): cuando se recuperan la mayoría de los hijos de un padre, devuelve el padre en lugar de los hijos. Otras bibliotecas ofrecen recuperadores de «documento padre». El principio es el mismo; cambian el criterio de cuándo subir al padre y a qué nivel.

Cuesta tres cosas:

- **Más texto para el modelo.** El padre es más largo que el hijo, y cada token de entrada se paga. Si dos hijos de la misma sección están entre los resultados, hay que entregar el padre una sola vez, no dos.
- **Más espacio en el índice**, porque hay que guardar los hijos para buscar y los padres para entregar (aunque el texto de los padres puede vivir una sola vez, en otra tabla).
- **Permisos heredados.** El padre y el hijo deben tener **exactamente** la misma lista de control de acceso (*access control list*, ACL). Si un padre incluye un párrafo que el hijo no incluía y que la persona no puede ver, el padre es una fuga. En el diseño de la empresa el permiso es del documento, así que no hay diferencia; pero cuando un documento mezcla párrafos con permisos distintos, el padre no puede ser el documento.

> **Laboratorio interactivo: Padre e hijo: busca con pedazos chicos y mira qué contexto recibe el modelo con y sin la sección padre**
>
> Elige la pregunta de los comercios y deja «Solo el hijo»: ¿qué le falta al modelo? Cambia a «El padre» y compara las palabras entregadas. Vuelve al hijo, marca la frase de contexto y mira si alcanza sin entregar todo el padre. Prueba después Q-027 con k = 1: ¿qué hijo aparece primero y por qué?
>
> El parecido cuenta las palabras que la pregunta comparte con cada hijo, con más peso a las raras: es un modelo sencillo que simula la búsqueda. Las frases de contexto están escritas a mano, como si las hubiera escrito un modelo.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-lab-2

## Recuperación con contexto (*contextual retrieval*): una frase que sitúa cada pedazo

El problema de fondo del fragmento chico es que **pierde su documento**. «La empresa creció un 3 % respecto del trimestre anterior» no dice qué empresa ni qué trimestre. La **recuperación con contexto** (*contextual retrieval*), publicada por Anthropic en septiembre de 2024, resuelve eso de manera directa: por cada fragmento, un modelo de lenguaje recibe el documento completo y el fragmento, y escribe una frase corta (de 50 a 100 tokens, según el artículo) que lo sitúa en el documento. Esa frase se **antepone** al fragmento y el resultado se usa en las dos búsquedas: para calcular el vector (*contextual embeddings*) y para armar el índice de palabras con BM25 (*Best Matching 25*, el puntaje de la búsqueda léxica del capítulo 9) (*contextual BM25*).

*Diagrama: **Una frase que sitúa cada fragmento en su documento.** Un modelo barato, por la puerta de modelos, recibe el documento completo y el fragmento y escribe una frase de contexto. Esa frase se antepone al fragmento, y el fragmento con contexto es lo que se indexa en los dos índices: el de vectores y el de palabras. Se paga una sola vez, al indexar: al consultar no hay llamadas extra al modelo.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/05-particion.html#05-diagrama-6))

En el ejemplo de la empresa ficticia, el fragmento «Para pequeños comercios… con el mismo tope» pasa a empezar con «Este fragmento es de `POL-FIN-012`, versión 4: trata a los pequeños comercios frente al tope de 100 USD por cobro duplicado». Ahora el vector y el índice de palabras ven «100 USD» y «cobro duplicado», y la pregunta sobre comercios y monto encuentra su fragmento.

**Qué midieron los autores.** Con sus propios conjuntos (código, ficción, artículos científicos) y buscando los 20 primeros fragmentos, la tasa de recuperaciones fallidas bajó de 5,7 % a 3,7 % solo con embeddings contextuales (−35 %), a 2,9 % al sumar BM25 contextual (−49 %) y a 1,9 % al agregar un reordenador (−67 %). Es un resultado de ellos, con sus datos, no una garantía para los tuyos; el propio artículo recomienda correr siempre la evaluación. Y recuerda su primera recomendación, que se olvida: si tu base de conocimiento cabe en unos 200.000 tokens (unas 500 páginas), la forma más simple es ponerla entera en el prompt, sin generación aumentada por recuperación (*retrieval-augmented generation*, RAG). La de la empresa ficticia son 42.000 páginas, así que no es el caso.

**Qué cuesta.** Una llamada al modelo por fragmento, y cada llamada incluye el documento completo. Con las cifras de la empresa ficticia: si un documento promedia unos 17.500 tokens (42.000 páginas, unos 500 tokens por página, sobre 1.200 documentos), y cada llamada lleva el documento, el fragmento (hasta unos 400 tokens) y unas 100 de instrucciones, son unos 18.000 tokens de entrada por llamada; sobre 52.000 fragmentos, unos **936 millones** de tokens de entrada. Con `enterprise-fast` (0,20 USD por millón de entrada) son **187,20 USD**, y con 80 tokens de salida por frase (0,80 USD por millón) otros **3,33 USD**: unos 190,50 USD sin caché de prompts, una sola vez. Es poco dinero para lo que mejora, pero bastante trabajo: 52.000 llamadas que se paralelizan, que hay que reintentar si fallan y que se repiten cada vez que cambian el documento o la instrucción. El artículo de Anthropic calcula 1,02 USD por millón de tokens de documento con la caché de prompts (*prompt caching*), que evita reenviar el mismo documento en cada llamada; si la puerta de modelos la ofrece, el costo cae en esa proporción. Ese es un cálculo de ellos, con precios de 2024.

**Qué riesgos trae.** Es texto **derivado** del documento y se trata como tal:

- El documento completo viaja al modelo que escribe las frases. Si es `confidencial`, solo puede ir a modelos aprobados por la puerta, con contrato sin retención (la excluyente de Irene Castaño). Se genera **después** de la puerta de ingesta del capítulo 4, nunca antes.
- La frase puede repetir datos personales del documento. Se guarda en la misma fila que su fragmento para que un borrado los alcance a los dos (capítulo 8).
- Cambiar el modelo o la instrucción cambia el texto que se vectoriza, y obliga a reindexar (capítulo 6).
- Un modelo puede equivocarse en la frase. Una frase que afirme «versión 3» sobre un fragmento de la versión 4 es peor que ninguna: se revisa una muestra a mano.

Hay una versión sin modelo, mucho más barata: anteponer a cada fragmento el título del documento y su ruta de secciones, que ya están en los metadatos. No cubre lo que solo el modelo sabe («trata a los pequeños comercios frente al tope de 100 USD»), pero se puede probar el mismo día y sin costo por token.

### Práctica (en la terminal): Padre e hijo y contexto sobre el mismo minicorpus

Con `particion.py` en la misma carpeta y el entorno del ejercicio anterior, vas a comparar cuatro maneras de entregar el texto: el fragmento por estructura, solo el hijo, el hijo con su padre y el fragmento con una frase de contexto. Las frases de contexto están escritas a mano en el programa, como si las hubiera escrito un modelo.

1. Guarda este programa como `contexto.py`:

```
"""Padre e hijo y recuperacion con contexto, sobre el minicorpus de particion.py (que debe estar en la misma carpeta)."""
import re

from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

from particion import DOCUMENTOS, PREGUNTAS, analizador, partir_por_estructura

def hijos_de(texto):
    """Hijos: un parrafo corto o una fila de la tabla. Cada hijo recuerda a su padre (el documento)."""
    hijos = []
    for bloque in re.split(r"\n\s*\n", texto.strip()):
        if bloque.startswith("|"):
            hijos += [fila for fila in bloque.splitlines() if not fila.startswith("|---")]
        elif not bloque.startswith("#"):
            hijos.append(bloque.strip())
    return hijos

def buscar(consulta, textos):
    v = TfidfVectorizer(analyzer=analizador)
    m = v.fit_transform(textos)
    return cosine_similarity(v.transform([consulta]), m)[0].argsort()[::-1]

def responde(entregado, debe):
    return all(d in entregado for d in debe)

# Lo que escribiria el modelo al situar cada fragmento en su documento (aqui, a mano).
CONTEXTO = {
    "Pequeños comercios": "Este fragmento es de la política de reembolsos POL-FIN-012, versión 4: "
                          "trata a los pequeños comercios frente al tope de 100 USD por cobro duplicado.",
    "E-214": "Este fragmento es de MAN-TEC-044, códigos de error del equipo del cliente: explica el error E-214.",
}

# Corpus de busqueda de cada variante
fragmentos = [(d, f) for d, t in DOCUMENTOS.items() for f in partir_por_estructura(t)]
hijos = [(d, h) for d, t in DOCUMENTOS.items() for h in hijos_de(t)]

def con_contexto(texto):
    for clave, frase in CONTEXTO.items():
        if clave in texto.splitlines()[0]:
            return frase + "\n" + texto
    return texto

variantes = {}
# a) fragmento por estructura (la v1 de la tuberia)
variantes["a) fragmento por estructura"] = (
    [t for _, t in fragmentos], [t for _, t in fragmentos])
# b) buscar hijos y entregar el hijo
variantes["b) hijo (buscar y entregar el hijo)"] = ([t for _, t in hijos], [t for _, t in hijos])
# c) buscar hijos y entregar el padre (el documento entero)
variantes["c) hijo buscado, padre entregado"] = (
    [t for _, t in hijos], [DOCUMENTOS[d] for d, _ in hijos])
# d) fragmento por estructura con una frase de contexto, para buscar y para entregar
ctx = [con_contexto(t) for _, t in fragmentos]
variantes["d) fragmento con contexto"] = (ctx, ctx)

print(f"{'variante':<38} {'acierto@1':>9}  {'palabras entregadas (media)':>28}")
for nombre, (para_buscar, para_entregar) in variantes.items():
    aciertos, palabras, fallas = 0, 0, []
    for pregunta, debe in PREGUNTAS:
        mejor = buscar(pregunta, para_buscar)[0]
        entregado = para_entregar[mejor]
        if responde(entregado, debe):
            aciertos += 1
        else:
            fallas.append(pregunta)
        palabras += len(entregado.split())
    print(f"{nombre:<38} {aciertos}/{len(PREGUNTAS):<7} {palabras / len(PREGUNTAS):>28.0f}")
    for f in fallas:
        print(f"    no queda la respuesta completa: {f}")

pregunta = PREGUNTAS[1][0]
print(f"\nPregunta: {pregunta}")
mejor = buscar(pregunta, variantes["b) hijo (buscar y entregar el hijo)"][0])[0]
print("Hijo encontrado   :", hijos[mejor][1])
print("Padre que se entrega empieza con:", DOCUMENTOS[hijos[mejor][0]].splitlines()[0])
```

2. Córrelo:

```
# Windows
python contexto.py

# macOS y Linux
python3 contexto.py
```

3. Borra la entrada `"Pequeños comercios"` del diccionario `CONTEXTO` y vuelve a correrlo. Después cambia la frase de contexto de `E-214` por una que diga «versión 3» y mira si cambia algo.

**Qué observar:** el fragmento por estructura (a) acierta 5 de 6, con 38 palabras entregadas en promedio, y falla la pregunta de los pequeños comercios: el fragmento no trae «100 USD». Entregar solo el hijo (b) baja a 4 de 6, con 19 palabras: además de esa pregunta falla la de reconexión, porque el hijo más parecido a la pregunta es la frase que presenta la tabla («Reconectar un servicio cortado…») y no la fila «Comercio | 12», que queda segunda: separadas, ninguna de las dos contesta. Buscar con el hijo y entregar el padre (c) acierta 6 de 6, pero entrega 60 palabras en promedio: es la más completa y la más cara. La frase de contexto (d) también acierta 6 de 6 con 48 palabras: el costo está en generar las frases, no en entregarlas. Al borrar la frase de los comercios, (d) vuelve a fallar esa pregunta. En un corpus de ocho fragmentos todo esto es una demostración, no una medición: la decisión se toma con las 100 preguntas del conjunto dorado.

## Elegir con datos: el mismo conjunto dorado con tres estrategias

Las estrategias de este capítulo no se eligen por gusto: se comparan con el mismo conjunto, la misma búsqueda y un cambio por vez. En la empresa ficticia pasaron por la evaluación cuatro configuraciones, con sus resultados sobre las 100 preguntas con respuesta del `conjunto-dorado-v1`:

| Versión | Qué cambió | Exhaustividad@5 | MRR | Fidelidad |
|---|---|---|---|---|
| v0 | Tamaño fijo de 1.000 caracteres, solo vectores, 3 fragmentos | 0,58 | 0,49 | 0,71 |
| v1 | Extracción con estructura y partición por encabezados (hasta 300 palabras, tablas enteras) | 0,66 | 0,55 | 0,78 |
| v2 | Búsqueda híbrida (*hybrid search*: palabras y vectores juntos) con fusión por rango recíproco, RRF (capítulo 9) | 0,74 | 0,61 | 0,80 |
| v3 | Reordenador (*reranker*): recuperar 50, entregar 5 (capítulo 9); es el punto de partida de la v4 | 0,83 | 0,71 | 0,86 |
| v4 | v3 con recuperación con contexto | 0,87 | 0,74 | 0,88 |

Cada comparación válida es entre filas vecinas del mismo tipo: de la v0 a la v1 cambia la partición (con la extracción, como se explicó en el capítulo 4), y de la v3 a la v4 solo cambia el texto que se indexa. No se debe comparar la v1 con la v4 como si toda la diferencia viniera de la partición: en el medio están la búsqueda híbrida y el reordenador del capítulo 9 (v2 y v3), que son los que aportan la mayor parte del salto.

La v4 llegó **por una razón concreta** y no por moda. Con la v3 en 0,83, quedaban 17 de las 100 preguntas sin su respuesta en los cinco primeros. Al leerlas una por una, Adrián encontró un patrón: varias eran fragmentos que, sin su documento, no decían de qué hablaban (el caso de los comercios, el de un procedimiento cuyo título nombraba el equipo y el párrafo no). Esa lectura de fallas, y no la lista de técnicas de moda, fue lo que justificó el costo de las 52.000 llamadas y de reindexar. Con la v4, 87 de 100 aparecen entre los cinco primeros: **4 preguntas más**, la fidelidad sube de 0,86 a 0,88 y el MRR de 0,71 a 0,74. Con 100 preguntas, una pregunta vale un punto, así que 4 puntos son modestos y con un margen de ruido: por eso se miraron también las preguntas que cambiaron, no solo el promedio, y se comprobó que ninguna de las categorías de permisos o abstención empeoraba.

La partición semántica y el padre e hijo **no entraron** en la tubería: no se probaron con números porque el análisis de fallas no las pedía. Un árbol de decisión práctico, para cuando el análisis de fallas vuelva a abrirse:

1. La respuesta existe pero **partida entre dos fragmentos**: revisa los cortes (estructura, tablas enteras, solape) antes que cualquier otra cosa.
2. El fragmento correcto **no dice de qué habla**: recuperación con contexto, o primero el título y la ruta de secciones.
3. El fragmento se encuentra bien, pero **el modelo necesita lo que está alrededor**: padre e hijo, o más k.
4. **No hay estructura** que aprovechar (transcripciones, texto corrido): partición semántica como candidata.
5. Si ninguna de las anteriores explica la falla, **el problema no es la partición**: mira la extracción (capítulo 4), la búsqueda (capítulo 9) o la propia pregunta (capítulo 10).

> **Un caso real.** Un equipo de un operador FTTH de la región probó tres tamaños de fragmento sobre el manual de soluciones de averías de su asistente interno y se quedó con el de 512 palabras porque «traía más contexto». Dos meses después, las respuestas sobre un código de error mezclaban pasos de dos procedimientos distintos: el fragmento grande abarcaba el final de uno y el comienzo del siguiente, y su vector se parecía a ambos. Volvieron a un corte por secciones, con un máximo mucho menor, y agregaron al conjunto de pruebas una pregunta por cada procedimiento largo. La lección que anotaron no fue «los fragmentos chicos son mejores», sino que el tamaño se había elegido por intuición y sin medirlo.

> **En la práctica.** **Un lunes con las 100 preguntas.** Adrián Cuéllar corre el conjunto dorado con la partición por encabezados y la exhaustividad sube de 0,58 a 0,66; Rubén Aldana le pide que anote cuáles de las 8 preguntas ganadas dependen de tablas. Semanas más tarde, con la búsqueda híbrida y el reordenador ya en la tubería (0,83), Adrián lee las 17 preguntas que siguen sin su respuesta y propone la recuperación con contexto; antes de gastar los 190 USD y la noche de indexación, Rubén exige una prueba con 50 fragmentos y una lectura de las frases generadas. Valeria Quintero aprueba al ver que ninguna categoría empeora. Irene Castaño agrega una condición: la generación de las frases pasa por la puerta de modelos y respeta la clasificación de cada documento.

## La práctica recomendada

La práctica recomendada: **El fragmento ideal se encuentra solo y se entiende solo.**

Parte por estructura, mantén las tablas enteras, agrega contexto cuando el análisis de fallas lo pida y no cambies nada sin que el conjunto dorado diga que mejoró y que nada empeoró.

## Pruébate

### Pruébate

- **¿Por qué el tamaño del fragmento tiene que equilibrar dos trabajos distintos?**
  Respuesta: Para buscar conviene un fragmento chico, con una sola idea, cuyo vector la represente bien; para responder conviene uno con contexto suficiente. Uno muy chico pierde el contexto («con el mismo tope») y uno muy grande mezcla temas y gasta espacio del modelo.
- **¿Qué tres fallas tiene cortar por tamaño fijo y qué parche se usa?**
  Respuesta: Corta frases por la mitad, separa lo que va junto (un encabezado de su tabla) y junta lo que no va junto. El solapamiento repite el final del fragmento anterior, a costa de guardar texto dos veces y de resultados casi duplicados.
- **Un solape de 40 palabras sobre fragmentos de 300, ¿qué parte del texto repite?**
  Respuesta: 40 de 300, un 13,3 %, de modo que el índice guarda y calcula esa parte dos veces.
- **¿Qué cuatro reglas siguió la partición por estructura de la tubería?**
  Respuesta: Hasta 300 palabras, corte en un encabezado y no a mitad de idea, tablas enteras (con la fila de encabezado repetida si hay que partirlas) y ruta de títulos como metadato.
- **¿Cuándo tiene sentido la partición semántica y por qué no se usó en el piloto?**
  Respuesta: Cuando el texto no tiene estructura (transcripciones, texto corrido). No se usó porque los documentos ya tienen títulos y tablas y el conjunto dorado no mostraba preguntas perdidas por falta de estructura.
- **En padre e hijo, ¿por qué el padre debe tener los mismos permisos que el hijo?**
  Respuesta: Porque al modelo se le entrega el padre: si trae texto que la persona no podía ver, hay una fuga aunque el hijo hallado fuera permitido.
- **¿Cuánto cuesta, como máximo, generar el contexto de los 52.000 fragmentos con `enterprise-fast`, según los supuestos del capítulo?**
  Respuesta: Unos 190,50 USD (936 millones de tokens de entrada a 0,20 USD por millón más 4,16 millones de salida a 0,80), una sola vez y sin caché de prompts, más el trabajo de las 52.000 llamadas y de repetirlas cuando cambie el documento o la instrucción.
- **¿Por qué no se puede atribuir a la partición toda la diferencia entre la v1 y la v4?**
  Respuesta: Porque entre ellas se agregaron la búsqueda híbrida y el reordenador; la comparación válida de la recuperación con contexto es v3 contra v4.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un token y por qué el límite de 512 tokens de un modelo de embeddings no equivale a 512 palabras?
   Pista: busca «BPE tokenizer subword tokens vs words».
2. ¿Qué es la longitud máxima de entrada de un modelo de embeddings y qué pasa con el texto de un fragmento que la excede?
   Pista: busca «embedding model max sequence length truncation».
3. ¿Qué es MinHash y cómo detecta fragmentos casi duplicados, como los que produce el solapamiento?
   Pista: busca «MinHash near-duplicate detection».
4. En la partición semántica, ¿qué pasa con los cortes si subes el percentil de 95 a 99, y qué tamaños de fragmento resultan en un texto largo sin estructura?
   Pista: busca «semantic chunking breakpoint percentile threshold».
5. ¿Qué margen de azar tiene una exhaustividad de 0,87 medida con 100 preguntas?
   Pista: busca «Wilson score interval proportion».

## Para saber más

### Para saber más

- [Introducing Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · el artículo de Anthropic (septiembre de 2024) con el método y sus mediciones, en inglés
- [RecursiveCharacterTextSplitter](https://python.langchain.com/api_reference/text_splitters/character/langchain_text_splitters.character.RecursiveCharacterTextSplitter.html) · el partidor recursivo de LangChain, en inglés
- [Node parsers de LlamaIndex](https://docs.llamaindex.ai/en/stable/module_guides/loading/node_parsers/modules/) · semántico, jerárquico y otros, en inglés
- [Auto-merging retriever](https://docs.llamaindex.ai/en/stable/examples/retrievers/auto_merging_retriever/) · padre e hijo con fusión automática, en inglés
- [Docling: chunking](https://docling-project.github.io/docling/concepts/chunking/) · los partidores jerárquico e híbrido, con la repetición del encabezado de tablas, en inglés
- [Unstructured: documento y elementos](https://docs.unstructured.io/open-source/concepts/document-elements) · tipos de elementos y metadatos, en inglés
