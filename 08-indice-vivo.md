---
titulo: "Mantener el índice vivo: cambios, versiones, borrado y reindexación"
curso: "RAG en producción"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mantener el índice vivo: cambios, versiones, borrado y reindexación

*Un índice que se armó una vez es una fotografía: al día siguiente ya miente. Este capítulo lo convierte en algo que sigue a sus documentos: detecta qué cambió, no deja que la política vieja siga respondiendo, se reconstruye sin cortar el servicio y borra de verdad cuando hace falta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html.

## Documentos que cambian: detectar altas, cambios y bajas

El lunes 26 de abril de 2027, tres días después de que Valeria Quintero aprobara el ADR 0009 (registro de decisión de arquitectura, *architecture decision record*: el índice vive en el PostgreSQL de la plataforma, con pgvector), Celia Bastidas le escribió a Rubén Aldana: había corregido una guía de `kb-manuales-atencion` y quería saber cuándo se enteraría el asistente. Rubén contestó con honestidad: «hoy, nunca». Ese es el estado de un prototipo. El del 1 de marzo respondió «50 USD» porque nadie había decidido qué hacer con la versión vieja de la política de reembolsos, y la ingesta de aquella tarde corrió una sola vez. Un RAG (*retrieval-augmented generation*, generación aumentada por recuperación) en producción tiene documentos que se agregan, se corrigen y se retiran todas las semanas: el índice debe seguirlos.

> **Imagínalo así.** El índice es el catálogo de una biblioteca. Si alguien cambia un libro en el estante y nadie actualiza la ficha, el catálogo manda al lector a una edición que ya no está. Si retiran el libro y la ficha queda, el lector recibe una cita a un libro que no existe. Mantener un índice vivo es la rutina del bibliotecario que compara el catálogo con el estante: qué libros llegaron, cuáles cambiaron, cuáles se fueron.

El trabajo se llama **ingesta incremental** (*incremental ingestion*) y empieza por una pregunta: ¿cómo sabe la tubería de indexación que un documento cambió? Hay tres señales, y se combinan.

- **Metadatos de la fuente: fecha de modificación, `ETag` o número de versión.** Barata: se lee en el listado, sin descargar el archivo. Su límite: una fecha cambia aunque el texto no (guardar sin editar) y algunas fuentes no la actualizan al mover un archivo.
- **Huella** (*hash*) **del contenido.** Se calcula con SHA-256 (*Secure Hash Algorithm*, algoritmo de huella de 256 bits) sobre el texto extraído y normalizado: convierte cualquier texto en un código fijo de 64 caracteres, y un cambio de una letra da otro código. Dice si el texto realmente cambió. Su límite: exige extraer el documento otra vez, así que se calcula solo si la señal barata cambió.
- **Eventos de la fuente: un aviso (*webhook*) o una cola de cambios.** Altas y cambios casi al instante. Su límite: un aviso se puede perder, y por eso se complementa con un barrido completo periódico.

Las **altas** y los **cambios** salen de esas señales. Las **bajas** (*deletions*) son más traicioneras: un documento que desaparece no avisa. Solo se descubren **conciliando** (*reconciliation*) el listado completo de la fuente contra lo que el índice recuerda. Para eso la tubería lleva un **manifiesto** (*manifest*): la tabla `documentos` del [capítulo 7](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html), con una fila por versión y unas columnas de control que dicen qué se indexó y con qué tubería:

```
CREATE TABLE documentos (
  doc_id        text,           -- identificador estable de la fuente, no la ruta
  fuente        text,           -- kb-manuales-atencion, kb-politicas-finanzas...
  titulo        text,
  version       int,
  clasificacion text,           -- interno | confidencial
  grupos        text[],         -- quién puede verlo
  valid_from    date,
  valid_to      date,           -- NULL mientras la versión esté vigente
  huella        text,           -- SHA-256 del texto extraído
  -- columnas de control del manifiesto
  acl_hash      text,           -- huella de los permisos, para detectarlos aparte
  pipeline      text,           -- parser + partición + modelo de embeddings (ej. 'v5/part-2/emb-A')
  status        text,           -- activo | reemplazado | retirado
  indexed_at    timestamptz,
  PRIMARY KEY (doc_id, version)
);
```

Tres decisiones están escondidas en esa tabla. El `doc_id` es el identificador estable que da la fuente, no la ruta del archivo: si alguien mueve `POL-FIN-012` de carpeta, no es una baja y un alta, es el mismo documento. La columna `pipeline` guarda con qué versión del extractor, de la partición y del modelo de embeddings se procesó: si cualquiera de las tres cambia, el documento está «cambiado» aunque su texto no lo esté. Y los permisos tienen su propia huella (`acl_hash`), porque un cambio de permisos no obliga a recalcular nada y se trata aparte (última sección).

*Diagrama: **Detectar altas, cambios y bajas.** A la izquierda, el listado de la fuente y el manifiesto del índice. Se comparan por `doc_id`: lo que está en la fuente y no en el manifiesto es un alta; lo que está en los dos con huella distinta es un cambio; lo que está en el manifiesto y no en la fuente es una baja. Lo que no cambió no se toca. Abajo, el freno: si las bajas superan un umbral, la tubería se detiene y avisa en lugar de borrar.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-diagrama-1))

Falta un freno. Si la fuente falla a medias y devuelve un listado incompleto, la conciliación concluirá que cientos de documentos «desaparecieron» y los borrará del índice: el asistente se quedaría sin manuales por un error de red. La regla es sencilla: si las bajas de una corrida superan un umbral (por ejemplo, más del 5 % de los documentos de la fuente, un valor de ejemplo que cada equipo ajusta), la tubería no aplica nada y llama a una persona.

## Duplicados y versiones: la política vieja que sigue respondiendo

