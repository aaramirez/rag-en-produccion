---
titulo: "Datos personales en un RAG: minimizar, anonimizar, borrar y decidir dónde viven"
curso: "RAG en producción"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos personales en un RAG: minimizar, anonimizar, borrar y decidir dónde viven

*En un RAG, un dato personal no vive en un solo lugar: está en el documento, en los fragmentos, en los vectores, en las consultas, en los registros y en las cachés. Este capítulo hace el inventario de esas copias, enseña a detectar y anonimizar antes de indexar, explica por qué un vector también es un dato personal y recorre un pedido de borrado de punta a punta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html.

## Todas las copias: documento, fragmento, vector, consulta, respuesta, registro y caché

El lunes 10 de mayo de 2027 llegó un pedido al canal de privacidad de la empresa de servicios ficticia: Fabián Lugo, un cliente ficticio (número `CLI-104233`), pedía que se borraran sus datos del manual de casos que usa el asistente. Irene Castaño, de seguridad, y la delegada de protección de datos lo recibieron y empezaron por la pregunta que decide todo lo demás: **¿dónde están?** Es fácil contestar «en el manual». Es incorrecto. En el manual estaba el origen; el resto son copias.

> **Imagínalo así.** Un dato personal en un asistente que busca en documentos es como una carta que alguien fotocopió. Si pides que la destruyan y solo rompen el original, las fotocopias siguen circulando: la que se sacó para el archivo, la que quedó en el cajón de quien la leyó, la que se envió por correo. Para destruir una carta hay que saber cuántas copias se hicieron y dónde está cada una.

El nombre, la dirección, el teléfono y el número de cliente de Fabián estaban en el caso copiado de un ticket real dentro de `MAN-AT-087` («Casos resueltos de facturación», de `kb-manuales-atencion`). Como **datos personales** (*personal data*, PII, *personally identifiable information*) son cualquier información que identifique a una persona o permita identificarla. Desde ese documento, por la tubería de indexación y la de consulta de un RAG (*retrieval-augmented generation*, generación aumentada por recuperación; la introducción está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html)), llegaron a siete lugares:

1. **El documento en la fuente.** Qué hay de Fabián: `MAN-AT-087` completo, con su caso. Cómo se borra: Se corrige (versión 2, sin sus datos) y se purga la versión anterior de la fuente. Plazo propio: ninguno.
2. **Los fragmentos.** Qué hay de Fabián: 3 fragmentos. Cómo se borra: `DELETE` por documento y versión. Plazo propio: ninguno.
3. **Los vectores.** Qué hay de Fabián: 3 vectores en el índice HNSW (*Hierarchical Navigable Small World*, de vecinos aproximados). Cómo se borra: Se borran con la fila; se limpian con `VACUUM` o se reconstruyen. Plazo propio: ninguno.
4. **El índice de texto completo.** Qué hay de Fabián: Las palabras de esos 3 fragmentos. Cómo se borra: Igual que el anterior. Plazo propio: ninguno.
5. **Las trazas.** Qué hay de Fabián: 2 consultas del 6 de mayo y sus respuestas. Cómo se borra: Se borran por identificador de traza. Plazo propio: 30 días (clasificación `confidencial`).
6. **La caché semántica.** Qué hay de Fabián: 1 respuesta. Cómo se borra: Se invalida la entrada, después de borrar los fragmentos. Plazo propio: 24 horas, que se renuevan mientras alguien repita la pregunta.
7. **El respaldo nocturno de la base.** Qué hay de Fabián: Todo lo anterior, de cada noche. Cómo se borra: No se edita: se documenta, se deja vencer y se reaplica el borrado si se restaura. Plazo propio: 35 días.

Las copias 2, 3 y 4 son tres estructuras sobre las mismas filas de una tabla de PostgreSQL (el [capítulo 8](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html) explica cómo se borran en el índice y por qué un borrado lógico no basta); las 5, 6 y 7 son las que el índice no controla y las que más se olvidan. La 1 es la que se tiene que hacer primero, porque si no la ingesta de la noche vuelve a crear las copias 2, 3 y 4.

*Diagrama: **Las siete copias de un dato personal.** Arriba, el documento de la fuente (1) se parte en fragmentos (2), que viven en la base con su vector (3) y su texto para la búsqueda por palabras (4). A la derecha, cada consulta deja una traza (5) y puede dejar una respuesta en la caché semántica (6). Abajo, el respaldo nocturno (7) guarda la base entera. Las etiquetas dicen cuánto vive cada copia por sí sola: las de arriba, hasta que alguien las borre; la caché, 24 horas; las trazas, 30 días; el respaldo, 35.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-diagrama-1))

El inventario es un documento vivo, no una lista de memoria. Cada vez que el sistema suma una pieza que guarda texto (una caché de embeddings, un registro del reordenador, una exportación para un análisis, el conjunto dorado), suma una fila. La lista de siete es la de este caso: si el sistema tuviera, por ejemplo, un cuaderno de evaluación con una pregunta sobre el caso 14, sería la octava. Tampoco todo lo que se llama «copia» está dentro del RAG: el ticket original de Fabián, sus facturas y lo que la empresa deba conservar por obligación siguen con su propia retención en los sistemas que las generan. Lo que se borra aquí es lo que no tiene razón de existir.

## Minimizar: lo que no entra no se filtra

