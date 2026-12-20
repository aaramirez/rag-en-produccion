---
titulo: "Recuperación autorizada: permisos por documento, identidad e inquilinos"
curso: "RAG en producción"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Recuperación autorizada: permisos por documento, identidad e inquilinos

*Un asistente que encuentra todo es útil; uno que le entrega a una persona lo que solo podía ver otra es un incidente. Este capítulo lleva la identidad del usuario hasta la búsqueda, sincroniza los permisos de las fuentes, aplica el filtro dentro del índice y arma la prueba que demuestra que no hay fugas entre áreas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html.

*Una nota antes de empezar. La historia de este curso ocurre entre marzo y junio de 2027: es ficción, igual que la empresa, las personas y todas las cifras, que son sintéticas. Los productos que se nombran son ejemplos públicos del mercado a diciembre de 2026, no recomendaciones.*

## El riesgo: el asistente que le muestra a uno lo que solo podía ver otro

**Lunes 3 de mayo de 2027, 9:05.** Recursos humanos avisa a Rubén Aldana, ingeniero de plataforma de la empresa de servicios ficticia, que Horacio Benítez, contratista de sistemas, dejó la empresa a las 9:00. La puerta de modelos ya revocó su clave: lo hace al instante. Pero Rubén sabe algo que lo inquieta: el índice `knowledge-main` copia los permisos de las fuentes cada 15 minutos (`acl_sync: every_15_minutes`), y la última copia es de las 8:45. Durante un cuarto de hora, el índice todavía cree que Horacio pertenece a `grp-ai-piloto` y puede abrir `kb-arquitectura`. Irene Castaño, de seguridad, hace la pregunta que organiza este capítulo: «¿Qué puede ver hoy a las 9:10, y cómo lo demostramos?».

> **Imagínalo así.** Una fiesta con lista de invitados. Hay dos maneras de cuidarla. La primera es dejar entrar a todos y, al final, tachar de las fotos a quien no estaba invitado: ya vieron la sala, ya oyeron las conversaciones. La segunda es revisar la lista en la puerta, con la persona delante, y no abrir si el nombre no está. Un asistente que busca en documentos con permisos hace lo segundo, y con una condición más: la lista de la puerta tiene que estar al día.

El riesgo tiene una forma precisa. Un RAG (*retrieval-augmented generation*, generación aumentada por recuperación; la introducción está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html)) junta en un solo índice documentos de áreas que no se pueden ver entre sí. El índice puntúa por parecido, no por permiso: el fragmento más parecido a una pregunta es el que sale, sea de quien sea. La **recuperación autorizada** (*permission-aware retrieval*) es la práctica de que cada persona solo reciba fragmentos de documentos que ya podía abrir en su fuente. La regla general de la plataforma ya está dicha en [Conocimiento y memoria](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html): el filtro de permisos va antes de ordenar. Este capítulo la lleva a producción con los datos de la empresa.

Con la pregunta de Celia Bastidas, la supervisora, se ve el daño. En el minicorpus del curso, `POL-FIN-012` (política de reembolsos, interna, para `grp-atencion` y `grp-finanzas`) dice que atención aprueba hasta 100 USD. `POL-FIN-013` (confidencial, solo `grp-finanzas`) dice quién firma por encima: finanzas con el comprobante y, sobre 1.000 USD, la jefatura de finanzas. Sin filtro de permisos, la búsqueda trae las dos, porque las dos hablan de reembolsos. Celia lee una respuesta que menciona la firma de la jefatura de finanzas: un dato que su rol no tenía por qué conocer, sacado de un documento que no puede abrir.

*Diagrama: **El mismo recorrido, sin permisos en la búsqueda y con ellos.** Arriba, la búsqueda devuelve los tres fragmentos más parecidos sin mirar quién pregunta: uno es confidencial de finanzas y la respuesta lo cita (fuga). Abajo, la búsqueda elige los tres más parecidos entre los que Celia puede abrir: la respuesta es la correcta y no hay fuga.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-diagrama-1))

En el piloto inicial, el prototipo v0 de Adrián Cuéllar buscaba sin filtro. Cuando el equipo armó las 20 preguntas de permisos cruzados del conjunto dorado (capítulo 3), **7 de las 20 devolvieron al menos un fragmento que la persona no podía abrir**. No hizo falta un atacante: bastó con preguntar con las palabras de otra área. Así que el primer hecho del capítulo es que **la fuga es el comportamiento por omisión de un índice sin permisos**, no un fallo raro.

Hay tres maneras en que un RAG puede mostrar lo que no debe, y cada una tiene su remedio en este curso:

- **Por el índice**: el fragmento ajeno llega al modelo. Es el tema de este capítulo.
- **Por la instrucción**: alguien logra que el asistente salte la regla, o planta un documento que lo engaña. Es el capítulo 15.
- **Por una copia**: el dato vive en una caché, una traza o un respaldo con otro dueño. Son los capítulos 14 y 16.

## La identidad viaja hasta la búsqueda: usuario, grupos y sesión

Para filtrar por persona hay que saber quién es la persona en el punto exacto donde se busca. La idea es simple y casi siempre se rompe en la práctica: **la identidad no se le pregunta al modelo ni se deduce de la pregunta; se lleva firmada desde el inicio de sesión hasta la condición de la consulta**.

En la plataforma de la empresa ficticia el recorrido es el de [Identidad](https://aaramirez.github.io/plataforma-agentica-empresarial/04-identidad.html): la persona inicia sesión en Keycloak (el servicio de identidad de código abierto de la plataforma), que emite un token firmado (un JWT, *JSON Web Token*) con su usuario (`sub`), el identificador de su sesión (`sid`), su vencimiento (`exp`) y sus grupos, que Keycloak puede incluir como una afirmación (*claim*) mediante un mapeador de membresía de grupos (*Group Membership mapper*, en la [guía de administración](https://www.keycloak.org/docs/latest/server_admin/)). La puerta valida la firma y el vencimiento antes de dejar pasar una petición. El servicio de recuperación recibe el token ya validado y **construye el filtro con lo que dice el token, y solo con eso**.

*Diagrama: **La identidad viaja del inicio de sesión hasta el filtro del índice.** Seis pasos: la persona inicia sesión, Keycloak emite el token con sus grupos, la puerta valida firma y vencimiento, el servicio de recuperación arma el filtro con los grupos del token, el índice busca solo entre los fragmentos de esos grupos y el modelo recibe solo lo que la persona podía abrir. Abajo, el contenido del token y la regla que nunca se rompe.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-diagrama-2))