La política de reembolsos `POL-FIN-012` tiene dos versiones. La 3 estuvo vigente del 15 de enero de 2026 al 31 de enero de 2027: «El centro de atención aprueba reembolsos por cobro duplicado de hasta 50 USD». La 4 rige desde el 1 de febrero de 2027: hasta 100 USD, con el motivo registrado, y nota de crédito en la factura siguiente para los pequeños comercios. Si el índice conserva las dos sin saber cuál manda, la pregunta Q-001 de Celia («¿hasta qué monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorización a finanzas?») compite entre un fragmento de la 3 y uno de la 4, y gana el que se parezca más a la pregunta, no el que esté vigente. Eso fue lo que pasó el 1 de marzo.

Primero, los **duplicados** (*duplicates*), que son otra cosa. Un duplicado exacto (la misma política guardada en tres carpetas) se detecta con la misma huella del contenido: se indexa una vez y la fila canónica anota en qué fuentes aparece (`also_in`). Los casi duplicados (una copia con un párrafo distinto) se detectan comparando huellas de pedazos de texto (técnicas como MinHash) y se resuelven con una persona que decide cuál es la fuente de verdad: la tubería no puede saber qué copia es la oficial. Un duplicado que se cuela hace que dos fragmentos idénticos ocupen dos de los cinco lugares que llegan al modelo.

Las **versiones** (*versions*) se manejan con una de tres políticas, que dependen de si alguien necesita preguntar por el pasado:

- **Reemplazar**: al llegar la versión nueva se borran los fragmentos de la vieja. Es lo más simple y evita la mayoría de los errores. No sirve si hay que responder «qué regla regía el 20 de enero».
- **Conservar con vigencia** (*validity period*): cada versión es una fila con `valid_from` y `valid_to`, y la búsqueda filtra por fecha. Lo que se consulta «hoy» ve solo la versión vigente; el auditor puede preguntar por una fecha pasada.
- **Conservar todo sin filtrar**: es el prototipo. Es la peor de las tres: el sistema no sabe de fechas.

El filtro de vigencia es una condición más de la búsqueda, igual que el permiso del capítulo 13, y va dentro de la consulta, no después: `valid_from <= :fecha AND (valid_to IS NULL OR :fecha <= valid_to)`. Las columnas `valid_from` y `valid_to` se copian del documento a cada fila de `chunks`, igual que `clasificacion` y `grupos`, para filtrar sin un JOIN. Para la mayoría de los documentos de la empresa ficticia basta reemplazar; `POL-FIN-012` y las demás políticas de finanzas conservan sus versiones con vigencia, porque la auditora interna puede preguntar qué regla se aplicó a un reembolso de enero. La versión también viaja en la cita (capítulo 11): «POL-FIN-012, versión 4, sección 2».

*Diagrama: **Dos versiones de la misma política, con vigencia.** Una línea de tiempo con la versión 3 (del 15-01-2026 al 31-01-2027, 50 USD) y la versión 4 (desde el 1-02-2027, 100 USD y nota de crédito para comercios). Arriba, una consulta de hoy (1 de marzo de 2027): el filtro de vigencia deja pasar solo la versión 4. Abajo, una consulta sobre el 20 de enero de 2027: deja pasar solo la versión 3. Sin el filtro, ganaría el fragmento más parecido a la pregunta.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-diagrama-2))

> **Laboratorio interactivo: La política vieja: actualiza el documento con y sin control de versiones y mira qué responde el asistente**
>
> Elige cómo se actualizó el índice y haz las tres preguntas. Con «agregar sin quitar» (el prototipo) verás que Q-001 responde 50 USD. Pasa a «reemplazar» y haz la pregunta sobre el 20 de enero: ahora acierta hoy y falla ayer. Con «vigencia y filtro» acierta las tres. ¿Qué pregunta acierta «agregar sin quitar» solo por casualidad?
>
> Ilustrativo: los vectores son de cinco números hechos a mano (reembolso, cobro duplicado, monto, comercios, motivo y comprobante) y el parecido es el coseno, calculado aquí. El asistente simulado sigue una regla fija: responde con el monto del fragmento mejor puntuado, o dice que no lo encuentra.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-lab-1

### Práctica (en la terminal): Detectar cambios por huella y filtrar por vigencia

Vas a simular una corrida de la ingesta con el minicorpus del curso (la búsqueda usa TF-IDF, *term frequency-inverse document frequency*: frecuencia de términos por frecuencia inversa de documentos): una huella por documento contra el manifiesto, y después la pregunta Q-001 contra un índice con las dos versiones de `POL-FIN-012`, con y sin filtro de vigencia. Necesitas Python 3.10 o superior. Crea una carpeta y un entorno virtual:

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

Guarda este programa como `cambios_y_versiones.py`:

```
"""Indice vivo: detectar altas, cambios y bajas por huella, y responder con la version vigente.
Solo biblioteca estandar y scikit-learn. Datos sinteticos del minicorpus del curso."""
import hashlib
from datetime import date

from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# ---------- 1. Lo que dice la fuente hoy y lo que recuerda el indice ----------
FUENTE_HOY = {
    "POL-FIN-012": "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado; "
                   "los mayores los aprueba finanzas con el comprobante del cobro. Para pequenos comercios, el reembolso "
                   "se hace como nota de credito en la factura siguiente, con el mismo tope.",
    "POL-FIN-020": "Cargos por reconexion: Hogar basico 5 USD, Hogar plus 5 USD, Comercio 12 USD. Plazo: 24 h despues del pago.",
    "MAN-AT-021": "Guia de atencion de reclamos: abre un ticket, explica el plazo y registra el motivo.",
    "MAN-AT-130": "Guia de cierre de tickets: confirma con la clienta y cierra el ticket con la solucion aplicada.",
}
huella = lambda texto: hashlib.sha256(texto.encode("utf-8")).hexdigest()[:12]
# El manifiesto: lo que quedo guardado la ultima vez que corrio la ingesta (id -> huella).
MANIFIESTO = {
    "POL-FIN-012": huella("El centro de atencion aprueba reembolsos por cobro duplicado de hasta 50 USD; los mayores los aprueba finanzas."),
    "POL-FIN-020": huella(FUENTE_HOY["POL-FIN-020"]),
    "MAN-AT-021": huella(FUENTE_HOY["MAN-AT-021"]),
    "MAN-TEC-060": huella("Procedimiento retirado de la wiki."),
}
altas = [d for d in FUENTE_HOY if d not in MANIFIESTO]
bajas = [d for d in MANIFIESTO if d not in FUENTE_HOY]
cambios = [d for d in FUENTE_HOY if d in MANIFIESTO and huella(FUENTE_HOY[d]) != MANIFIESTO[d]]
sin_cambio = [d for d in FUENTE_HOY if d in MANIFIESTO and d not in cambios]
print("== 1. Que cambio en la fuente")
print("  altas      :", altas)
print("  cambios    :", cambios)
print("  bajas      :", bajas)
print("  sin cambio :", sin_cambio, "(no se vuelven a procesar)")

# ---------- 2. Dos versiones del mismo documento en el indice ----------
FRAGMENTOS = [
    # (id del fragmento, documento, version, vigente desde, vigente hasta, texto)
    ("POL-FIN-012@v3#1", "POL-FIN-012", 3, date(2026, 1, 15), date(2027, 1, 31),
     "Politica de reembolsos. El centro de atencion aprueba reembolsos por cobro duplicado de hasta 50 USD; "
     "los mayores los aprueba finanzas."),
    ("POL-FIN-012@v4#1", "POL-FIN-012", 4, date(2027, 2, 1), None,
     "Politica de reembolsos. El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el "
     "motivo registrado; los mayores los aprueba finanzas con el comprobante del cobro. Para pequenos comercios, "
     "el reembolso se hace como nota de credito en la factura siguiente, con el mismo tope."),
    ("POL-FIN-020@v1#1", "POL-FIN-020", 1, date(2026, 3, 1), None, FUENTE_HOY["POL-FIN-020"]),
    ("MAN-AT-021@v2#1", "MAN-AT-021", 2, date(2026, 6, 1), None, FUENTE_HOY["MAN-AT-021"]),
]
PREGUNTA = "Hasta que monto puedo aprobar un reembolso por cobro duplicado sin pedirle autorizacion a finanzas?"
HOY = date(2027, 3, 1)

vec = TfidfVectorizer(sublinear_tf=True).fit([f[5] for f in FRAGMENTOS] + [PREGUNTA])
M = vec.transform([f[5] for f in FRAGMENTOS])
puntajes = cosine_similarity(vec.transform([PREGUNTA]), M)[0]

def mejor(indices, etiqueta):
    i = max(indices, key=lambda k: puntajes[k])
    f = FRAGMENTOS[i]
    print(f"  {etiqueta:<36} -> {f[0]}  (puntaje {puntajes[i]:.3f})  responde: {'50' if 'hasta 50' in f[5] else '100'} USD")

print("\n== 2. Q-001 con las dos versiones en el indice (hoy es", HOY.isoformat() + ")")
todos = list(range(len(FRAGMENTOS)))
mejor(todos, "sin control de versiones")
vigentes = [i for i, f in enumerate(FRAGMENTOS) if f[3] <= HOY and (f[4] is None or HOY <= f[4])]
mejor(vigentes, "filtrando por vigencia (hoy)")
ayer = date(2027, 1, 20)
vig_ayer = [i for i, f in enumerate(FRAGMENTOS) if f[3] <= ayer and (f[4] is None or ayer <= f[4])]
mejor(vig_ayer, "filtrando por vigencia (20-01-2027)")
print("  puntajes:", {FRAGMENTOS[i][0]: round(float(puntajes[i]), 3) for i in todos})
print("  el filtro en SQL, sobre las columnas de chunks: valid_from <= :fecha AND (valid_to IS NULL OR :fecha <= valid_to)")
```

Córrelo:

```
# Windows
python cambios_y_versiones.py

# macOS y Linux
python3 cambios_y_versiones.py
```

1. Cambia `HOY` a `date(2027, 1, 20)` y mira qué responde con el filtro.
2. Edita el texto de `POL-FIN-020` en `FUENTE_HOY` (cambia «5 USD» por «6 USD») y vuelve a correr: mira en qué lista aparece.
3. Borra de `FUENTE_HOY` tres de los cuatro documentos y piensa qué haría el freno de bajas.

**Qué observar:** la primera parte da un alta (`MAN-AT-130`), un cambio (`POL-FIN-012`) y una baja (`MAN-TEC-060`), y deja sin tocar los dos documentos que no cambiaron. La segunda parte reproduce el error del prototipo: sin control de versiones gana `POL-FIN-012@v3#1` (puntaje 0,175) y responde 50 USD; con el filtro de vigencia de hoy gana la versión 4 (0,150) y responde 100 USD; con el del 20 de enero de 2027 vuelve la versión 3. El puntaje más alto era el de la versión vieja: la búsqueda no sabe de fechas, por eso la fecha hay que ponerla en el filtro. Los puntajes de TF-IDF son bajos porque se calculan sobre muy poco texto; importa el orden.

## Ingesta incremental y reprocesos completos

La **ingesta incremental** procesa solo lo que cambió. Cada documento pasa por una cola, y cada corrida debe poder repetirse sin efectos dobles (es **idempotente**, *idempotent*): si la tubería se cae a la mitad y se reinicia, el resultado es el mismo. Para lograrlo, dos reglas. Los identificadores de fragmento son deterministas (`POL-FIN-012@v4#3`, no un número aleatorio), así que procesar dos veces el mismo documento reescribe las mismas filas. Y el reemplazo de un documento ocurre en **una sola transacción**: se borran los fragmentos de la versión vieja y se insertan los de la nueva, de modo que el asistente nunca ve «los dos» ni «ninguno».