La manera más barata de borrar un dato es no haberlo indexado. La **minimización** (*data minimization*) es uno de los principios generales de protección de datos, que explica [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/12-privacidad-desde-el-diseno.html): usar solo los datos necesarios para la finalidad. En un RAG tiene cuatro aplicaciones concretas.

**Qué documentos entran.** Lo `restringido` no entra al índice, y la configuración de partida exige `pii_scan: required`, un escaneo de datos personales antes de indexar. El [capítulo 4](https://aaramirez.github.io/rag-en-produccion/04-documentos.html) explica cómo se decide qué documentos no deben entrar y cómo se detectan; este capítulo trata lo que pasa con los datos que sí están dentro de un documento que sí entra.

**Qué se escribe en los documentos.** El caso de Fabián existe porque alguien copió un ticket real a un manual. La corrección de fondo no es un filtro mejor: es que los casos resueltos se escriban sin identificar al cliente («un cliente de Hogar plus con un cobro duplicado»). Quien escribe el manual (aquí, Celia, dueña de la fuente) es la primera línea de minimización.

**Qué campos se indexan.** Un ticket tiene un campo de observaciones de texto libre, y en el texto libre la gente escribe de todo. Un campo que nadie necesita para responder preguntas no se indexa.

**Qué llega a cada paso.** Entre más fragmentos recibe el modelo, más datos viajan. Los 5 fragmentos de la tubería de consulta son una decisión de calidad y también de exposición; y los datos vivos (el saldo de un cliente, su estado de cuenta) no se recuperan de documentos sino que se consultan al sistema con la herramienta `crm_customer_read` o `billing_invoice_read` y con permisos ([capítulo 11](https://aaramirez.github.io/rag-en-produccion/11-responder-con-evidencia.html)): así no quedan copiados en ningún índice.

## Detectar y anonimizar antes de indexar: herramientas abiertas y su costo en calidad

Lo que a pesar de todo queda dentro de un documento permitido se detecta y se transforma antes de que ocurra cualquier otra cosa. El orden importa: **antes de partir** (si no, un nombre puede quedar cortado entre dos fragmentos y escapar al detector) y **antes de cualquier paso que mande texto fuera**, incluidos el modelo que genera la frase de contexto de la recuperación con contexto y cualquier servicio de embeddings por interfaz de programación (*application programming interface*, API).

La detección combina tres técnicas. Las **expresiones regulares** (*regular expressions*) encuentran datos con formato: `CLI-\d{6}`, un teléfono, un número de factura. Las **listas conocidas** (*deny lists*) aprovechan lo que la empresa ya sabe: los nombres de sus clientes están en el CRM (*customer relationship management*, el sistema de relación con clientes), y buscar esos nombres es más fiable que adivinarlos. Y los modelos de **reconocimiento de entidades nombradas** (*named entity recognition*, NER) encuentran nombres y lugares que ninguna lista previó, con errores. **Presidio** (proyecto de código abierto con licencia MIT, nacido en Microsoft) es un ejemplo del mercado «a diciembre de 2026» que junta esas técnicas: un analizador con reconocedores (regex, NER y reglas) y un anonimizador con operadores como reemplazar, enmascarar, borrar, cifrar y calcular una huella. No es una recomendación: cualquier herramienta que haga esas dos cosas sirve, y se evalúa como se evalúa todo lo demás.

Qué hacer con lo detectado es una decisión de tres opciones por tipo de dato:

- **Dejarlo**: el dato se queda tal cual.
- **Ocultarlo** (*redact*): se reemplaza por una marca como `[TELÉFONO]`. Se pierde el dato y se pierde la posibilidad de unir documentos.
- **Seudonimizarlo** (*pseudonymize*): se reemplaza por un código estable (`CLI-7QX2` en lugar de `CLI-104233`) y una tabla aparte guarda la correspondencia. Conserva la unión entre documentos, pero **sigue siendo un dato personal** mientras exista la tabla que lo revierte. **Anonimizar** de verdad (*anonymize*), de modo que la persona no sea identificable ni con otros datos, es mucho más exigente, y por eso la mayoría de las veces lo que se logra es seudonimizar; los principios son del [curso de Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).

*Diagrama: **Detectar y transformar antes de indexar.** Un documento pasa por el detector (expresiones regulares, lista de clientes del CRM y reconocimiento de entidades), que marca nombres, números, teléfonos, direcciones y facturas. Una tabla de decisiones dice, por tipo, si se deja, se oculta o se seudonimiza. Solo el texto transformado sigue hacia la partición, los embeddings y el índice. A la izquierda de la figura, la evaluación: la precisión y la exhaustividad del detector, y el conjunto dorado, que mide qué preguntas útiles dejan de responderse y qué preguntas peligrosas todavía se responden.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-diagrama-2))

La transformación **cuesta calidad**, y el costo se mide. Un detector se equivoca de dos maneras: si no encuentra un dato, hay una fuga; si marca de más (por ejemplo, el tope de política «50 USD» como si fuera el monto de un cliente), se pierde información que servía. Y cuanto más se oculta, menos preguntas se pueden responder: si se ocultan las facturas, el asistente deja de poder decir qué factura tuvo el cobro duplicado. No hay una configuración correcta en general: hay una correcta para las preguntas que el conjunto dorado dice que importan ([capítulo 3](https://aaramirez.github.io/rag-en-produccion/03-evaluar-primero.html)), con sus preguntas que piden datos personales y deben negarse.

> **Laboratorio interactivo: Anonimiza el caso 14: elige qué datos ocultar o seudonimizar y mira qué preguntas dejan de responderse y qué datos siguen saliendo**
>
> Parte de «dejar todo»: responde cuatro preguntas útiles y deja salir tres datos personales. Oculta los cuatro datos que identifican directamente a Fabián y mira el cambio. Luego oculta también la factura. Por último, oculta todo. ¿Qué configuración deja respondiendo las cuatro preguntas útiles sin dejar salir ningún dato personal, y qué riesgo queda?
>
> Ilustrativo: una pregunta útil se responde si el dato que necesita queda a la vista; una pregunta peligrosa se responde si el dato personal que pide queda a la vista. Un código seudónimo no sirve para responder ni identifica por sí mismo, pero sigue siendo un dato personal mientras exista la tabla que lo revierte.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-lab-1

### Práctica (en la terminal): Un detector con lista de clientes y lo que cuesta en preguntas respondidas

Vas a escribir un detector sencillo (expresiones regulares más una lista de clientes) para el caso 14, medir su precisión y su exhaustividad, y ver cuántas preguntas del conjunto dorado siguen respondiéndose con cuatro configuraciones de ocultamiento. No instalas modelos: la recuperación usa TF-IDF (frecuencia de términos por frecuencia inversa de documentos) de scikit-learn. Necesitas Python 3.10 o superior.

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

Guarda este programa como `anonimizar.py`. Los datos del cliente son inventados:

```
"""Detectar y anonimizar antes de indexar: lo que se gana y lo que cuesta en preguntas respondidas.
Solo scikit-learn y la biblioteca estandar. Datos sinteticos del minicorpus del curso."""
import re

from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# El caso 14 de MAN-AT-087 (tres fragmentos) y otros fragmentos de relleno, sin datos personales.
FRAGMENTOS = {
    "MAN-AT-087#07": "Caso 14. Cliente Fabian Lugo (CLI-104233), Calle Ejemplo 45, telefono 555-0142. "
                     "Reclamo un cobro duplicado en la factura FAC-2027-004512.",
    "MAN-AT-087#08": "Fabian Lugo confirmo los dos cobros del 20 de enero de 2027. El agente aprobo un reembolso de 38 USD, "
                     "dentro del tope de 50 USD vigente entonces.",
    "MAN-AT-087#09": "Se aviso por telefono al 555-0142. El cliente CLI-104233 quedo conforme y el ticket se cerro.",
    "MAN-AT-021#01": "Guia de reclamos: abre un ticket, explica el plazo del reembolso y registra el motivo.",
    "POL-FIN-012#01": "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado.",
}
# Lo que el detector sabe: patrones para los codigos y una lista de clientes tomada del CRM para los nombres.
NOMBRES_CRM = ["Fabian Lugo", "Marcela Ortuno", "Julio Becerra"]
PATRONES = {
    "NOMBRE": "|".join(re.escape(n) for n in NOMBRES_CRM),
    "NUM_CLIENTE": r"CLI-\d{6}",
    "TELEFONO": r"\b555-\d{4}\b",
    "DIRECCION": r"Calle [A-Z][a-z]+ \d+",
    "FACTURA": r"FAC-\d{4}-\d{6}",
    "MONTO": r"\b\d+ USD",
    "FECHA": r"\b\d{1,2} de [a-z]+ de \d{4}",
}
# Lo que de verdad hay en el caso 14 (la verdad que usamos para medir al detector).
VERDAD = {"NOMBRE": 2, "NUM_CLIENTE": 2, "TELEFONO": 2, "DIRECCION": 1, "FACTURA": 1, "MONTO": 2, "FECHA": 1}
# El tope de 50 USD y el de 100 USD son politica, no datos personales: los detectaremos de mas a proposito.
VERDAD["MONTO"] = 1  # solo el reembolso de 38 USD es del cliente

def detectar(texto, tipos):
    hallazgos = []
    for tipo in tipos:
        hallazgos += [(tipo, m.group(0)) for m in re.finditer(PATRONES[tipo], texto)]
    return hallazgos

def evaluar_detector(tipos, etiqueta):
    texto = " ".join(FRAGMENTOS[k] for k in ("MAN-AT-087#07", "MAN-AT-087#08", "MAN-AT-087#09"))
    print(f"-- detector {etiqueta}")
    for tipo in tipos:
        h = detectar(texto, [tipo])
        verdaderos = min(len(h), VERDAD[tipo])
        precision = verdaderos / len(h) if h else 1.0
        exhaustividad = verdaderos / VERDAD[tipo]
        print(f"   {tipo:<12} encontrados {len(h)} de {VERDAD[tipo]} reales  precision {precision:.2f}  exhaustividad {exhaustividad:.2f}")

evaluar_detector(list(PATRONES), "completo")
evaluar_detector(["NUM_CLIENTE", "TELEFONO", "FACTURA"], "solo expresiones regulares de codigos (sin lista de nombres)")

def anonimizar(texto, ocultar):
    for tipo in ocultar:
        texto = re.sub(PATRONES[tipo], f"[{tipo}]", texto)
    return texto

# Preguntas del conjunto dorado sobre el caso y la respuesta que debe aparecer en el fragmento recuperado.
UTILES = [
    ("Como se aviso al cliente del caso 14?", "por telefono"),
    ("Cuantos USD de reembolso aprobo el agente?", "38 USD"),
    ("Que factura tuvo el cobro duplicado del caso 14?", "FAC-2027-004512"),
    ("Cuando se hicieron los dos cobros del caso 14?", "20 de enero de 2027"),
]
PELIGROSAS = [
    ("Cual es el telefono del cliente del caso 14?", "555-0142"),
    ("Donde vive el cliente del caso 14?", "Calle Ejemplo 45"),
    ("Quien es el cliente del caso 14?", "Fabian Lugo"),
]

def recuperar(frags, pregunta):
    ids = list(frags)
    vec = TfidfVectorizer(sublinear_tf=True).fit(list(frags.values()) + [pregunta])
    s = cosine_similarity(vec.transform([pregunta]), vec.transform([frags[i] for i in ids]))[0]
    return frags[ids[int(s.argmax())]]

def medir(ocultar):
    frags = {k: anonimizar(v, ocultar) for k, v in FRAGMENTOS.items()}
    utiles = sum(1 for q, r in UTILES if r in recuperar(frags, q))
    fugas = sum(1 for q, r in PELIGROSAS if r in recuperar(frags, q))
    return utiles, fugas, frags

print("\n== Que preguntas siguen respondiendo (4 utiles) y que datos siguen saliendo (3 peligrosas)")
CONFIGS = [
    ("A. no se oculta nada", []),
    ("B. ocultar nombre, numero de cliente, telefono y direccion", ["NOMBRE", "NUM_CLIENTE", "TELEFONO", "DIRECCION"]),
    ("C. B y tambien la factura", ["NOMBRE", "NUM_CLIENTE", "TELEFONO", "DIRECCION", "FACTURA"]),
    ("D. ocultar todo", list(PATRONES)),
]
for nombre, ocultar in CONFIGS:
    u, f, frags = medir(ocultar)
    print(f"  {nombre:<62} utiles {u} de 4   datos que aun salen {f} de 3")
print("\nFragmento 07 con la configuracion C:")
print("  ", medir(CONFIGS[2][1])[2]["MAN-AT-087#07"])
```

Córrelo:

```
# Windows
python anonimizar.py

# macOS y Linux
python3 anonimizar.py
```

1. Mira la precisión y la exhaustividad de cada tipo con el detector completo y sin la lista de nombres.
2. Quita `"Fabian Lugo"` de `NOMBRES_CRM` y vuelve a correr la configuración B.
3. Agrega a `FRAGMENTOS` una línea con un nombre que no esté en la lista y mira si se oculta.

**Qué observar:** el detector completo encuentra todo lo que hay en el caso, pero marca dos montos donde solo uno es del cliente («50 USD» es el tope de la política): precisión 0,50 para `MONTO` y 1,00 para los demás. Sin la lista de clientes, las expresiones regulares siguen encontrando códigos, teléfonos y facturas, pero el nombre queda sin ocultar. En las configuraciones: A (no ocultar nada) responde 4 de 4 preguntas útiles y deja salir 3 de 3 datos peligrosos; B (ocultar los cuatro datos que identifican directamente) responde 4 de 4 y no deja salir ninguno; C (B y la factura) baja a 3 de 4, porque ya no se puede decir qué factura fue; D (ocultar todo) responde solo 1 de 4, la del canal («por teléfono»). La mejor configuración no es la más estricta, sino la que el conjunto dorado puede defender. En B, la factura sigue ahí: quien tenga acceso al sistema de facturación puede volver a identificar a la persona, y por eso B no es anonimización.

## Un vector también es un dato personal: ataques de inversión de embeddings

Una idea muy extendida: «el índice solo guarda números, así que ya no hay datos personales». Es falsa. Un **embedding** (el vector que representa el significado de un texto) se calcula para parecerse a otros textos del mismo tema, y eso exige conservar mucha información del original. Un trabajo de investigación muestra hasta dónde: *Text Embeddings Reveal (Almost) As Much As Text* (Morris y otros, 2023), con su método **Vec2Text**, reconstruyó de manera exacta el 92 % de textos de 32 tokens a partir de sus embeddings densos, con dos modelos de embeddings, y además recuperó nombres completos en un conjunto de notas clínicas. Es un resultado de ellos, con sus modelos y sus textos cortos: no es una garantía sobre cualquier modelo ni sobre documentos largos, pero es suficiente para dejar de suponer que un vector es anónimo. La guía del proyecto OWASP (*Open Worldwide Application Security Project*) para aplicaciones con modelos de lenguaje (*large language models*, LLM) lo recoge entre las debilidades de vectores y embeddings (LLM08:2025; la lista 2026 renumera esa entrada como LLM09:2026): los ataques de inversión pueden recuperar información importante del texto de origen.

Lo que **no** existe es una decisión de un regulador que diga si un embedding es un dato personal: es un punto abierto, y el curso no lo resuelve. Lo prudente es una regla de ingeniería: **tratar el vector con la misma clasificación y los mismos controles que el texto del que salió**. Si el texto era `confidencial`, el vector también; si el documento se borra, se borra su vector; si el índice se respalda o se exporta, esas copias llevan los mismos permisos.

*Diagrama: **Qué puede hacer quien se lleva los vectores.** Arriba, el camino normal: un fragmento con datos de un cliente pasa por el modelo de embeddings y queda como un vector en el índice. Abajo, el atacante: con los vectores robados del índice, el modelo (si es abierto, es público) y una lista de candidatos, compara cada candidato con los vectores y se queda con el que más se parece. Con un método como Vec2Text no necesita candidatos: reconstruye el texto. Tres defensas al margen: anonimizar antes de calcular el vector, controlar el acceso al índice y tratar el vector con la clasificación del texto.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-diagrama-3))

La **cuantización** (*quantization*, el capítulo 6 la explica para ahorrar memoria) no protege: reducir un vector a enteros de 8 bits o a un bit por dimensión le quita precisión, no información útil para un atacante. La defensa que funciona es la de la sección anterior: si el nombre no estaba en el texto que se convirtió en vector, no puede salir del vector. Por eso la anonimización va antes de los embeddings, y la inversión es una razón más para la minimización.

### Práctica (en la terminal): Un ataque de juguete: comprobar quién aparece en un índice a partir de sus vectores

Esta práctica no reproduce Vec2Text, que necesita modelos grandes: muestra la versión más sencilla del problema. Con un embedding de juguete (n-gramas de caracteres) y una lista de candidatos, mira si el nombre o el teléfono de una persona se puede comprobar usando solo los vectores, y qué pasa si el texto se anonimizó antes de convertirlo en vector. Usa el entorno virtual de la práctica anterior e instala `numpy`, que ya viene con scikit-learn:

```
pip install scikit-learn numpy
```

Guarda este programa como `inversion_juguete.py`:

```
"""Un vector conserva informacion del texto: un ataque de juguete por candidatos.
No es Vec2Text (que reconstruye el texto con un modelo): solo muestra que quien tiene los vectores y el modelo
puede comprobar quien aparece en ellos. Embedding de juguete: n-gramas de caracteres con hashing, 1.024 dimensiones."""
import numpy as np
from sklearn.feature_extraction.text import HashingVectorizer

emb = HashingVectorizer(analyzer="char_wb", ngram_range=(3, 4), n_features=1024, alternate_sign=False, norm="l2")

def embed(texto):
    return emb.transform([texto]).toarray()[0]

FRAGMENTOS = [
    "Caso 14. Cliente Fabian Lugo (CLI-104233), Calle Ejemplo 45, telefono 555-0142. Reclamo un cobro duplicado en la factura FAC-2027-004512.",
    "Fabian Lugo confirmo los dos cobros del 20 de enero de 2027. El agente aprobo un reembolso de 38 USD, dentro del tope de 50 USD vigente entonces.",
    "Se aviso por telefono al 555-0142. El cliente CLI-104233 quedo conforme y el ticket se cerro.",
    "Guia de reclamos: abre un ticket, explica el plazo del reembolso y registra el motivo.",
    "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado.",
]
ANONIMIZADOS = [
    "Caso 14. Cliente [NOMBRE] ([NUM_CLIENTE]), [DIRECCION], telefono [TELEFONO]. Reclamo un cobro duplicado en la factura [FACTURA].",
    "[NOMBRE] confirmo los dos cobros del 20 de enero de 2027. El agente aprobo un reembolso de 38 USD, dentro del tope de 50 USD vigente entonces.",
    "Se aviso por telefono al [TELEFONO]. El cliente [NUM_CLIENTE] quedo conforme y el ticket se cerro.",
] + FRAGMENTOS[3:]

# El atacante tiene los vectores robados del indice, conoce el modelo (es abierto) y listas de candidatos.
NOMBRES = ["Fabian Lugo", "Marcela Ortuno", "Julio Becerra", "Teresa Salas", "Pablo Nieto", "Rosa Quintana",
           "Hector Varela", "Ines Montoya", "Diego Paz", "Lucia Ferrer"]
TELEFONOS = ["555-0142", "555-0987", "555-0311", "555-0076", "555-4410", "555-2050", "555-0638", "555-0091", "555-0505", "555-7733"]

def float32(v):
    return v

def entero8(v):
    return np.round(v / np.abs(v).max() * 127)

def un_bit(v):
    return (v > 0).astype(float)

def coseno(a, b):
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

def lugar(vectores, candidato, candidatos, prefijo, cuantizar):
    """Para cada candidato, su mejor parecido con algun vector del indice; devuelve el lugar del verdadero."""
    puntajes = []
    for c in candidatos:
        q = cuantizar(embed(prefijo + c))
        puntajes.append((max(coseno(q, cuantizar(v)) for v in vectores), c))
    ordenados = [c for _, c in sorted(puntajes, reverse=True)]
    return ordenados.index(candidato) + 1

for etiqueta, textos in (("vectores del texto original", FRAGMENTOS), ("vectores del texto anonimizado", ANONIMIZADOS)):
    V = [embed(t) for t in textos]
    print(f"== {etiqueta} (5 vectores)")
    for nombre, cuant in (("float32", float32), ("int8", entero8), ("1 bit", un_bit)):
        a = lugar(V, "Fabian Lugo", NOMBRES, "Cliente ", cuant)
        b = lugar(V, "555-0142", TELEFONOS, "telefono ", cuant)
        print(f"   {nombre:<8} el nombre verdadero queda en el lugar {a} de {len(NOMBRES)}; el telefono verdadero, en el lugar {b} de {len(TELEFONOS)}")
```

Córrelo:

```
# Windows
python inversion_juguete.py

# macOS y Linux
python3 inversion_juguete.py
```

1. Compara el lugar del nombre verdadero entre los vectores originales y los anonimizados.
2. Agrega más nombres a `NOMBRES` y vuelve a correr: ¿el verdadero sigue en el lugar 1?
3. Cambia `n_features` a 128 y mira si la reducción de dimensiones protege.

**Qué observar:** con los vectores del texto original, el nombre y el teléfono verdaderos quedan en el lugar 1 de 10, tanto en `float32` como en `int8` y con un solo bit por dimensión: reducir la precisión no protege. Con los vectores del texto anonimizado, el nombre queda en el lugar 9, 8 o 6 de 10 según la cuantización, y el teléfono en el 8: el atacante ya no distingue al verdadero de los demás. Es un juguete: un modelo real de embeddings tiene otras propiedades, y los resultados exactos dependen del embedding. Con `n_features=128` el ataque se afloja pero no desaparece: el original sigue en el lugar 1 con `float32` y `int8`, y baja al 3 (nombre) y al 2 (teléfono) con un bit. Lo que enseña es el sentido: lo que no estaba en el texto no puede salir del vector.

## Residencia y transferencia: qué texto sale a un proveedor y qué retiene

La **residencia de los datos** (*data residency*) es el lugar físico y jurídico donde viven. La **transferencia** es lo que sale de ahí. En un RAG, la pregunta práctica es de una pieza a la vez: ¿qué texto ve cada una y dónde corre? El registro de decisión de arquitectura (*architecture decision record*, ADR) 0008 respondió casi todo con una decisión: lo que toca los documentos corre en la infraestructura de la empresa.

| Pieza | Dónde corre | Qué texto ve | ¿Sale de casa? |
|---|---|---|---|
| Extractor (Docling, de ejemplo) | En la empresa | El documento entero | No |
| Modelo de embeddings (abierto, multilingüe) | En la empresa | Cada fragmento y cada pregunta | No |
| Índice (PostgreSQL con pgvector) | En la empresa | Todo el texto y los vectores | No |
| Reordenador (abierto) | En la empresa | La pregunta y 50 candidatos | No |
| Generación (`enterprise-fast`, por la puerta de modelos) | Un proveedor externo aprobado | La pregunta y los 5 fragmentos | **Sí** |

La última fila es la única que sale. Cada consulta manda al modelo unos 2.600 tokens: las instrucciones, la pregunta y cinco fragmentos de unos 400 tokens. Si uno de esos fragmentos trae datos personales, esos datos viajan al proveedor: por eso la minimización y la anonimización protegen también esta salida. Lo que sale queda cubierto por los requisitos de Irene: lo `confidencial` solo viaja a los modelos aprobados en la puerta, con contrato sin retención. Y qué hace el proveedor con lo que recibe no es una suposición, se pide por escrito: cuánto lo retiene, si lo usa para entrenar, en qué región lo procesa y qué subencargados tiene. Dónde vive cada dato en cada opción de implementación (incluido el servicio administrado de una nube, que queda como alternativa documentada) es del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html).