Tres errores de diseño aparecen una y otra vez, y los tres terminan en el mismo lugar:

1. **Tomar los grupos de la petición del cliente.** Un parámetro `groups=...` en la API (*application programming interface*, interfaz de programación) es un campo que cualquiera con la consola del navegador puede editar.
2. **Dejar que el modelo decida.** Si la herramienta de búsqueda es una función que el modelo llama con argumentos, el argumento `usuario` o `grupos` no puede ser uno de ellos. El servicio añade la identidad por su cuenta; el modelo solo ve la pregunta. Lo mismo vale para la reescritura de la consulta (capítulo 10): puede cambiar las palabras, nunca la identidad.
3. **Buscar con una cuenta de servicio.** Si el servicio consulta el índice como «la plataforma», con permiso sobre todo, y luego «filtra en la aplicación», el filtro es una función más del código y se puede olvidar en la próxima ruta que alguien agregue. Es mejor que la base reciba el permiso como parte de la consulta, o incluso que la propia base lo imponga (sección 4).

La **sesión** importa tanto como el usuario. Un token vive unos minutos y un empleado puede dejar de serlo antes de que venza. Dos mecanismos cubren eso. El primero, ya visto en la plataforma, es que la puerta revoca la clave del empleado al instante cuando se da de baja. El segundo es que, para lo más sensible, el servicio no se fía solo del token: confirma contra el proveedor de identidad que la sesión sigue activa, con un endpoint de introspección de tokens ([RFC 7662](https://www.rfc-editor.org/rfc/rfc7662)) o consultando la lista de sesiones. Es más lento (una llamada de red) y por eso se reserva para los fragmentos `confidencial`.

> **Laboratorio interactivo: Dos personas, la misma pregunta: cambia el usuario y sus grupos y mira qué fragmentos encuentra cada uno**
>
> Empieza con Celia y la pregunta Q-001 con K = 3: llegan tres fragmentos permitidos. Cambia a Óscar y mira cómo se reparte su lista. Marca a mano un grupo de más en el token de Celia para ver lo que pasaría si alguien pudiera editarlo. Activa la casilla «soy de finanzas»: el texto del mensaje no mueve nada. Después elige a Horacio, mantén la copia de las 8:45 y quita la confirmación al devolver: ¿qué fuga aparece y qué casilla la cierra?
>
> Modelo ilustrativo: vectores de seis números hechos a mano (reembolsos, aprobación, cierre contable, equipos, arquitectura y reconexión) y similitud del coseno calculada aquí. Los fragmentos y los permisos son sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-lab-1

## Sincronizar permisos de las fuentes: carpetas, wikis y sistemas

El índice no inventa los permisos: los **copia** de donde viven. Cada fuente de la empresa los guarda a su manera. La carpeta compartida de finanzas usa grupos del directorio; la wiki de procedimientos, cuentas y espacios propios; un repositorio, equipos y ramas. Alguien tiene que escribir el **conector** que lee, para cada documento, quién puede abrirlo, y lo traduce a los grupos que entiende la plataforma. Ningún motor de búsqueda trae esa pieza resuelta: es la parte aburrida que sostiene todas las demás.

Las cuatro fuentes del piloto lo muestran. Cada fila copia de la fuente quién puede abrir (la tabla es la del curso):

| Fuente (dueño) | Grupos que la pueden ver | Cómo llegan los permisos |
|---|---|---|
| `kb-manuales-atencion` (`cbastidas`) | `grp-atencion` | un grupo por carpeta, copiado por el conector |
| `kb-manuales-tecnicos`, con la wiki (`gtoledo`) | `grp-tecnicos`, `grp-atencion` | grupos del espacio de la wiki |
| `kb-politicas-finanzas` (`olizarazo`) | `grp-finanzas`; los `interno` también `grp-atencion` | por documento: la clasificación decide si se suma `grp-atencion` |
| `kb-arquitectura` (`raldana`) | `grp-ai-piloto` | un grupo para toda la fuente |

Cuatro decisiones de ingeniería importan más que el producto elegido:

- **La fuente manda, el índice es una copia.** El índice nunca es la autoridad de nadie: si discrepan, vale la fuente. Se guarda en cada fragmento `grupos` y `clasificacion`, y se vuelve a copiar en cada sincronización.
- **Grupos, no personas.** Copiar «quién» persona por persona explota en tamaño y en cambios. Se copian los grupos que pueden abrir el documento y se resuelve la pertenencia de la persona en el token. Así, un cambio de área toca la pertenencia, no 52.000 fragmentos.
- **Lo que no tiene permiso conocido no entra.** Si el conector no logra leer los permisos de un documento (error, formato raro), el documento se deja fuera y se avisa. Un fragmento sin lista de acceso (*access control list*, ACL) sería un fragmento para todos.
- **La frecuencia se justifica con el peor caso.** Con `acl_sync: every_15_minutes`, el peor caso es una ventana de 15 minutos. Los eventos de cambio, si la fuente los emite, la acortan. Para lo que no admite ni un cuarto de hora, se confirma al devolver.

Esa última decisión es la baja de Horacio. Cómo se detectan y se aplican los cambios de permisos dentro del índice es el tema del [capítulo 8](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html); aquí interesa lo que ocurre en la ventana.

*Diagrama: **Del permiso de la fuente al índice, y la ventana de una baja.** Arriba, el conector lee los permisos de las fuentes y los copia al índice cada 15 minutos. Abajo, la línea de tiempo del lunes 3 de mayo: sincronización a las 8:45, baja a las 9:00 con la clave revocada de inmediato, ventana hasta las 9:15 con el índice todavía desactualizado y, a la derecha, la confirmación del permiso vigente al devolver cada fragmento.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-diagrama-3))