```
BEGIN;
DELETE FROM chunks WHERE doc_id = 'MAN-AT-021';       -- los fragmentos de la versión anterior
INSERT INTO chunks (doc_id, version, texto, contexto, embedding, tsv, clasificacion, grupos, valid_from, valid_to)
VALUES (...);                                          -- los nuevos
UPDATE documentos SET status = 'reemplazado', valid_to = CURRENT_DATE WHERE doc_id = 'MAN-AT-021' AND version = 1;
INSERT INTO documentos (...) VALUES ('MAN-AT-021', 2, ..., NULL, 'activo');
COMMIT;
```

Los fragmentos viven en la tabla `chunks` del capítulo 7 (particionada por clasificación, con la vigencia y los grupos copiados del documento), con tres estructuras sobre la misma fila: la fila con el texto, un índice HNSW (*Hierarchical Navigable Small World*, el índice de vecinos aproximados del capítulo 7) sobre el vector y un índice GIN (*Generalized Inverted Index*) sobre el texto completo:

```
-- chunks: la tabla del capítulo 7
CREATE INDEX chunks_hnsw ON chunks USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX chunks_tsv  ON chunks USING gin (tsv);
```

Un **reproceso completo** (*full reprocess*) es lo contrario: volver a procesar todo, con sus 1.200 documentos y sus 52.000 fragmentos. No se hace por costumbre; hay cuatro causas legítimas: se cambió el extractor, la regla de partición o el modelo de embeddings (la columna `pipeline` del manifiesto avisa); se agregó un campo de metadatos que antes no existía; se descubrió que parte del índice está corrupta o desincronizada de la fuente; o se quiere verificar, de vez en cuando, que el índice y la fuente coinciden (la conciliación completa). Cuánto tarda depende de tu hardware: mide los fragmentos por segundo en una corrida chica y divide 52.000 entre ese número antes de prometerle una ventana a nadie.

Las corridas fallan por documento, no por lote: un PDF que el extractor no puede leer no debe detener los otros 1.199. El documento fallido queda con `status = 'error'` y su motivo en una cola de revisión, y mientras tanto sigue sirviendo la versión anterior si la había.

## Reindexar sin cortar: índice azul y verde (*blue-green*) y cambio de alias

Hay cambios que no se pueden aplicar fila por fila. Si se reemplaza el modelo de embeddings, los vectores nuevos viven en otro espacio (y pueden tener otra dimensión): no se mezclan con los viejos en el mismo índice, porque la distancia entre un vector del modelo A y uno del modelo B no significa nada. Lo mismo vale para una regla de partición distinta: los fragmentos ya no son los mismos. La salida es construir un **índice nuevo** al lado del que está sirviendo y cambiar cuando esté listo. La técnica se llama **azul y verde** (*blue-green*): el azul es el que está en producción y el verde, el que se construye.

El mecanismo que lo hace limpio es el **alias** (*alias*): un nombre estable que apunta a un índice concreto. La aplicación siempre consulta `knowledge-main` (en PostgreSQL, la vista `knowledge_main`); detrás, ese nombre apunta a `chunks_v1` (azul) y, cuando el verde está listo, pasa a apuntar a `chunks_v2`. En PostgreSQL, el alias puede ser una vista que se reemplaza (`CREATE OR REPLACE VIEW knowledge_main AS SELECT * FROM chunks_v2`, dentro de una transacción); los motores dedicados lo traen de fábrica: los alias de colección de Qdrant cambian de forma atómica, así que ninguna petición en curso se ve afectada, y OpenSearch tiene alias de índice.

*Diagrama: **Índice azul y verde con cambio de alias.** Cinco pasos. Uno: la aplicación consulta el alias `knowledge-main`, que apunta al índice azul. Dos: se construye el verde en paralelo (con el modelo o la partición nuevos) mientras los cambios y los borrados que llegan se aplican a los dos. Tres: se evalúa el verde contra el `conjunto-dorado-v1` y se compara con el azul. Cuatro: si la evaluación aprueba, el alias pasa al verde en una sola operación. Cinco: el azul se conserva unos días para volver atrás y después se borra.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-diagrama-3))

El detalle que más se olvida: **mientras se construye el verde, el mundo sigue cambiando**. Los documentos que cambian durante la construcción deben aplicarse también al verde (con un registro de cambios que se reproduce al final, o escribiendo en los dos), y los **borrados** más todavía: un pedido de borrado que llega a mitad de una reindexación se aplica a los dos índices, o el verde nacerá con los datos que el azul ya perdió. Hay otro costo evidente: durante la convivencia, los vectores ocupan el doble (con 1.024 dimensiones en `float32`, 213 MB por índice, unos 426 MB entre los dos, más el grafo). En una base propia, crear el índice HNSW del verde con `CREATE INDEX CONCURRENTLY` evita bloquear las escrituras, como recomienda la documentación de pgvector.

La puerta de entrada al verde es la evaluación, no la corazonada: «ninguna mejora entra sin que el conjunto dorado diga que mejoró y que nada empeoró» (capítulo 3). Un cambio de modelo de embeddings que deja el recall@5 por debajo del 0,87 de la v5 no pasa, por prometedor que sea. El azul se conserva unos días: volver atrás es mover el alias otra vez.

## Borrar de verdad: fragmentos, vectores, cachés, registros y respaldos

Borrar un dato de un RAG no es una instrucción, es una lista de lugares. Este capítulo trata los que son del **índice**; la lista completa de copias de un dato personal (documento, fragmentos, vectores, texto completo, trazas, caché semántica y respaldo), con quién borra cada una y en cuánto tiempo, es del [capítulo 14](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html), y ese capítulo trata los derechos de las personas. Aquí interesa cómo se borra bien en el índice, con el caso que lo motivó.