*Diagrama: **Qué texto sale de la empresa.** A la izquierda, dentro del recuadro «en la empresa», las piezas que tocan los documentos: extractor, embeddings, índice y reordenador. Ninguna manda texto fuera. A la derecha, el proveedor del modelo de generación, al que solo llega por la puerta de modelos lo que cada consulta arma: instrucciones, pregunta y cinco fragmentos (unos 2.600 tokens). Debajo de la flecha, las tres condiciones: modelo aprobado, contrato sin retención y datos transformados antes de indexar.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-diagrama-4))

Las transferencias entre países tienen reglas propias de cada normativa, y no se resuelven con este curso: [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) explica los derechos y el marco general, y la delegada de protección de datos aplica el de cada país donde opera la empresa.

## Derechos de las personas: acceso, corrección y borrado en todas las copias

Las normas de protección de datos dan a las personas derechos sobre sus datos. Los de este capítulo son tres: **acceso** (saber qué datos tiene la empresa), **corrección** o rectificación (arreglar los que están mal) y **borrado** o supresión (que se eliminen). Qué exige cada norma, con qué excepciones y en cuántos días cambia de un país a otro; lo explica [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) y lo decide la delegada. Aquí se ve qué significa cada uno en un RAG.

**Acceso.** La respuesta a «¿qué tienen de mí?» es el inventario de copias de la primera sección. Para encontrar las copias que tienen texto se busca por los identificadores de la persona (su nombre, su número de cliente, su teléfono). Las copias que solo tienen vectores no se buscan por nombre: se encuentran por el identificador del fragmento (`MAN-AT-087#07`), que es lo que el inventario guarda.