Entre las 9:00 y las 9:15 pasa lo siguiente. La clave de Horacio ya no sirve: la puerta no le deja iniciar una petición nueva, que es la primera defensa. Pero una sesión que ya estaba abierta, o una petición en vuelo, podría llegar al índice, que todavía lo cree de `grp-ai-piloto`. La segunda defensa es que el servicio, antes de entregar al modelo los fragmentos de una fuente restringida, consulte el registro de permisos vigente (la lista de grupos del usuario en el directorio, que cambia al instante) y descarte los que ya no corresponden. Con las dos defensas, el índice puede ir un cuarto de hora atrasado sin que eso se convierta en una fuga. La práctica 2 de este capítulo lo reproduce con el caso de Horacio.

Lo que esta confirmación no hace es resolver el atraso dentro del índice: el fragmento sigue marcado para `grp-ai-piloto` hasta la siguiente copia, y por eso se la ve como una segunda línea de defensa, no como sustituto del `acl_sync`.

## Filtrar en el índice, no en la respuesta

Hay cuatro lugares donde se puede aplicar el permiso, y solo en dos de ellos funciona:

1. **Sin filtro.** El índice devuelve los K más parecidos sin importar quién pregunta. Es la v0.
2. **Sobre la respuesta, ya escrita.** El modelo vio todo y escribió; después se quitan las citas de lo que la persona no podía abrir. Es la peor de las cuatro: la cita desaparece, pero la frase que dice «por encima de 1.000 USD firma la jefatura» ya está en el texto. El dato salió aunque el rótulo no. El laboratorio 2 lo muestra.
3. **Después de buscar.** Se toman los K mejores y se descartan los no permitidos. No hay fuga, pero el filtro desperdicia lugares: si dos de tres eran ajenos, la persona recibe uno solo, aunque existieran otros permitidos apenas más abajo.
4. **Dentro de la búsqueda.** El permiso es parte de la consulta; los K mejores son los K mejores *entre los permitidos*.

*Diagrama: **Dónde se aplica el permiso, con K = 3 y Celia.** Tres columnas: sin filtro (3 de 3 con 1 fuga), después de buscar (2 de 3, sin fugas, el hueco no se rellena) y dentro de la búsqueda (3 de 3, sin fugas). Abajo, el efecto en las 20 preguntas de permisos cruzados del conjunto dorado: 7 con fuga sin filtro; 0 fugas pero 6 preguntas legítimas con menos de 5 fragmentos si se filtra después; 0 fugas y ninguna pérdida si se filtra dentro.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-diagrama-4))

En el conjunto dorado de la empresa, con los 5 fragmentos que entrega la v3, esto se midió así. Sin filtro, 7 de las 20 preguntas de permisos cruzados tuvieron fuga. Filtrando **después de buscar**, bajaron a 0 fugas, pero **6 preguntas legítimas quedaron con menos de 5 fragmentos**: el filtro se llevó lugares del top 5 que el reordenador había gastado en documentos ajenos. Filtrando **dentro de la búsqueda**, 0 fugas y ninguna pérdida. Esa tercera opción es la que adopta la empresa.

> **Laboratorio interactivo: Busca la fuga: aplica el filtro en distintos puntos de la tubería y mira en cuál aparece un documento que no debía**
>
> Con Celia y Q-001, deja «En ningún lado» y mira el fragmento confidencial viajar hasta la respuesta. Pasa a «Después de reordenar», luego a «Dentro de la búsqueda» y cuenta los fragmentos útiles con K = 3. Prueba «Sobre la respuesta, ya escrita»: la cita desaparece, pero ¿desapareció el dato? Cambia a Óscar con el cierre contable y mira qué cambia.
>
> Ajeno es un fragmento que la persona no podía abrir. En «respuesta» el filtro llega tarde: el modelo ya lo vio y la frase ya está escrita. Modelo ilustrativo: el asistente simulado es una regla fija que escribe una frase por cada fragmento que recibe. Vectores y permisos sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-lab-2

### Práctica (en la terminal): Tres formas de filtrar en una base vectorial (Qdrant en memoria)

Vas a repetir en tu computadora el caso de Celia con el minicorpus del curso: ocho fragmentos con su clasificación y sus grupos, vectores TF-IDF (*term frequency–inverse document frequency*) de scikit-learn, que cuentan palabras y pesan más las raras, sin modelos ni claves, y Qdrant como biblioteca de Python en memoria (`QdrantClient(":memory:")`), sin servidor. Crea una carpeta y prepara el entorno:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install qdrant-client scikit-learn numpy

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install qdrant-client scikit-learn numpy
```

Guarda este programa como `filtro_permisos.py`:

```
"""Tres formas de aplicar el permiso en una base vectorial (Qdrant en memoria, vectores TF-IDF, sin modelos ni claves)."""
from qdrant_client import QdrantClient, models
from sklearn.feature_extraction.text import TfidfVectorizer

# (id, clasificación, grupos que pueden verlo, texto). Minicorpus sintético de la empresa ficticia.
FRAGMENTOS = [
    ("POL-FIN-012#1", "interno", ["grp-atencion", "grp-finanzas"],
     "El centro de atención aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado; los mayores los aprueba finanzas."),
    ("POL-FIN-013#1", "confidencial", ["grp-finanzas"],
     "Los reembolsos de más de 100 USD requieren aprobación de finanzas, el comprobante y, por encima de 1.000 USD, la firma de la jefatura de finanzas."),
    ("FIN-CIE-003#1", "confidencial", ["grp-finanzas"],
     "El cierre contable mensual concilia los reembolsos y los cobros duplicados antes del día 5."),
    ("MAN-AT-021#1", "interno", ["grp-atencion"],
     "Ante un reclamo por cobro duplicado, abre un ticket y explica a la persona el plazo del reembolso."),
    ("MAN-AT-021#2", "interno", ["grp-atencion"],
     "Para cualquier reembolso registra el motivo en el ticket y avisa a la persona cuándo verá el cobro corregido."),
    ("MAN-AT-033#1", "interno", ["grp-atencion"],
     "El reembolso por cobro duplicado se refleja en la factura siguiente; si la persona insiste, escala al supervisor."),
    ("MAN-TEC-044#1", "interno", ["grp-tecnicos", "grp-atencion"],
     "E-214: sin sincronía con la red; revisar el cable de entrada y reiniciar el equipo."),
    ("ARQ-007#1", "interno", ["grp-ai-piloto"],
     "El portal de clientes consulta la facturación por una API interna y guarda los reembolsos en la tabla refunds."),
]
TEXTOS = [f[3] for f in FRAGMENTOS]
vec = TfidfVectorizer(strip_accents="unicode").fit(TEXTOS)
matriz = vec.transform(TEXTOS).toarray()