El lunes 10 de mayo de 2027, Fabián Lugo, un cliente ficticio (número `CLI-104233`), pidió que se borraran sus datos. Aparecían, por error, en `MAN-AT-087` («Casos resueltos de facturación», de `kb-manuales-atencion`): un caso copiado de un ticket real traía su nombre, su dirección, su teléfono y su número de cliente. En el índice, esos datos estaban en tres fragmentos (`MAN-AT-087#07`, `#08` y `#09`), cada uno con su vector en el HNSW y su texto en el índice de texto completo. Tres reglas ordenan el borrado.

**Primero la fuente.** Si se borran los fragmentos pero el documento de la fuente sigue igual, la ingesta de esa noche detecta una diferencia entre la fuente y el manifiesto y los vuelve a crear: el borrado se deshace solo. Celia, como dueña de la fuente, corrige `MAN-AT-087` (versión 2, sin los datos de Fabián) y la tubería, al detectar el cambio, reemplaza los fragmentos. Corregir la fuente es la solución; borrar del índice sin corregir la fuente es un parche que dura hasta la próxima corrida.

**La unidad de borrado es el documento, no el vector.** Se borra por `doc_id` o por filtro de metadatos, nunca buscando «el vector que se parece». Los identificadores deterministas (`MAN-AT-087#07`) permiten saber exactamente qué filas se borraron y dejarlas en una **lista de exclusión**: los identificadores borrados (no los datos de la persona) que se vuelven a borrar si algún día se restaura una copia vieja.

**Lo derivado también cuenta.** Si la partición usa recuperación con contexto (capítulo 5), cada fragmento lleva una frase generada que lo sitúa, y esa frase puede repetir el nombre del cliente. Si vive en la misma fila, se borra con ella; si se guardó en otra tabla, hay que incluirla. Lo mismo vale para resúmenes y entidades extraídas para un grafo (capítulo 12).

Una distinción útil: la **baja operativa** (alguien retiró un documento de la fuente) puede tener una ventana de gracia de unos días, por si fue un error; el **borrado por privacidad** no la tiene. Las dos pasan por el mismo código, con una bandera distinta.

## Vectores borrados que siguen ahí: borrado lógico, compactación y prueba de borrado

Aquí está la trampa. Después de un `DELETE`, ninguna búsqueda devuelve la fila, y eso hace pensar que se borró. En la mayoría de los sistemas, no es así: el borrado es **lógico** (*soft delete*): la fila se marca como muerta y se limpia después, en una **compactación** (*compaction*).

PostgreSQL lo explica en su documentación de `VACUUM`: en operación normal, las filas borradas o reemplazadas no se eliminan físicamente de su tabla, y permanecen hasta que se ejecuta un `VACUUM`. Las entradas del índice HNSW y del índice GIN que apuntaban a esa fila también siguen ahí hasta esa limpieza. Y el `VACUUM` automático (`autovacuum`) tarda más de lo que se espera: se dispara cuando las filas muertas superan un umbral de 50 filas más el 20 % de la tabla, que son los valores por omisión. En una tabla de 52.000 fragmentos eso son unas 10.450 filas muertas: borrar 3 fragmentos, o 300, no lo dispara. El borrado de Fabián tiene que forzar la limpieza a mano. Otros motores siguen el mismo patrón: Qdrant, al borrar un punto, solo lo marca, y un optimizador (*vacuum optimizer*) lo elimina después; SQLite FTS5 documenta que las entradas viejas del índice de texto permanecen en el archivo hasta que las eliminan las operaciones de fusión, y que quien tenga acceso al archivo puede reconstruir el contenido de las filas borradas.

*Diagrama: **El recorrido del borrado en el índice.** Una fila de `chunks` tiene tres presencias: el texto en la tabla, el vector en el HNSW y las palabras en el GIN. El `DELETE` las deja invisibles para las búsquedas, pero siguen físicamente (columna central). Un `VACUUM` elimina las entradas muertas de las tres; reconstruir los índices (`REINDEX`, o el índice azul y verde del capítulo) las vuelve a crear solo con filas vivas. Solo después de ese paso un dato está fuera del índice. Abajo, lo que el índice no controla: trazas, caché y respaldos, que son del capítulo 14.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-diagrama-4))

Dos cosas que conviene saber. En pgvector, la documentación avisa de que el `VACUUM` puede tardar con índices HNSW y recomienda reconstruir primero el índice (`REINDEX INDEX CONCURRENTLY`) y después ejecutar el `VACUUM` de la tabla. Y limpiar el índice no equivale a borrar los bytes del disco: un `VACUUM` libera el espacio para reutilizarlo, mientras que `VACUUM FULL` reescribe la tabla en un archivo nuevo. Lo que queda cubierto por el disco, el registro de escritura anticipada (*write-ahead log*) y los respaldos se resuelve con cifrado en reposo y con la retención de los respaldos; esta sección trata lo que el índice puede garantizar.

La **prueba de borrado** (*deletion test*) es lo que convierte la promesa en evidencia. Consiste en buscar los datos de la persona de las mismas maneras que los buscaría cualquiera, y por dentro: una búsqueda por palabras con su nombre, su número de cliente, su teléfono y su factura; una búsqueda vectorial con el texto de uno de los fragmentos borrados (ninguno de los cinco primeros debe ser suyo); y un recuento directo en la tabla, junto con las filas muertas que quedan (`n_dead_tup` en `pg_stat_user_tables`). Si la prueba usa los datos de la persona, esos datos no pueden vivir en el conjunto dorado, porque lo contaminarían: la prueba lee los términos de la ficha del pedido, que tiene acceso restringido, y se ejecuta con ellos.

> **Laboratorio interactivo: Borra a Fabián del índice: elige qué pasos haces y mira qué devuelve cada búsqueda y qué queda en el disco**
>
> Marca los pasos uno por uno. Empieza solo con el DELETE de los fragmentos y pulsa «Pasar la noche»: la ingesta los vuelve a crear. Ahora corrige la fuente primero. Después agrega el VACUUM y mira cómo cambia la columna «en el disco». ¿Qué paso falta si la prueba de borrado aprueba pero el espacio sigue ocupado?
>
> Ilustrativo: modela el mecanismo del capítulo (borrado lógico, `VACUUM`, reconstrucción y la ingesta que vuelve a crear lo que la fuente todavía tiene). Las trazas, la caché y los respaldos no están aquí: son del capítulo 14.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-lab-2