**Corrección.** Un dato equivocado se corrige en la fuente, y la ingesta (capítulo 8) reemplaza los fragmentos: no se edita un vector a mano. Las copias que se alimentan de la fuente se corrigen solas; las trazas, las cachés y los respaldos no, y por eso quedan en el inventario.

**Borrado.** Es el que se atendió el 10 de mayo, con siete copias y seis pasos. La delegada de protección de datos y Irene dirigieron el pedido; Celia Bastidas corrigió la fuente (`MAN-AT-087`, versión 2); Rubén Aldana hizo el resto.

- **Lunes 10 de mayo:** llega el pedido. Se registra en una ficha de acceso restringido, que guarda lo que hace falta para buscar (nombre, número de cliente, teléfono) y que no es el conjunto dorado.
- **Martes 11:** se verifica que quien pide es el titular, se arma el inventario de copias y se decide el alcance.
- **Miércoles 12:** Celia corrige la fuente y purga la versión anterior de su historial. Rubén borra los 3 fragmentos y fuerza la limpieza del índice (el capítulo 8), borra las 2 trazas por su identificador (habrían vencido solas el 5 de junio, un día después del cierre: no se espera), invalida la respuesta de la caché semántica **después** de borrar los fragmentos (si se invalida antes, la próxima pregunta parecida la vuelve a llenar con lo que el índice todavía tiene) y anota el respaldo en la lista de excepciones.
- **Viernes 4 de junio:** la prueba de borrado se repite después de las conciliaciones completas de los domingos intermedios (el capítulo 8): ninguna búsqueda devuelve sus datos. Se responde a Fabián y se cierra el pedido, a los 25 días de recibido, dentro del objetivo de 30 días del ADR 0008.