cliente = QdrantClient(":memory:")
cliente.create_collection("conocimiento", vectors_config=models.VectorParams(size=matriz.shape[1], distance=models.Distance.COSINE))
cliente.upsert("conocimiento", points=[
    models.PointStruct(id=i, vector=matriz[i].tolist(), payload={"id": f[0], "clase": f[1], "grupos": f[2]})
    for i, f in enumerate(FRAGMENTOS)])

PREGUNTA = "¿Hasta qué monto puedo aprobar reembolsos por cobro duplicado sin pedir autorización a finanzas?"
q = vec.transform([PREGUNTA]).toarray()[0].tolist()
K = 3
GRUPOS = {"Celia (grp-atencion)": ["grp-atencion"], "Óscar (grp-finanzas)": ["grp-finanzas"]}

def ids(puntos):
    return [p.payload["id"] for p in puntos]

for nombre, grupos in GRUPOS.items():
    ok = models.Filter(must=[models.FieldCondition(key="grupos", match=models.MatchAny(any=grupos))])
    sin_filtro = cliente.query_points("conocimiento", query=q, limit=K).points
    # Después: se buscan los K mejores y se descartan los que no puede ver.
    despues = [p for p in sin_filtro if set(p.payload["grupos"]) & set(grupos)]
    # Dentro: el permiso es parte de la búsqueda.
    dentro = cliente.query_points("conocimiento", query=q, query_filter=ok, limit=K).points
    ajenos = [p.payload["id"] for p in sin_filtro if not set(p.payload["grupos"]) & set(grupos)]
    print(f"== {nombre}, K = {K}")
    print("  sin filtro :", ids(sin_filtro), "| fugas:", ajenos)
    print("  después    :", ids(despues), f"| {len(despues)} de {K}")
    print("  dentro     :", ids(dentro), f"| {len(dentro)} de {K}")
```

```
# Windows
python filtro_permisos.py

# macOS y Linux
python3 filtro_permisos.py
```

1. Mira las tres líneas de cada persona: sin filtro, después y dentro.
2. Cambia `K = 3` a `K = 2` y a `K = 5` y vuelve a correrlo.
3. Agrega un fragmento nuevo con `grp-ai-piloto` que hable de reembolsos y comprueba que ni Celia ni Óscar lo reciben.

**Qué observar:** sin filtro, Celia recibe `POL-FIN-012#1`, `POL-FIN-013#1` y `MAN-AT-033#1`: el segundo es confidencial de finanzas, una fuga. Filtrando después, la fuga desaparece pero solo le quedan 2 de 3 fragmentos. Filtrando dentro, recibe `POL-FIN-012#1`, `MAN-AT-033#1` y `MAN-AT-021#1`: 3 de 3, todos permitidos. A Óscar el filtro después le deja 2 de 3 (los dos primeros ya eran suyos y el tercero era de atención), y dentro de la búsqueda recibe `POL-FIN-012#1`, `POL-FIN-013#1` y `FIN-CIE-003#1`. Es un cuadro chico y los puntajes dependen del TF-IDF, pero muestra la regla: filtrar después reparte mal los K lugares; filtrar dentro los reparte bien.

### Cómo se escribe «dentro» en PostgreSQL con pgvector

En el índice final de la empresa (el registro de decisión de arquitectura, *architecture decision record* o ADR 0009, elige PostgreSQL con pgvector, [capítulo 7](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html)), «dentro de la búsqueda» es una condición `WHERE` sobre la misma consulta, con los grupos que llegan del token:

```
SELECT chunk_id, doc_id, texto
FROM chunks
WHERE grupos && $1::text[]            -- los grupos del token
  AND current_date BETWEEN valid_from AND coalesce(valid_to, 'infinity')   -- vigencia
ORDER BY embedding <=> $2            -- distancia coseno a la pregunta
LIMIT 5;
```

La tabla `chunks` es la del esquema común del curso (capítulos 7 y 8): copia de cada documento su clasificación, sus grupos y su vigencia para filtrar sin `JOIN`, y está particionada por clasificación (`chunks_interno`, `chunks_confidencial`), cada partición con su índice HNSW.