### Práctica (en la terminal): Invisible no es lo mismo que desaparecido: un borrado en un índice de texto y en uno de vectores

Esta práctica usa SQLite con su búsqueda de texto completo (*full-text search*, extensión FTS5, que ya viene con Python) como índice de texto, y Qdrant en memoria como índice de vectores. No es PostgreSQL, pero el mecanismo de «marcar ahora, limpiar después» es el mismo y se puede mirar con los bytes del archivo. Usa el entorno virtual de la práctica anterior e instala dos bibliotecas:

```
# Windows
pip install scikit-learn qdrant-client

# macOS y Linux
pip install scikit-learn qdrant-client
```

Guarda este programa como `borrado_indice.py`. Los datos del cliente son inventados:

```
"""Borrado en el indice: invisible no es lo mismo que desaparecido.
SQLite FTS5 hace de indice de texto completo; Qdrant en memoria hace de indice de vectores.
Datos sinteticos (el cliente Fabian Lugo es ficticio)."""
import os
import sqlite3

from qdrant_client import QdrantClient, models
from sklearn.feature_extraction.text import HashingVectorizer

RUTA = "indice_demo.db"
for sufijo in ("", "-journal", "-wal", "-shm"):
    if os.path.exists(RUTA + sufijo):
        os.remove(RUTA + sufijo)

FRAGMENTOS = [
    ("MAN-AT-087#07", "MAN-AT-087", "Caso 14. Cliente Fabian Lugo, numero CLI-104233, Calle Ejemplo 45, telefono 555-0142. "
                                     "Reclamo un cobro duplicado en la factura FAC-2027-004512."),
    ("MAN-AT-087#08", "MAN-AT-087", "Fabian Lugo confirmo los dos cobros del 20 de enero de 2027. El agente aprobo un reembolso de 38 USD, "
                                     "dentro del tope de 50 USD vigente entonces."),
    ("MAN-AT-087#09", "MAN-AT-087", "Se aviso por telefono al 555-0142. El cliente CLI-104233 quedo conforme y el ticket se cerro."),
    ("MAN-AT-021#01", "MAN-AT-021", "Guia de reclamos: abre un ticket, explica el plazo del reembolso y registra el motivo."),
    ("POL-FIN-012#01", "POL-FIN-012", "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado."),
    ("MAN-AT-087#02", "MAN-AT-087", "Caso 2. Cliente de Hogar plus, cobro duplicado resuelto en una llamada, reembolso de 20 USD."),
]
SENALES = [b"lugo", b"104233", b"555", b"0142"]  # tal como las guarda un indice que pasa todo a minusculas

def bytes_en_el_archivo():
    with open(RUTA, "rb") as f:
        datos = f.read().lower()
    return {s.decode(): datos.count(s) for s in SENALES}

def buscar(db, termino):
    return [r[0] for r in db.execute("SELECT id FROM chunks WHERE chunks MATCH ?", (termino,))]

db = sqlite3.connect(RUTA)
db.execute("CREATE VIRTUAL TABLE chunks USING fts5(id UNINDEXED, doc UNINDEXED, texto)")
db.executemany("INSERT INTO chunks(id, doc, texto) VALUES (?,?,?)", FRAGMENTOS)
db.commit()
print("== 0. Indexado")
print("  busca 'lugo'      ->", buscar(db, "lugo"))
print("  veces que sus datos aparecen en el archivo:", bytes_en_el_archivo())

# El pedido: se borran los fragmentos que traen sus datos.
db.execute("DELETE FROM chunks WHERE id IN ('MAN-AT-087#07','MAN-AT-087#08','MAN-AT-087#09')")
db.commit()
print("\n== 1. Despues del DELETE (borrado logico)")
print("  busca 'lugo'      ->", buscar(db, "lugo"))
print("  busca '104233'    ->", buscar(db, "104233"))
print("  veces que sus datos aparecen en el archivo:", bytes_en_el_archivo())

db.execute("INSERT INTO chunks(chunks) VALUES('optimize')")
db.commit()
print("\n== 2. Despues de 'optimize' (compactar el indice de texto)")
print("  veces que sus datos aparecen en el archivo:", bytes_en_el_archivo())

db.execute("VACUUM")
db.commit()
print("\n== 3. Despues de VACUUM (reescribir el archivo)")
print("  veces que sus datos aparecen en el archivo:", bytes_en_el_archivo())
db.close()

# ---------- El indice de vectores ----------
vec = HashingVectorizer(n_features=64, alternate_sign=False, norm="l2")
cliente = QdrantClient(":memory:")
cliente.create_collection("knowledge", vectors_config=models.VectorParams(size=64, distance=models.Distance.COSINE))
cliente.upsert("knowledge", points=[
    models.PointStruct(id=i, vector=vec.transform([t]).toarray()[0].tolist(), payload={"chunk": c, "doc": d})
    for i, (c, d, t) in enumerate(FRAGMENTOS, start=1)])
pregunta = vec.transform(["cobro duplicado de Fabian Lugo con la factura FAC-2027-004512"]).toarray()[0].tolist()

def top3():
    return [p.payload["chunk"] for p in cliente.query_points("knowledge", query=pregunta, limit=3).points]

print("\n== 4. Vectores")
print("  antes del borrado, los 3 mas cercanos:", top3())
cliente.delete("knowledge", points_selector=models.FilterSelector(filter=models.Filter(must=[
    models.FieldCondition(key="chunk", match=models.MatchAny(any=["MAN-AT-087#07", "MAN-AT-087#08", "MAN-AT-087#09"]))])))
print("  despues del borrado, los 3 mas cercanos:", top3())
print("  puntos que quedan:", cliente.count("knowledge").count)

# ---------- La prueba de borrado ----------
db = sqlite3.connect(RUTA)
terminos = ["lugo", "104233", "555", "0142", "004512"]
print("\n== 5. Prueba de borrado: ninguna busqueda devuelve sus datos")
fallas = 0
for t in terminos:
    texto = buscar(db, t)
    if texto:
        fallas += 1
    print(f"  texto completo, '{t}': {texto}")
print("  vectores:", [c for c in top3() if c in ("MAN-AT-087#07", "MAN-AT-087#08", "MAN-AT-087#09")])
print("  RESULTADO:", "FALLA" if fallas else "APROBADA")
db.close()
for sufijo in ("", "-journal"):
    if os.path.exists(RUTA + sufijo):
        os.remove(RUTA + sufijo)
```