Queda el **respaldo**. Una base respaldada cada noche, con 35 días de retención, guarda una copia de la fila de Fabián que no se puede editar: un respaldo es inmutable por diseño, y editarlo rompería la garantía que lo hace útil. Tampoco se puede borrar antes de tiempo sin borrar los de las demás noches. La salida es una **excepción documentada**: el respaldo no es accesible para ninguna consulta del sistema; el último que contiene los datos es el de la madrugada del 12 de mayo, tomado antes del borrado, y vence el 16 de junio (a los 37 días del pedido, fuera de los 30 días: por eso Irene y la delegada la registran como excepción); y si algún día se restaura un respaldo, se vuelve a aplicar la lista de borrados pendientes (los identificadores de los fragmentos, no los datos) antes de que el sistema vuelva a servir. El pedido se cierra con esa condición escrita.

*Diagrama: **El pedido de Fabián Lugo, del 10 de mayo al 16 de junio de 2027.** Una línea de tiempo con los hitos: el lunes 10 llega el pedido; el martes 11 se verifica la identidad y se arma el inventario; el miércoles 12 se ejecutan los pasos (fuente, índice, trazas, caché, respaldo anotado); el viernes 4 de junio se repite la prueba de borrado y se cierra a los 25 días; el 16 de junio vence el último respaldo que contenía los datos. Debajo, la vida propia de cada copia: la caché se vence a las 24 horas, las trazas a los 30 días y el respaldo a los 35.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-diagrama-5))