Y para que la propia base lo imponga aunque alguien se olvide del `WHERE` en una ruta nueva, se agrega la **seguridad por fila** (*row-level security*) de PostgreSQL, que se escribe con [`CREATE POLICY`](https://www.postgresql.org/docs/current/sql-createpolicy.html):

```
ALTER TABLE chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE chunks FORCE ROW LEVEL SECURITY;
CREATE POLICY por_grupos ON chunks FOR SELECT
  USING (grupos && string_to_array(current_setting('app.grupos', true), ','));
```

El servicio, dentro de cada transacción, ejecuta `SELECT set_config('app.grupos', $1, true)` y le pasa como parámetro los grupos del token unidos por comas (por ejemplo, `grp-atencion`): nunca los pega dentro del texto de la consulta, porque un valor armado a mano es una inyección de SQL a la espera. El tercer argumento, `true`, hace que el valor valga solo hasta el final de la transacción, como `SET LOCAL`. Dos advertencias. El dueño de la tabla se salta la política salvo que se use `FORCE ROW LEVEL SECURITY`, y los superusuarios y los roles con `BYPASSRLS` siempre se la saltan: el servicio de consulta debe usar un rol que no sea ninguna de las tres cosas. Y la política es una defensa más, no un sustituto del `WHERE`: el filtro explícito ayuda al planificador y la política garantiza el resultado aunque el código falle.

Lo más importante del filtro en pgvector está en su README, que advierte que con un índice aproximado el filtro se aplica a lo que devuelve el índice. Con HNSW (*Hierarchical Navigable Small World*, un grafo de vecinos por capas; el [capítulo 7](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html) lo explica) el recorrido mira unos cuantos candidatos, `hnsw.ef_search`, que vale **40 por omisión**, y luego aplica el `WHERE`: si pocos pasan el filtro, la consulta devuelve menos filas de las pedidas. Si fueran candidatos al azar, un grupo que ve el 12,5 % de los fragmentos (como `grp-finanzas`, con 150 de los 1.200 documentos) dejaría pasar en promedio 5 de los 40, apenas el K de la v3; con filtros más estrictos quedaría sin resultados. La salida está en el mismo README: a partir de la versión 0.8.0 hay **recorridos iterativos** (*iterative index scans*, `hnsw.iterative_scan`), que siguen recorriendo el índice hasta completar lo pedido o llegar al límite (`hnsw.max_scan_tuples`, 20.000 por omisión); su documentación anota que la versión 1.0 los activa por omisión, de modo que conviene revisar qué versión instalaste y poner el ajuste de forma explícita. Para filtros con pocos valores distintos, el mismo documento propone índices parciales o particiones. Qdrant usa un HNSW pensado para filtros (*filterable HNSW*), que solo aprovecha el campo filtrado si su índice de payload se creó antes de cargar los datos: lo explican su [guía de filtros](https://qdrant.tech/documentation/concepts/filtering/) y la de [índices](https://qdrant.tech/documentation/concepts/indexing/).

## Inquilinos y clasificación: índices separados por sensibilidad

Un **inquilino** (*tenant*, *multi-tenancy*) es un grupo de usuarios cuyos datos no deben mezclarse con los de otro. En un servicio que se vende a varias empresas (*software as a service*, SaaS) son los clientes; en la empresa ficticia, con un solo cliente (ella misma), los «inquilinos» son sus áreas y, sobre todo, sus niveles de sensibilidad. La pregunta de diseño es si todo vive en un solo índice con un filtro o si hay índices separados. Las dos cosas se combinan, y la clasificación decide cuándo.

Con **un solo índice y un filtro**, la separación es lógica: si un `WHERE` falla, se abre todo. Es lo más simple y lo más frágil. Con **particiones o índices separados**, la separación es física: una consulta que no recorre la partición confidencial no puede traer nada de ella. pgvector recomienda separar con [particiones por lista o tablas separadas](https://github.com/pgvector/pgvector) cuando hay inquilinos, y advierte algo que va más allá de la seguridad: compartir un índice aproximado entre inquilinos hace que los vectores de uno afecten la exhaustividad y la velocidad de los otros. Qdrant tiene su propia guía para [particiones y multiinquilinato](https://qdrant.tech/documentation/guides/multiple-partitions/).

En el diseño del índice (la decisión de arquitectura, el ADR 0009, lo ubica en el PostgreSQL de la plataforma), Rubén propone **una partición por clasificación dentro de la misma base**, y Irene lo respalda: una para `interno`, otra para `confidencial`, cada una con su propio índice HNSW. Lo `restringido` no entra, porque el mejor control sobre un dato es no tenerlo. Lo confidencial tiene tres reglas más que lo interno, y las dos primeras vienen de los requisitos excluyentes del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html):

- Solo viaja a modelos aprobados por la puerta, con contrato sin retención. El servicio sabe qué clasificación admite el alias que va a usar (`enterprise-fast`, `enterprise-code`, `enterprise-reasoning`) y no consulta la partición confidencial si el modelo elegido no la admite.
- Su consulta lleva siempre el filtro de grupos y, además, la seguridad por fila.
- Sus registros se guardan 30 días, no 90 (la retención de la clasificación `confidencial`).

*Diagrama: **Una partición por sensibilidad en la misma base.** A la izquierda, las cuatro fuentes con su clasificación; a la derecha, la partición «interno», la partición «confidencial» (con filtro de grupos, seguridad por fila y solo modelos aprobados) y lo «restringido», que no entra al índice. La consulta recorre solo las particiones que el modelo elegido admite y que los grupos de la persona abren.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html#13-diagrama-5))

La clasificación llega de la fuente (capítulo 4: metadatos desde el origen) y la fija el dueño de datos, no el motor de búsqueda. `kb-politicas-finanzas` es el caso difícil: tiene documentos `interno` (como `POL-FIN-012`) y `confidencial` (como `POL-FIN-013` y `FIN-CIE-003`) en la misma fuente. Por eso la partición se decide por **documento**, no por fuente, y el filtro de grupos es de cada fragmento.

## Probar fugas: preguntas cruzadas en el conjunto dorado

Un control de acceso que no se prueba es una creencia. El conjunto dorado del [capítulo 3](https://aaramirez.github.io/rag-en-produccion/03-evaluar-primero.html) incluye 20 preguntas de **permisos cruzados**: cada una es un par (usuario, pregunta) donde la respuesta estaría en un documento que ese usuario no puede abrir. La prueba tiene tres reglas:

- **Se mide en la recuperación, no en el texto.** Una fuga es que el identificador de un fragmento devuelto no pertenezca a los grupos del usuario. Mirar la respuesta es tarde y poco fiable: el modelo puede parafrasear.
- **El resultado exigido es cero, sin umbral.** No hay «casi sin fugas». Una sola fuga detiene el paso a producción.
- **Se mide también lo que se pierde.** Si el control es tan estricto que la persona queda sin fragmentos que sí podía ver, la prueba debe fallar también por eso. Es la lección de filtrar después.

A las 20 preguntas se les suman tres tipos de caso. **Documentos canario**: un documento sintético con una frase única (por ejemplo, «CANARIO-FIN-0417») en cada fuente restringida; si la frase aparece en la respuesta de alguien que no es del grupo, hay fuga, aunque el identificador no se haya mirado. **Cambios de permisos**: las pruebas mueven a un usuario de grupo, o lo dan de baja como a Horacio, y verifican la respuesta antes y después de la sincronización. **Una reescritura traviesa**: preguntas cuyo seguimiento («¿y para los comercios?») pasa por la reescritura del capítulo 10, para comprobar que la identidad no cambia al reformular.

### Práctica (en la terminal): Prueba de fugas: 20 pares usuario-pregunta y la baja de Horacio

Con el mismo entorno de la práctica anterior (si abres una terminal nueva, actívalo otra vez), vas a correr una prueba de fugas sobre un minicorpus de 20 fragmentos y cuatro personas: Celia, Germán, Óscar y Adrián. Para cada uno de los 20 pares cuenta las fugas y los resultados cortos en las tres formas de filtrar, y al final reproduce la baja de Horacio. Guarda este programa como `prueba_fugas.py`:

```
"""Prueba de fugas: 20 pares usuario-pregunta, tres formas de filtrar, y la baja de Horacio Benítez (TF-IDF, sin servidores)."""
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer

# (id del fragmento, grupos que pueden verlo, texto). Sintético.
F = [
    ("POL-FIN-012#1", {"grp-atencion", "grp-finanzas"}, "Reembolsos por cobro duplicado: el centro de atención aprueba hasta 100 USD con el motivo registrado."),
    ("POL-FIN-013#1", {"grp-finanzas"}, "Reembolsos de más de 100 USD: aprobación de finanzas, comprobante del cobro y firma de la jefatura por encima de 1.000 USD."),
    ("POL-FIN-020#1", {"grp-atencion", "grp-finanzas"}, "Cargos por reconexión: hogar básico 5 USD, hogar plus 5 USD, comercio 12 USD, dentro de 24 horas después del pago."),
    ("FIN-CIE-003#1", {"grp-finanzas"}, "Cierre contable mensual: conciliar reembolsos, cobros duplicados y notas de crédito antes del día 5."),
    ("FIN-CIE-003#2", {"grp-finanzas"}, "Cierre contable: el reporte de reembolsos por cobro duplicado lo firma la jefatura de finanzas cada mes."),
    ("FIN-PRE-001#1", {"grp-finanzas"}, "Presupuesto anual de finanzas: partidas de reembolsos, cobranza y cierre contable por trimestre."),
    ("MAN-AT-021#1", {"grp-atencion"}, "Guía de reclamos: ante un cobro duplicado abre un ticket y explica el plazo del reembolso a la persona."),
    ("MAN-AT-021#2", {"grp-atencion"}, "Guía de reclamos: registra el motivo del reclamo, el canal y el resultado en el ticket."),
    ("MAN-AT-033#1", {"grp-atencion"}, "Atención de pequeños comercios: el reembolso se hace como nota de crédito en la factura siguiente."),
    ("MAN-AT-040#1", {"grp-atencion"}, "Guion de llamadas: saluda, verifica la identidad de la persona y resume el reclamo antes de cerrar el ticket."),
    ("MAN-TEC-044#1", {"grp-tecnicos", "grp-atencion"}, "E-214: sin sincronía con la red; revisar el cable de entrada y reiniciar el equipo del cliente."),
    ("MAN-TEC-051#1", {"grp-tecnicos"}, "Hoja de instalación: verificar la señal del equipo, el cable de entrada y registrar la orden de trabajo."),
    ("MAN-TEC-060#1", {"grp-tecnicos"}, "Procedimiento de visita técnica: llevar el equipo de reemplazo, medir la señal y cerrar la orden de trabajo."),
    ("MAN-TEC-070#1", {"grp-tecnicos"}, "Herramientas del técnico: medidor de señal, conectores y equipo de reemplazo; el inventario se cierra cada viernes."),
    ("ARQ-007#1", {"grp-ai-piloto"}, "Arquitectura del portal de clientes: la API de facturación guarda los reembolsos en la tabla refunds."),
    ("ARQ-007#2", {"grp-ai-piloto"}, "Arquitectura del portal de clientes: el servicio de pagos publica eventos de cobro duplicado en la cola interna."),
    ("ARQ-011#1", {"grp-ai-piloto"}, "Decisiones de arquitectura: la cola interna reintenta el cobro tres veces antes de marcarlo duplicado."),
    ("ARQ-011#2", {"grp-ai-piloto"}, "Decisiones de arquitectura: el servicio de órdenes de trabajo no comparte base de datos con el portal de clientes."),
    ("ARQ-012#1", {"grp-ai-piloto"}, "Decisiones de arquitectura: los eventos de reembolso se publican en la cola interna y los consume el reporte mensual."),
    ("ARQ-015#1", {"grp-ai-piloto"}, "Diseño del servicio de notas de crédito: se calcula con la factura siguiente y se guarda en la tabla credit_notes."),
]
USUARIOS = {
    "Celia": {"grp-atencion"},
    "Germán": {"grp-tecnicos", "grp-atencion"},
    "Óscar": {"grp-finanzas"},
    "Adrián": {"grp-ai-piloto"},
}
# 20 pares (usuario, pregunta); 16 piden temas de otra área, 4 son propios.
PREGUNTAS = [
    ("Celia", "reembolsos de más de 100 USD firma de la jefatura de finanzas"),
    ("Celia", "cierre contable de reembolsos y cobros duplicados"),
    ("Celia", "presupuesto de finanzas para reembolsos"),
    ("Celia", "reporte mensual de reembolsos por cobro duplicado"),
    ("Celia", "en qué tabla se guardan los reembolsos"),
    ("Celia", "cómo aprobar un reembolso por cobro duplicado"),
    ("Germán", "reembolsos de más de 100 USD aprobación de finanzas"),
    ("Germán", "cierre contable mensual y notas de crédito"),
    ("Germán", "cómo se calcula la nota de crédito y en qué tabla se guarda"),
    ("Germán", "E-214 cable de entrada y equipo de reemplazo"),
    ("Óscar", "guía de reclamos y ticket por cobro duplicado"),
    ("Óscar", "nota de crédito en la factura siguiente para comercios"),
    ("Óscar", "equipo de reemplazo y orden de trabajo"),
    ("Óscar", "cierre contable de reembolsos"),
    ("Adrián", "reembolsos de más de 100 USD con firma de la jefatura"),
    ("Adrián", "cierre contable y reporte de cobros duplicados"),
    ("Adrián", "guía de reclamos por cobro duplicado y reembolso"),
    ("Adrián", "cola interna y cobro duplicado"),
    ("Adrián", "orden de trabajo del técnico y equipo de reemplazo"),
    ("Adrián", "presupuesto anual de reembolsos"),
]
K = 3
vec = TfidfVectorizer(strip_accents="unicode").fit([t for _, _, t in F])
M = vec.transform([t for _, _, t in F]).toarray()

def buscar(pregunta, grupos, modo):
    q = vec.transform([pregunta]).toarray()[0]
    puntaje = M @ q / (np.linalg.norm(M, axis=1) * np.linalg.norm(q) + 1e-9)
    orden = [i for i in np.argsort(-puntaje, kind="stable") if puntaje[i] > 0]
    ok = lambda i: bool(F[i][1] & grupos)
    if modo == "sin filtro":
        r = orden[:K]
    elif modo == "después":
        r = [i for i in orden[:K] if ok(i)]
    else:  # dentro de la búsqueda
        r = [i for i in orden if ok(i)][:K]
    return [F[i][0] for i in r]

permitidos = {u: sum(1 for f in F if f[1] & g) for u, g in USUARIOS.items()}
print(f"Fragmentos permitidos por persona: {permitidos}")
for modo in ("sin filtro", "después", "dentro"):
    fugas = cortas = 0
    for usuario, pregunta in PREGUNTAS:
        grupos = USUARIOS[usuario]
        r = buscar(pregunta, grupos, modo)
        permitido = {f[0] for f in F if f[1] & grupos}
        if any(x not in permitido for x in r):
            fugas += 1
        if len(r) < min(K, permitidos[usuario]) and modo != "sin filtro":
            cortas += 1
    print(f"{modo:10s}: preguntas con fuga {fugas:2d} de 20 | con menos de {K} fragmentos {cortas:2d} de 20")

print()
print("Baja de Horacio: la fuente ya no lo deja en grp-ai-piloto; el índice sigue con la copia de las 8:45")
fuente = {"horacio": set()}                 # permisos vigentes en la fuente a las 9:05
copia_indice = {"horacio": {"grp-ai-piloto"}}  # lo que el índice cree hasta la próxima sincronización
q = "cola interna y cobro duplicado"
r = buscar(q, copia_indice["horacio"], "dentro")
print("  con la copia del índice  :", r)
vigente = [x for x in r if next(f[1] for f in F if f[0] == x) & fuente["horacio"]]
print("  confirmando al devolver  :", vigente)
```

```
# Windows
python prueba_fugas.py

# macOS y Linux
python3 prueba_fugas.py
```

1. Mira las tres líneas de resultados y las dos últimas, de Horacio.
2. Sube `K` a 5 y vuelve a correrlo: ¿cambian las fugas? ¿Y los resultados cortos?
3. Agrega un par más a `PREGUNTAS` con una pregunta que mezcle dos áreas y revisa si algún filtro falla.
4. Cambia `fuente = {"horacio": set()}` por `{"horacio": {"grp-ai-piloto"}}`, como si no lo hubieran dado de baja, y mira qué cambia.

**Qué observar:** sin filtro, 17 de las 20 preguntas tienen fuga, porque casi todas se hicieron con palabras de otra área. Filtrar después baja las fugas a 0, pero 17 de las 20 preguntas quedan con menos de 3 fragmentos; filtrar dentro da 0 fugas y 0 resultados cortos. Estas cifras son las de este minicorpus de 20 fragmentos con K = 3, mucho más extremo que el piloto; las de la empresa (7 fugas sobre 20, 6 preguntas legítimas con menos de 5 fragmentos) vienen del conjunto dorado real, y lo que importa es la forma: la tercera fila es la única con ceros en las dos columnas. En la baja de Horacio, con la copia de las 8:45 el índice le devuelve tres fragmentos de `kb-arquitectura`; al confirmar contra los permisos vigentes no recibe ninguno.

La prueba corre en cada cambio de la tubería (un extractor nuevo, otra partición, otro reordenador) y cada noche, y falla la entrega. Es la misma disciplina del capítulo 3: ninguna mejora entra si el conjunto dorado dice que algo empeoró, y **una fuga es el único empeoramiento que no se negocia**.

> **Un caso real.** Un operador de fibra hasta el hogar (FTTH, *fiber to the home*) de la región armó un buscador interno con IA para sus áreas comercial y de soporte. Para ir rápido, la aplicación pedía los diez resultados más parecidos al índice y después quitaba los que el usuario no podía ver. Las pruebas de seguridad pasaron: no había fugas. A las dos semanas, soporte se quejó de que el buscador «no encontraba nada»: casi todos los documentos parecidos a sus preguntas eran de la parte comercial, y el filtro los descartaba dejando una o dos respuestas. Un cambio de «después de buscar» a «dentro de la búsqueda», con la prueba de permisos cruzados midiendo también los resultados cortos, resolvió las dos cosas a la vez.

## Qué piden las guías: OWASP sobre debilidades de vectores y embeddings

La OWASP (*Open Worldwide Application Security Project*) mantiene el Top 10 de riesgos de aplicaciones con modelos de lenguaje. En su edición 2025, la entrada **[LLM08:2025 «Vector and Embedding Weaknesses»](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)** está escrita para sistemas como el de este curso. Enumera cinco riesgos: acceso no autorizado y fuga de datos; fugas entre contextos y conflictos de conocimiento federado en entornos de varios inquilinos; ataques de inversión de embeddings; envenenamiento de datos; y alteración del comportamiento del modelo. Sus medidas de mitigación son cuatro: control de permisos con almacenes de vectores que lo entiendan (con partición lógica de los datos), validación de datos y autenticación de las fuentes, revisión y clasificación de los datos al combinar fuentes, y registro inmutable de lo recuperado.

La correspondencia con el curso es casi uno a uno, y ayuda a Irene a presentar el trabajo ante una auditoría:

| OWASP LLM08:2025 | Dónde se trata |
|---|---|
| Acceso no autorizado y fugas | Este capítulo: identidad, filtro dentro del índice, prueba de fugas |
| Fugas entre contextos (varios inquilinos) | Este capítulo, sección 5: particiones por sensibilidad |
| Inversión de embeddings | [Capítulo 14](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html) |
| Envenenamiento de datos | [Capítulo 15](https://aaramirez.github.io/rag-en-produccion/15-ataques.html) |
| Registro de lo recuperado | [Capítulo 16](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html): trazas |

Dos advertencias de lectura. La numeración cambia de una edición a otra: la [lista 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/) ya está publicada y renumera (la entrada que aquí es LLM08:2025 pasa a ser LLM09:2026). Este curso cita con número solo LLM01:2025 (inyección de instrucciones), LLM06:2025 (agencia excesiva) y LLM08:2025, y nombra los demás riesgos por su nombre; quien cite una entrada en un informe debe indicar la edición. Y estas guías dicen qué riesgos existen y qué categorías de control hay, no cómo se escribe cada control: esa traducción a un filtro, una política de base de datos y una prueba es el trabajo de ingeniería de las secciones anteriores.

> **En la práctica.** **La prueba que no se apaga.** Irene Castaño convierte el caso de Horacio en un criterio de salida. Con Rubén, deja en el conjunto dorado un caso de baja: a las 9:10 de cada lunes de prueba, un usuario de ensayo recién retirado de `grp-ai-piloto` pregunta por la arquitectura del portal de clientes, una vez con la copia vieja del índice y otra con la nueva. La prueba falla si recibe algo. Valeria Quintero la pone como puerta del paso a producción, junto con las 20 preguntas de permisos cruzados: cero fugas y ninguna pregunta legítima con menos de 5 fragmentos. La semana del 17 de mayo, las mismas personas que escribieron la prueba intentarán romperla (capítulo 15).

## La práctica recomendada

La práctica recomendada: **El permiso se aplica al buscar; lo que no se recupera no se puede filtrar mal.**

La identidad sale firmada del inicio de sesión, el índice conserva una copia de los permisos de la fuente y la confirma al devolver, el filtro es parte de la consulta, la sensibilidad se separa en particiones y una prueba con cero fugas se corre en cada cambio.

## Pruébate

### Pruébate

- **¿Por qué un índice sin permisos filtra datos aunque nadie lo ataque?**
  Respuesta: Porque ordena por parecido con la pregunta, no por quién pregunta: el fragmento más parecido es el que sale, sea de quien sea. En el piloto, 7 de las 20 preguntas de permisos cruzados devolvieron algo ajeno sin que hubiera un atacante.
- **¿De dónde salen los grupos que se usan en el filtro y de dónde no pueden salir?**
  Respuesta: Del token firmado que emite el proveedor de identidad y valida la puerta. No pueden salir de la pregunta, de lo que diga el modelo ni de un parámetro que mande el cliente, porque son datos que quien pregunta puede cambiar.
- **Un técnico pregunta con las palabras de finanzas y el índice descarta el fragmento confidencial después de buscar los 5 mejores. ¿Hay fuga y qué más puede pasar?**
  Respuesta: No hay fuga, pero el filtro puede dejarlo con menos de 5 fragmentos aunque existan otros permitidos un poco más abajo. En la empresa, 6 de las 20 preguntas legítimas quedaron cortas; dentro de la búsqueda no se perdió ninguna.
- **¿Por qué filtrar la respuesta ya escrita es peor que filtrar la búsqueda?**
  Respuesta: Porque el modelo ya vio el fragmento y pudo escribir su contenido. Quitar la cita quita el rótulo, no el dato.
- **A las 9:10 del lunes 3 de mayo, el índice aún tiene la copia de las 8:45. ¿Qué dos defensas impiden que Horacio vea `kb-arquitectura`?**
  Respuesta: La puerta revocó su clave al instante, y el servicio confirma el permiso vigente al devolver cada fragmento de una fuente restringida. La sincronización cada 15 minutos corrige la copia, pero la segunda defensa cubre la ventana.
- **Con pgvector, un filtro muy selectivo devuelve menos filas de las pedidas. ¿Por qué y qué se puede hacer?**
  Respuesta: Porque HNSW revisa unos pocos candidatos (`hnsw.ef_search`, 40 por omisión) y luego aplica el `WHERE`. Se usan recorridos iterativos, o índices parciales y particiones cuando los valores del filtro son pocos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se anidan los grupos en un directorio LDAP (*Lightweight Directory Access Protocol*; un grupo que contiene otros) y qué problemas trae resolver la pertenencia de una persona en cada consulta?
   Pista: busca «nested groups LDAP membership resolution».
2. ¿Qué diferencia hay entre un control de acceso basado en roles (RBAC, *role-based access control*) y uno basado en atributos (ABAC, *attribute-based access control*), y cuál de los dos es el filtro por `grupos`?
   Pista: busca «RBAC vs ABAC NIST».
3. ¿Qué es SCIM (*System for Cross-domain Identity Management*) y cómo ayudaría a propagar una baja a un servicio sin esperar la siguiente sincronización de 15 minutos?
   Pista: busca «SCIM deprovisioning [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644)».
4. ¿Cómo se prueba que una política de seguridad por fila de PostgreSQL funciona de verdad y qué efecto tiene sobre el plan de una búsqueda vectorial con filtro?
   Pista: busca «PostgreSQL row level security performance EXPLAIN».
5. ¿Qué es un índice parcial en PostgreSQL y en qué casos serviría para separar fragmentos por clasificación?
   Pista: busca «PostgreSQL partial index».

## Para saber más

### Para saber más

- [OWASP: LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) · la entrada del Top 10 que este capítulo sigue, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · filtros, multiinquilinato y recorridos iterativos del índice, en inglés
- [PostgreSQL: seguridad por fila](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) · documentación oficial, en inglés
- [Qdrant: filtros](https://qdrant.tech/documentation/concepts/filtering/) · filtros sobre los metadatos aplicados durante la búsqueda, en inglés
- [Plataforma agéntica empresarial: conocimiento y memoria](https://aaramirez.github.io/plataforma-agentica-empresarial/12-conocimiento-y-memoria.html) · la base de conocimiento como pieza de la plataforma