Córrelo:

```
# Windows
python borrado_indice.py

# macOS y Linux
python3 borrado_indice.py
```

1. Mira las cuatro líneas de «veces que sus datos aparecen en el archivo» en cada etapa.
2. Agrega `db.execute("INSERT INTO chunks(chunks, rank) VALUES('secure-delete', 1)")` justo después de crear la tabla y vuelve a correr: es la opción de FTS5 que elimina las entradas del índice al borrar.
3. Cambia la lista del `DELETE` para que falte `MAN-AT-087#09` y mira qué dice la prueba de borrado.

**Qué observar:** después del `DELETE`, las búsquedas de `lugo` y `104233` no devuelven nada (la etapa 1 parece un borrado completo), pero el archivo todavía contiene sus datos (el recuento de `lugo` sigue en 2 y el de `104233` pasa de 2 a 3). Tampoco desaparecen con `optimize`: compactar el índice de texto reorganiza los segmentos pero deja las páginas viejas en el archivo. Solo tras `VACUUM`, que reescribe el archivo, los cuatro recuentos llegan a 0. En el índice de vectores, la búsqueda de los tres más cercanos pasa de `['MAN-AT-087#07', 'POL-FIN-012#01', 'MAN-AT-087#02']` a `['POL-FIN-012#01', 'MAN-AT-087#02', 'MAN-AT-021#01']` y quedan 3 puntos de 6. La prueba con `lugo`, `104233`, `555`, `0142` y `004512` aprueba. Con la opción `secure-delete` (paso 2), el recuento de `104233` ya no sube a 3 después del `DELETE`, pero los cuatro recuentos siguen en 2 hasta el `VACUUM`: el texto de la fila sigue en las páginas libres del archivo. Si dejas `MAN-AT-087#09` fuera del `DELETE` (paso 3), la prueba marca `FALLA` y muestra que `104233`, `555` y `0142` todavía devuelven ese fragmento. Los recuentos exactos pueden variar un poco con la versión de SQLite.

## Permisos que cambian: un empleado que cambia de área o se va

Hasta aquí cambiaban los documentos. También cambian las personas, y eso mueve los permisos. Dos cosas distintas pueden cambiar. Una es **el documento**: alguien mueve un manual a una carpeta más restringida y su lista de control de acceso (*access control list*, ACL) cambia. La otra es **la persona**: cambia de área o se va, y sus grupos cambian. El capítulo 13 explica cómo se filtra en la búsqueda; aquí interesa el mantenimiento del índice.

El cambio de ACL de un documento no necesita reprocesar nada: el texto, la partición y los vectores siguen valiendo. Es una actualización de metadatos de todos los fragmentos del documento, y por eso puede correr con frecuencia sin costo:

```
UPDATE chunks SET grupos = ARRAY['grp-tecnicos','grp-atencion'] WHERE doc_id = 'MAN-TEC-044';
```

La plataforma sincroniza las ACL cada 15 minutos (`acl_sync: every_15_minutes`, la configuración de partida del piloto), y se detecta con la huella `acl_hash` del manifiesto, aparte de la del contenido. Si la fuente emite eventos, conviene suscribirse y no esperar al reloj.

Lo que cambia de la persona no está en el índice: sus grupos viajan con cada pregunta, tomados de la identidad de esa sesión. Ahí es donde el lunes 3 de mayo de 2027 se vio la ventana. La última sincronización, a las 8:45, todavía lo incluía en `grp-ai-piloto`. A las 9:00 se dio de baja a Horacio Benítez, contratista de sistemas del grupo piloto. La plataforma revoca su clave de modelos al instante (como cuenta el [capítulo 6 de Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/06-credenciales-por-empleado.html)). Pero una sesión que ya tenía un token vigente, y un índice que todavía creía que Horacio estaba en `grp-ai-piloto`, podían servirle `kb-arquitectura` hasta la siguiente sincronización, a las 9:15: un hueco de hasta 15 minutos. Se cierra de tres maneras, y se usan las tres: sincronizar con más frecuencia o por eventos las bajas, que son lo urgente; revocar el acceso de la persona en su origen, de modo que no pueda ni preguntar; y **confirmar el permiso al devolver**: antes de entregar los fragmentos, la plataforma consulta a la identidad si la persona sigue teniendo el grupo.

*Diagrama: **La baja de Horacio Benítez, lunes 3 de mayo de 2027.** Una línea de tiempo con tres horas: a las 8:45, la última sincronización de permisos, que todavía lo incluye; a las 9:00, la baja: su clave se revoca al instante y ya no puede usar la puerta de modelos. En su sesión, un token vigente puede seguir abierto unos minutos. El índice conserva su copia de los permisos hasta la siguiente sincronización, a las 9:15, un hueco de hasta 15 minutos. La comprobación al devolver, en cada consulta, cierra el hueco: aunque el índice crea que Horacio puede ver `kb-arquitectura`, la identidad dice que ya no.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html#08-diagrama-5))