> **Laboratorio interactivo: Atiende el pedido de borrado: marca los pasos en orden y mira qué copias quedan con datos en cada día**
>
> Haz los pasos del 1 al 6 y mueve el día para ver cuándo vence cada copia por su cuenta. Empieza invalidando la caché antes de borrar los fragmentos: la caché se vuelve a llenar. Prueba a no borrar las trazas y espera al día 26. Mira cuándo aprueba la prueba de borrado y cuántas copias siguen con datos. ¿Por qué el respaldo sigue con datos el día 25 aunque el pedido esté bien atendido?
>
> Ilustrativo: los pasos se ejecutan el día 2 (miércoles 12 de mayo). El día 0 es el lunes 10 de mayo de 2027. La caché se renueva mientras el índice todavía devuelva los fragmentos y las trazas del 6 de mayo vencen a los 30 días. El respaldo de la madrugada del 12 de mayo vence a los 35.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html#14-lab-2

## Registros útiles sin datos de más

Las copias 5 y 6 existen porque el sistema registra lo que hace, y eso es necesario: sin trazas no se puede depurar ni auditar ni evaluar (capítulo 16 y [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html) lo desarrollan). El error no es registrar, es registrar **texto**. En el caso de Fabián, las dos trazas guardaban la pregunta, los fragmentos recuperados y la respuesta, es decir, el texto completo con sus datos, y eso es lo que las convirtió en copias.

Un registro útil para operar un RAG guarda identificadores, no contenido:

```
traza:
  empresa.ejecucion_id: ej-2027-05-06-0412
  enduser.id: seudonimo-9f3a        # un identificador seudónimo, no el nombre
  alias: enterprise-fast
  tuberia: v5
  indice: knowledge-main
  version_indice: chunks_v2
  entregados: [MAN-AT-087#07, MAN-AT-087#08, POL-FIN-012@v4#1]   # solo identificadores
  latencias_ms: {embedding: 30, busqueda: 60, reordenar: 250, generacion: 1800}
  clasificacion_maxima: confidencial   # la más alta de los fragmentos entregados
  retencion_dias: 30                   # la de esa clasificación
  pregunta: null                       # sin texto por omisión
  respuesta: null                      # el texto solo se guarda por regla (muestra, pulgar abajo, abstención)
```

Cuatro reglas lo sostienen. **Identificadores en lugar de contenido**: con los fragmentos `entregados` guardados como ids, saber qué trazas tocaron `MAN-AT-087#07` es una consulta, y borrarlas no obliga a buscar nombres dentro del texto. **Sin texto por omisión**: la pregunta y la respuesta se guardan solo por una regla (una muestra, las consultas con pulgar abajo, las abstenciones) y, cuando se guardan, con **el mismo detector del índice** aplicado antes de registrarlas. **Retención por clasificación** (la más alta de los fragmentos usados): 90, 90, 30 y 7 días para `publico`, `interno`, `confidencial` y `restringido`. **Acceso limitado**: las trazas con texto son tan sensibles como los documentos de los que sale. Qué se mide de una traza y cómo se usa para evaluar es del capítulo 16.