> **Un caso real.** Un operador de fibra hasta el hogar (*fiber to the home*, FTTH) de la región mantenía su asistente con una ingesta nocturna que solo agregaba documentos nuevos. Un día, el equipo comercial publicó una tarifa corregida con el mismo nombre de archivo; la ingesta vio un archivo conocido y lo saltó. Durante tres semanas el asistente siguió citando la tarifa vieja y un agente prometió a un cliente un descuento que ya no existía. Lo arreglaron con tres cambios: una huella del contenido en lugar del nombre del archivo, una conciliación semanal contra el listado completo de la fuente y una columna con la versión en cada cita, para que quien leyera la respuesta viera de qué versión salía.

> **En la práctica.** **Dos cambios y un pedido.** Rubén Aldana deja programada la ingesta incremental de cada noche y la conciliación completa de cada domingo, con el freno de bajas. El lunes 3 de mayo, la baja de Horacio Benítez le muestra el hueco de la sincronización de ACL y agrega la comprobación al devolver. El lunes 10 llega el pedido de Fabián Lugo, e Irene Castaño y la delegada de protección de datos le piden a Rubén una cosa concreta: que el borrado en el índice no se pueda deshacer solo. Ese mismo lunes Celia corrige la fuente (`MAN-AT-087`, versión 2, sin los datos de Fabián). El martes 11 se verifica la identidad de quien pide y se arma el inventario de copias. El miércoles 12 Rubén ejecuta los pasos en el índice: borra los fragmentos de la versión 1, fuerza el `VACUUM` y la reconstrucción de los índices, y la prueba de borrado del índice aprueba. El resto de las copias, y el cierre del pedido el viernes 4 de junio, están en el capítulo 14.

## La idea clave

Un índice vivo se mantiene con una tabla de lo que se indexó (el manifiesto), con huellas que distinguen un cambio real de uno aparente y con una conciliación que descubre las bajas. Las versiones viejas no se dejan al azar: se reemplazan o se conservan con vigencia, y la fecha va dentro de la búsqueda. Los cambios grandes se hacen en un índice verde que se evalúa antes de mover el alias, y los pedidos de borrado llegan a los dos. En el borrado, lo que no se ve no es lo que no existe: el `DELETE` oculta, el `VACUUM` o la reconstrucción eliminan, y la prueba de borrado lo demuestra. Los permisos de un documento se actualizan sin reprocesar, y los de una persona se confirman cada vez que se devuelve algo.

La práctica recomendada: **Un dato no está borrado hasta que ninguna copia lo devuelve.**

## Pruébate

### Pruébate

- **¿Por qué un documento movido de carpeta no debe tratarse como una baja y un alta?**
  Respuesta: Porque su `doc_id` es el identificador estable de la fuente, no la ruta. Si cambia solo la ruta, es el mismo documento y no hay que reprocesarlo.
- **¿Cómo se descubren las bajas y qué freno se les pone?**
  Respuesta: Conciliando el listado completo de la fuente contra el manifiesto. Si las bajas de una corrida superan un umbral, la tubería no aplica nada y avisa, porque un listado incompleto parecería una baja masiva.
- **Q-001 responde 50 USD con las dos versiones de `POL-FIN-012` en el índice. ¿Por qué y cómo se corrige?**
  Respuesta: Porque la búsqueda ordena por parecido y la versión 3 se parecía más a la pregunta. Se corrige reemplazando la versión vieja o conservándola con `valid_from` y `valid_to` y filtrando por fecha dentro de la consulta.
- **¿Por qué no se mezclan vectores de dos modelos de embeddings en el mismo índice?**
  Respuesta: Porque cada modelo tiene su propio espacio (y a veces otra dimensión): la distancia entre un vector de A y uno de B no significa nada.
- **¿Qué pasa si se borran los fragmentos de un cliente pero no se corrige el documento de la fuente?**
  Respuesta: La ingesta siguiente detecta la diferencia entre la fuente y el manifiesto y los vuelve a crear.
- **Tras un `DELETE`, ninguna búsqueda devuelve la fila. ¿Está borrada?**
  Respuesta: No necesariamente: es un borrado lógico. En PostgreSQL permanece hasta un `VACUUM` o una reconstrucción del índice, y el `autovacuum` por omisión no se dispara con tres filas en una tabla de 52.000.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el control de concurrencia multiversión (MVCC) de PostgreSQL y por qué una fila borrada deja una «tupla muerta» en lugar de desaparecer?
   Pista: busca «PostgreSQL MVCC dead tuples».
2. ¿Qué guarda el registro de escritura anticipada (*write-ahead log*, WAL) de PostgreSQL y qué significa para un dato que ya se borró de la tabla?
   Pista: busca «PostgreSQL write-ahead log contents».
3. ¿Qué es la captura de cambios de datos (*change data capture*, CDC) y qué ventaja tiene sobre un barrido periódico de la fuente?
   Pista: busca «change data capture log-based Debezium».
4. ¿Qué es un segmento de Lucene y cuándo se fusionan (*merge*) los segmentos que tienen documentos borrados?
   Pista: busca «Lucene segment merge deleted documents».
5. ¿Qué es MinHash y cómo detecta casi duplicados sin comparar todos los pares de documentos?
   Pista: busca «MinHash near duplicate detection».

## Para saber más

### Para saber más

- [pgvector](https://github.com/pgvector/pgvector) · la extensión de PostgreSQL: borrado, índices HNSW, VACUUM y construcción concurrente, en inglés
- [PostgreSQL: VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html) · qué limpia y qué no, y cuándo reescribe la tabla, en inglés
- [PostgreSQL: parámetros de autovacuum](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html) · los umbrales por omisión, en inglés
- [SQLite FTS5](https://www.sqlite.org/fts5.html) · los comandos optimize, rebuild y secure-delete, en inglés
- [Qdrant: el optimizador de vacío](https://qdrant.tech/documentation/concepts/optimizer/) · cómo y cuándo se eliminan los puntos borrados, en inglés
- [Qdrant: alias de colección](https://qdrant.tech/documentation/concepts/collections/) · el cambio atómico de alias para el azul y verde, en inglés