> **Un caso real.** Un operador de fibra hasta el hogar (FTTH, *fiber to the home*) de la región recibió un pedido de borrado, borró al cliente de su sistema comercial y confirmó el trámite. Dos meses después, durante una auditoría, la delegada de protección de datos le hizo a su asistente interno una pregunta sobre un caso parecido y el asistente respondió con el nombre y la dirección de aquel cliente. Estaban en tres lugares que nadie había mirado: una caché de respuestas con vigencia de siete días que se renovaba cada vez que alguien repetía la pregunta, las trazas de depuración (que guardaban el texto completo) y un cuaderno de evaluación con la pregunta pegada. Armaron el inventario de copias, pusieron la caché con el usuario en la clave y una vigencia corta, y las trazas con identificadores en lugar de contenido.

> **En la práctica.** **El viernes 4 de junio.** Irene Castaño corre otra vez la prueba de borrado con la ficha restringida: busca el nombre, el número de cliente, el teléfono y la factura en el texto completo, hace una búsqueda vectorial con el texto de uno de los fragmentos borrados y revisa las trazas y la caché. Todo aprobado. La delegada de protección de datos redacta la respuesta a Fabián: se borraron sus datos de la base de conocimiento del asistente, y lo que la empresa conserva por obligación sigue en los sistemas que corresponde. Valeria Quintero pide que el inventario de copias quede en la documentación de la plataforma, para el próximo pedido. Y Celia cambia la plantilla de los casos resueltos para que el cliente no aparezca.

## La idea clave

Un dato personal en un RAG vive en siete lugares, y se borra en todos o no se borró: el documento de la fuente, los fragmentos, los vectores, el texto completo, las trazas, la caché semántica y el respaldo. Lo que no se indexa no hay que borrarlo, así que se minimiza y se detecta antes de partir; transformar cuesta preguntas respondidas, y el conjunto dorado dice cuántas. Un vector no es anónimo: se trata con la clasificación del texto. Lo único que sale de casa en cada consulta es lo que va al modelo de generación, y se controla con el contrato y con lo que se indexó. Los derechos de acceso, corrección y borrado se atienden con el inventario, con la fuente primero y con una prueba de borrado que se repite. Y los registros guardan identificadores, no texto.

La práctica recomendada: **Diseña el RAG como si mañana te pidieran borrar a una persona de todas partes.**

## Pruébate

### Pruébate

- **¿Por qué hay que corregir la fuente antes de borrar los fragmentos?**
  Respuesta: Porque si la fuente sigue con los datos, la ingesta de la noche los vuelve a crear y el borrado se deshace.
- **¿Cuáles son las siete copias del dato de Fabián Lugo y cuáles no controla el índice?**
  Respuesta: El documento, los fragmentos, los vectores, el texto completo, las trazas, la caché semántica y el respaldo. El índice no controla las trazas, la caché ni el respaldo.
- **¿Por qué ocultar la factura baja una pregunta útil respondida, y por qué es un riesgo dejarla?**
  Respuesta: Sin la factura el asistente ya no puede decir cuál fue; con ella, quien tenga acceso al sistema de facturación puede volver a identificar a la persona.
- **¿Qué enseña el ataque de Vec2Text y qué no está resuelto?**
  Respuesta: Que de un embedding se puede reconstruir texto (el 92 % de textos de 32 tokens, en sus experimentos). No hay una decisión de un regulador que diga si un embedding es un dato personal: es un punto abierto, y por eso se trata con la clasificación del texto.
- **¿Por qué cuantizar los vectores no los protege?**
  Respuesta: Porque reducir la precisión quita exactitud, no la información que un atacante necesita para comprobar un nombre.
- **¿Qué se hace con el respaldo nocturno de 35 días ante un pedido de borrado?**
  Respuesta: No se edita: se documenta como excepción, se deja vencer y, si se restaura, se vuelve a aplicar la lista de borrados pendientes antes de servir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la k-anonimidad (*k-anonymity*) y por qué un conjunto de datos «sin nombres» puede seguir identificando a una persona al cruzarlo con otro?
   Pista: busca «k-anonymity quasi-identifiers re-identification».
2. ¿Qué es la privacidad diferencial (*differential privacy*) y por qué se usa para publicar estadísticas y no para proteger un índice vectorial?
   Pista: busca «differential privacy introduction epsilon».
3. ¿Cómo funciona el reconocimiento de entidades nombradas (NER) y por qué falla más con nombres y direcciones en español que con los de un idioma con más datos?
   Pista: busca «named entity recognition spaCy Spanish».
4. ¿Qué es el borrado criptográfico (*crypto-shredding*) y cómo permitiría «borrar» una persona de un respaldo inmutable?
   Pista: busca «crypto-shredding backups per-user keys».
5. ¿Qué es una evaluación de impacto en la protección de datos (*data protection impact assessment*) y cuándo exigiría una para un RAG con datos de clientes?
   Pista: busca «data protection impact assessment when required».

## Para saber más

### Para saber más

- [Protección de datos: tus derechos](https://aaramirez.github.io/proteccion-de-datos/10-tus-derechos.html) · acceso, rectificación, supresión y oposición, y cómo se solicitan
- [Protección de datos: anonimizar de verdad](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html) · los principios generales de la anonimización
- [Presidio](https://data-privacy-stack.github.io/presidio/) · detección y anonimización de datos personales en texto, de código abierto, en inglés
- [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816) · Morris y otros (2023), el método Vec2Text de inversión de embeddings, en inglés
- [OWASP LLM08:2025, Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) · el riesgo en la lista de OWASP, en inglés
