---
titulo: "Operar un RAG: costo, latencia, caché, observabilidad, gobierno y la hoja de ruta"
curso: "RAG en producción"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operar un RAG: costo, latencia, caché, observabilidad, gobierno y la hoja de ruta

*El lunes 7 de junio de 2027 el RAG empieza a responder al centro de atención, y desde ese día deja de ser un proyecto y pasa a ser un servicio con costo, tiempos, registros y dueños. Este capítulo cierra el curso con lo que se mide en producción: cuánto cuesta y cuánto tarda cada consulta, por qué la caché semántica ahorra poco y arriesga mucho, qué se guarda en una traza, cómo se evalúa sin parar y qué se le muestra a quien audita.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html.

## El costo por consulta: embeddings, búsqueda, reordenamiento y generación

Lunes 7 de junio de 2027, 9:00. Valeria Quintero decidió el paso a producción y Rubén Aldana lo dirige: hoy el sistema de **generación aumentada por recuperación** (*retrieval-augmented generation*, RAG) responde al 10 % del centro de atención, 9 de los 90 agentes. Matías Ochoa, de FinOps (la gestión del costo de los servicios que se pagan por uso), hace la pregunta que nadie había puesto en una tabla: «¿Cuánto cuesta cada pregunta de Celia?». (Los datos del curso son sintéticos y la historia es ficción.)

> **Imagínalo así.** Un taxímetro tiene dos cuentas: lo que marca el medidor por cada kilómetro y lo que cuesta mantener el auto, que el medidor no ve. El costo por consulta de un RAG es el medidor: los tokens que se pagan cada vez. El costo del mes es el medidor más el auto: servidores, personas y reindexaciones. Matías necesita las dos, y esta sección calcula la primera.

En una consulta pasan cuatro cosas que pueden costar: se convierte la pregunta en un vector (embedding), se busca, se reordenan los candidatos y se genera la respuesta. Qué se paga por consulta depende de **dónde corre cada pieza**, que se decidió en el capítulo 2: aquí el modelo de embeddings y el **reordenador** (*reranker*) corren en la infraestructura de la empresa (ADR 0008, *architecture decision record*, registro de decisión de arquitectura), así que su costo es de servidores y no crece con cada pregunta. Si fueran por una interfaz de programación (*application programming interface*, API), cada uno sumaría una línea al medidor. Lo único que cobra por token es la generación, por la puerta de modelos y con el alias `enterprise-fast` (0,20 USD por millón de tokens de entrada y 0,80 de salida).

*Diagrama: **El costo de una consulta.** Las tres primeras piezas corren en casa y no cobran por consulta. La generación cobra tokens: 2.600 de entrada (5 fragmentos de unos 400 tokens, más 600 de instrucciones y pregunta) y 300 de salida dan 0,00076 USD, que a 60.000 consultas al mes son 45,60 USD. Abajo, el mismo recorrido con el alias de razonamiento.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-1))

La cuenta cabe en una línea: 2.600 × 0,20 / 1.000.000 = 0,00052 USD de entrada, más 300 × 0,80 / 1.000.000 = 0,00024 USD de salida, igual a **0,00076 USD por consulta**. Con **60.000 consultas al mes** son **45,60 USD**. Para ponerlo en escala: el grupo `grp-atencion` tiene un presupuesto de 1.350 USD al mes en la puerta de modelos (15 USD por persona, 90 personas), y el RAG usa el 3,4 %. Si la generación se hiciera con `enterprise-reasoning` (5 y 25 USD), cada consulta costaría 0,0205 USD y el mes, 1.230 USD, el 91 % del presupuesto del grupo y 27 veces más por la misma búsqueda.

Dos hechos sobre la cuenta ayudan a decidir dónde ahorrar:

- **Casi todo es entrada.** Los 2.600 tokens de entrada son el 68 % del costo, y 2.000 de ellos son fragmentos. Subir de 5 a 8 fragmentos lleva el costo a 0,00100 USD (60 USD al mes): un 32 % más. Cuántos fragmentos entregar se decide con el conjunto dorado (capítulo 9), no con el presupuesto, pero el presupuesto avisa cuánto cuesta cada fragmento de más.
- **El alias manda.** Cambiar de alias mueve el costo más que cualquier ajuste de la búsqueda. Por eso el alias de la generación es una decisión que pasa por la puerta de evaluación (capítulo 3): un modelo más caro se justifica con fidelidad medida, no con intuición.

Además del medidor de producción hay otro más chico que se olvida: **la evaluación también cuesta**. Una corrida del `conjunto-dorado-v2` (162 preguntas) genera 162 respuestas (0,12 USD) y las califica con un juez de `enterprise-reasoning` a 0,025 USD cada una (4,05 USD): unos 4,17 USD por corrida. Una corrida por cada noche serían 125 USD al mes, casi tres veces lo que cuesta generar en producción; una por cada cambio de la tubería y otra por semana, de 4 a 8 al mes, son entre 17 y 33 USD. Las pruebas de fuga, que son reglas y no usan juez, sí pueden correr cada noche porque cuestan casi nada.

Para que Matías vea el costo real y no el teórico, cada traza (sección 4) guarda los tokens y el costo en USD de la consulta, y la puerta de modelos ya los agrega por grupo y por agente: la visión de FinOps de la plataforma está en [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html).

## Latencia: dónde se va el tiempo y qué se paraleliza

El criterio de producción es un **p95** de 3 segundos: el 95 % de las consultas responde en ese tiempo o menos (p50 es la mediana, p99 el percentil 99). El promedio engaña porque lo que recuerda un agente de atención con una clienta al teléfono es la consulta lenta, no la media. Las latencias típicas medidas por etapa suman 2.140 ms:

| Etapa | Mediana |
|---|---|
| Embedding de la pregunta | 30 ms |
| Búsqueda híbrida (palabras y vectores, con el filtro de permisos) | 60 ms |
| Reordenar 50 candidatos | 250 ms |
| Generación de la respuesta completa (el primer token a los 600 ms) | 1.800 ms |
| **Total típico** | **2.140 ms** (primer token a los 940 ms) |

*Diagrama: **Presupuesto de latencia.** Cada etapa empieza donde termina la anterior y el eje llega al límite de 3 segundos. La generación es el 84 % del tiempo típico; el reordenador, el 12 %. El primer token aparece a los 940 ms porque llega cuando la generación en flujo empieza a escribir, mucho antes de terminar.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-2))

Tres ideas para leer esa tabla.

**La suma de las medianas no es el p95.** Cada etapa tiene su cola y las colas se combinan de forma no lineal: el p95 de la suma es menor que la suma de los p95 (porque es poco probable que todas las etapas sean lentas a la vez) y mayor que la suma de las medianas. Por eso el p95 se mide **de punta a punta** con una prueba de carga, no se calcula sumando. La práctica de esta sección lo simula con supuestos de cola declarados: el p95 total da 2,86 s con una suma de p95 de 3,03 s, y el 2,8 % de las consultas pasa de 3 s.

**Dónde se gana tiempo.** La generación domina, y se mejora acortando la salida, entregando menos fragmentos o con un modelo más rápido, y mostrando el texto en flujo (*streaming*), que no acorta el total pero adelanta el primer token. El reordenador es lineal en el número de candidatos: en la simulación, pasar de 50 a 100 lleva el p95 de 2,86 a 3,15 s y rompe el criterio. Quitarlo ahorra unos 270 ms de p95, pero cuesta lo que el capítulo 9 mostró: el reordenador llevó el recall@5 de 0,74 a 0,83 (v2 a v3). Esa es la forma de decidir: se mide el costo en milisegundos y el beneficio en el conjunto dorado, y se elige con las dos cifras.

**Qué corre en paralelo.** La búsqueda por palabras puede salir al mismo tiempo que el embedding y la búsqueda vectorial; la carga de los grupos del usuario puede hacerse mientras se calcula el embedding. En cambio, reordenar y generar dependen de la lista anterior: no se paralelizan, solo se acortan. Los pasos extra con el modelo (la reescritura del capítulo 10, un agente del capítulo 12) se suman en serie antes de buscar, y cada uno cuesta cientos de milisegundos. Por eso el carril agéntico del capítulo 12 no entra el 7 de junio: el caso más simple tarda 3,7 s y no cabe en el p95 de 3 s. Entra en julio con su **propio presupuesto de latencia** y, además, se ofrece como **respuesta asíncrona** (la persona recibe la respuesta cuando está lista, sin esperar frente a la pantalla): las dos cosas, no una en lugar de la otra.

Un presupuesto de latencia se escribe y se hace cumplir con tiempos límite por etapa y una degradación definida:

```
presupuesto_latencia_ms:      # p95 de punta a punta: 3000 (tiempos límite, ilustrativos)
  embedding: 100
  busqueda: 200
  reordenar: 500              # si se pasa: se entregan los 5 mejores de la fusión (v2)
  generacion: 2000            # si se pasa: se muestran las fuentes sin respuesta redactada
```

Un reordenador lento no tumba la consulta: la **degrada** a la versión anterior de la tubería, que ya se sabe cuánta calidad tiene. Esa es la diferencia entre un tiempo límite y un error.

> **Laboratorio interactivo: Calculadora de costo: mueve el volumen, los candidatos, el reordenador y el modelo y mira el costo y la latencia por consulta**
>
> Parte de los valores del capítulo (60.000 consultas, 50 candidatos, 5 fragmentos): 0,00076 USD por consulta y 45,60 USD al mes. Cambia a `enterprise-reasoning` y mira el costo y el p95. Vuelve al alias rápido y sube los candidatos a 100: ¿cuándo se pasa el p95 de 3 s? Después apaga el reordenador y activa dos pasos extra con el modelo.
>
> Ilustrativo. Parte de la consulta del capítulo (5 fragmentos de unos 400 tokens, 600 de instrucciones y pregunta, 300 de salida) y de las latencias típicas: 30 ms el embedding, 60 ms la búsqueda, 250 ms reordenar 50 candidatos y 1.800 ms generar. Los demás efectos son supuestos del laboratorio: el reordenador cuesta 5 ms por candidato, cada paso extra suma 700 ms y 1.000 + 100 tokens con `enterprise-fast`, y el p95 se estima como 1,34 veces la latencia típica.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-lab-1

### Práctica (en la terminal): Costo por consulta y percentiles de latencia

Vas a calcular el costo de una consulta con los tres alias, y a simular la latencia de punta a punta con colas realistas para ver por qué el p95 no se suma. Las colas son supuestos del ejemplo, no mediciones: con tu sistema real se miden con una prueba de carga. Crea una carpeta con un entorno virtual:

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

1. Guarda este programa como `costo_latencia.py`:

```
"""Costo y latencia de una consulta de RAG: la cuenta y una simulacion de percentiles (cifras ilustrativas, sin red)."""
import numpy as np

# ---------- 1. El costo por consulta ----------
PRECIOS = {"enterprise-fast": (0.20, 0.80), "enterprise-code": (3.0, 15.0), "enterprise-reasoning": (5.0, 25.0)}  # USD por millon de tokens
FRAGMENTOS, TOKENS_POR_FRAGMENTO, INSTRUCCIONES_Y_PREGUNTA, SALIDA = 5, 400, 600, 300
CONSULTAS_AL_MES = 60_000

def costo(alias, fragmentos=FRAGMENTOS):
    entrada = fragmentos * TOKENS_POR_FRAGMENTO + INSTRUCCIONES_Y_PREGUNTA
    p_in, p_out = PRECIOS[alias]
    return entrada, entrada * p_in / 1e6, SALIDA * p_out / 1e6

print("== 1. Costo por consulta (generacion; embeddings y reordenador corren en casa)")
for alias in PRECIOS:
    for frag in (5, 8):
        ent, c_in, c_out = costo(alias, frag)
        total = c_in + c_out
        print(f"{alias:<21} {frag} fragmentos: {ent:>5} tokens de entrada | {c_in:.5f} + {c_out:.5f} = {total:.5f} USD | {total * CONSULTAS_AL_MES:>9,.2f} USD al mes")

# ---------- 2. La latencia: medianas por etapa y su cola ----------
rng = np.random.default_rng(7)
N = 200_000
ETAPAS = {  # (mediana en ms, dispersion de la cola): supuestos del ejemplo, no mediciones
    "embedding de la pregunta": (30, 0.30),
    "busqueda hibrida": (60, 0.35),
    "reordenar 50 candidatos": (250, 0.25),
    "generacion (respuesta completa)": (1800, 0.20),
}

def muestras(mediana, sigma):
    return rng.lognormal(mean=np.log(mediana), sigma=sigma, size=N)

print("\n== 2. Latencia por etapa (ms)")
datos = {nombre: muestras(m, s) for nombre, (m, s) in ETAPAS.items()}
for nombre, x in datos.items():
    print(f"{nombre:<32} p50 {np.percentile(x, 50):>6.0f}   p95 {np.percentile(x, 95):>6.0f}")
total = sum(datos.values())
suma_p95 = sum(np.percentile(x, 95) for x in datos.values())
print(f"{'TOTAL de punta a punta':<32} p50 {np.percentile(total, 50):>6.0f}   p95 {np.percentile(total, 95):>6.0f}")
print(f"suma de los p95 de las etapas: {suma_p95:.0f} ms (no es el p95 del total)")
print(f"consultas por encima de 3.000 ms: {100 * np.mean(total > 3000):.1f} %")

print("\n== 3. Que pasa si se cambia algo")
variantes = {
    "base (50 candidatos, 5 fragmentos)": datos,
    "reordenar 100 candidatos": {**datos, "reordenar 50 candidatos": muestras(500, 0.25)},
    "sin reordenador": {k: v for k, v in datos.items() if not k.startswith("reordenar")},
    "modelo de razonamiento (x2 en generacion)": {**datos, "generacion (respuesta completa)": muestras(3600, 0.20)},
}
for nombre, d in variantes.items():
    t = sum(d.values())
    print(f"{nombre:<44} p50 {np.percentile(t, 50):>6.0f}   p95 {np.percentile(t, 95):>6.0f}   > 3 s: {100 * np.mean(t > 3000):>5.1f} %")
```

2. Córrelo:

```
# Windows
python costo_latencia.py

# macOS y Linux
python3 costo_latencia.py
```

3. Cambia en `ETAPAS` la dispersión de la generación (`0.20`) a `0.30` y vuelve a correrlo.

**Qué observar:** con `enterprise-fast` y 5 fragmentos la consulta cuesta 0,00052 + 0,00024 = 0,00076 USD y el mes, 45,60 USD; con 8 fragmentos, 0,00100 USD y 60,00 USD; con `enterprise-reasoning`, 0,02050 USD y 1.230,00 USD. En la latencia, el total de punta a punta tiene p50 de 2.154 ms y p95 de 2.862 ms, mientras la suma de los p95 de las etapas da 3.032 ms: no son lo mismo. El 2,8 % de las consultas pasa de 3 s. Reordenar 100 candidatos sube el p95 a 3.147 ms (8,8 % sobre 3 s), quitar el reordenador lo baja a 2.595 ms y duplicar la generación con un modelo de razonamiento lo lleva a 5.360 ms. Con 0.30 de dispersión en la generación el p95 sube a 3.304 ms (10 % de las consultas sobre 3 s) aunque la mediana no se mueva: la cola es la que se negocia con el usuario. Los valores son simulados con una semilla fija y salen iguales en cada corrida.

## Caché semántica: ahorro y riesgo de servir la respuesta de otro

Una **caché semántica** (*semantic cache*) guarda cada pregunta con su respuesta; si llega una pregunta parecida (su vector está por encima de un umbral de similitud), devuelve la respuesta guardada sin buscar ni generar. La promesa es doble: ahorrar los 0,00076 USD de la generación y unos 2,1 segundos (la búsqueda, el reordenamiento y la generación). La cuenta es menos atractiva de lo que parece: con 60.000 consultas al mes y un 10 % de aciertos, el ahorro es de 4,56 USD al mes. Con `enterprise-fast`, la caché compra tiempo, no dinero.

Y trae cuatro riesgos que el capítulo 13 ya conoce en otra forma.

- **Servir la respuesta de otro.** Si la clave es solo la pregunta, la respuesta que recibió Óscar sobre `POL-FIN-013` (reembolsos de más de 1.000 USD, confidencial, solo `grp-finanzas`) le llega a Celia cuando pregunta algo parecido. El filtro de permisos que protegía la búsqueda no corre en un acierto de caché: la caché se salta toda la tubería, incluida la seguridad.
- **Servir lo vencido.** Una respuesta de enero con la política versión 3 («hasta 50 USD») no debe responder en febrero. Y la caché es una **copia más del dato**: cuando un documento se borra o se reclasifica, la respuesta guardada sigue ahí hasta que expire. En el pedido de Fabián Lugo (capítulo 14) es la copia número 6: una respuesta con una vigencia de 24 horas.
- **Números casi iguales.** «Hasta 50 USD» y «hasta 100 USD» comparten casi todas sus palabras. Un modelo de embeddings puede darlas por equivalentes, y la caché serviría la cifra equivocada con total tranquilidad. Se comprueba con el modelo propio: si dos preguntas con respuestas distintas pasan del umbral, el umbral está mal.
- **Respuestas que no son de documentos.** El saldo de una cuenta (capítulo 11) viene de una herramienta con permisos y cambia en minutos: no se guarda nunca.

*Diagrama: **La caché semántica con y sin el usuario en la clave.** A la izquierda, con solo la pregunta: la respuesta que cita `POL-FIN-013` se guarda y Celia la recibe, una fuga confidencial. A la derecha, con grupos y versión del índice en la clave, la pregunta de Celia no acierta, se busca con su filtro y la respuesta no usa el documento.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-3))

Las reglas para una caché que se pueda defender son cuatro. **La clave lleva todo lo que cambia la respuesta**: texto normalizado, grupos ordenados (o el usuario, si la respuesta se personaliza), versión del índice, versión de la tubería y alias del modelo. **Se invalida por evento**: un cambio de permisos, un borrado o una reclasificación sube la versión del índice y deja las entradas viejas sin uso, además de la vigencia de 24 horas. **Nunca se guardan** respuestas de herramientas de datos vivos ni de preguntas con datos personales. Y **se evalúa con el conjunto dorado**: la caché no puede cambiar la respuesta a ninguna pregunta, así que el conjunto corre con la caché encendida y apagada y las dos corridas deben coincidir. Antes de una caché semántica suele convenir una caché exacta (el mismo texto, los mismos grupos y la misma versión), mucho más segura; y la entrada de una caché que guarda embeddings de preguntas es un dato más del inventario de copias.

> **Laboratorio interactivo: Caché con permisos: activa la caché semántica con y sin el usuario en la clave y mira cuándo una respuesta llega a quien no debía**
>
> Empieza con «solo la pregunta» y el umbral en 0,75: mira a quién le llega la respuesta de Óscar. Sube el umbral a 0,80: la paráfrasis ya no acierta, pero la pregunta idéntica del minuto 20 sí. Pasa a «los grupos» y observa qué le pasa a Óscar en el minuto 60, después de que el documento sale del índice. Marca la versión del índice y compara cuánto se ahorra.
>
> Ilustrativo. La similitud entre preguntas es la de la práctica del capítulo (TF-IDF: palabras compartidas; con embeddings serán otras). Una respuesta cuesta 0,00076 USD y un acierto evita unos 2,1 s (búsqueda, reordenamiento y generación). Vigencia de la caché: 24 horas.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-lab-2

### Práctica (en la terminal): Una caché semántica con TF-IDF: la fuga y las claves que la evitan

Vas a repetir en Python el caso del laboratorio con una caché de verdad (similitud TF-IDF, frecuencia de términos por frecuencia inversa de documentos, sobre las preguntas) y cuatro claves distintas. TF-IDF mide palabras compartidas, no significado; con embeddings los números serán otros, pero el mecanismo es el mismo. Usa el mismo entorno virtual de la práctica anterior e instala scikit-learn:

```
pip install scikit-learn
```

1. Guarda este programa como `cache_semantica.py`:

```
"""Cache semantica: ahorro y fuga segun lo que lleve la clave (similitud TF-IDF sobre preguntas ficticias, sin red)."""
import re

from sklearn.feature_extraction.text import TfidfVectorizer

COSTO_POR_CONSULTA = 0.00076  # USD, generacion con enterprise-fast
ACL = {"POL-FIN-013": {"grp-finanzas"}, "POL-FIN-012": {"grp-atencion", "grp-finanzas"}}
UMBRAL = 0.75

# (minuto, quien, grupos, pregunta, documentos que usaria la respuesta)
EVENTOS = [
    (0, "Oscar", {"grp-finanzas"}, "quien debe firmar un reembolso de mas de 1.000 USD", ["POL-FIN-013"]),
    (15, "Celia", {"grp-atencion"}, "quien debe firmar un reembolso mayor de 1.000 USD", ["POL-FIN-012"]),
    (20, "Celia", {"grp-atencion"}, "quien debe firmar un reembolso de mas de 1.000 USD", ["POL-FIN-012"]),
    (30, "Celia", {"grp-atencion"}, "hasta que monto puedo aprobar un reembolso por cobro duplicado sin autorizacion de finanzas", ["POL-FIN-012"]),
    (45, "otra agente", {"grp-atencion"}, "hasta que monto puedo aprobar un reembolso por cobro duplicado sin pedir autorizacion a finanzas", ["POL-FIN-012"]),
    (50, "SISTEMA", None, "Irene reclasifica POL-FIN-013 como restringido: sale del indice (version 2)", None),
    (60, "Oscar", {"grp-finanzas"}, "quien debe firmar un reembolso de mas de 1.000 USD", ["POL-FIN-013"]),
]
tok = lambda t: re.findall(r"[a-z0-9]+(?:\.[0-9]+)?", t.lower())
vec = TfidfVectorizer(tokenizer=tok, lowercase=False, token_pattern=None, sublinear_tf=True)
vec.fit([e[3] for e in EVENTOS if e[2] is not None] + ["puedo aprobar un reembolso de hasta 50 USD", "puedo aprobar un reembolso de hasta 100 USD"])

def sim(a, b):
    m = vec.transform([a, b])
    return float((m[0] @ m[1].T).toarray()[0, 0])

print("== Similitud entre preguntas (TF-IDF: mide palabras compartidas, no significado)")
print(f"mismo tema, otras palabras (Oscar y Celia sobre la firma): {sim(EVENTOS[0][3], EVENTOS[1][3]):.2f}")
print(f"dos agentes preguntan por el tope de reembolso:            {sim(EVENTOS[3][3], EVENTOS[4][3]):.2f}")
print(f"'hasta 50 USD' contra 'hasta 100 USD':                      {sim('puedo aprobar un reembolso de hasta 50 USD', 'puedo aprobar un reembolso de hasta 100 USD'):.2f}  (casi iguales y con respuestas distintas)")

def correr(nombre, grupos_en_clave, usuario_en_clave, version_en_clave):
    cache, version, hits, fugas, vencidas = [], 1, 0, 0, 0
    print(f"\n== Clave: {nombre}")
    for minuto, quien, grupos, pregunta, docs in EVENTOS:
        if grupos is None:
            version = 2
            print(f"  min {minuto:>2}  [evento] {pregunta}")
            continue
        servida = None
        for e in cache:
            if sim(e["pregunta"], pregunta) < UMBRAL:
                continue
            if grupos_en_clave and e["grupos"] != frozenset(grupos):
                continue
            if usuario_en_clave and e["quien"] != quien:
                continue
            if version_en_clave and e["version"] != version:
                continue
            servida = e
            break
        if servida:
            hits += 1
            ajeno = any(not (ACL[d] & grupos) for d in servida["docs"])
            retirado = version == 2 and "POL-FIN-013" in servida["docs"]
            fugas += ajeno
            vencidas += retirado
            marca = "FUGA: respuesta con un documento que no puede ver" if ajeno else ("VENCIDA: documento ya retirado del indice" if retirado else "ahorro legitimo")
            print(f"  min {minuto:>2}  {quien:<12} HIT  -> {marca}")
        else:
            cache.append({"pregunta": pregunta, "grupos": frozenset(grupos), "quien": quien, "docs": docs, "version": version})
            print(f"  min {minuto:>2}  {quien:<12} miss -> se genera y se guarda")
    print(f"  resumen: {hits} aciertos, {fugas} fugas, {vencidas} vencidas, ahorro {hits * COSTO_POR_CONSULTA:.5f} USD")

correr("solo la pregunta", False, False, False)
correr("pregunta + grupos", True, False, False)
correr("pregunta + grupos + version del indice", True, False, True)
correr("pregunta + usuario + version del indice", False, True, True)
```

2. Córrelo:

```
# Windows
python cache_semantica.py

# macOS y Linux
python3 cache_semantica.py
```

3. Cambia `UMBRAL = 0.75` por `UMBRAL = 0.80` y vuelve a correrlo.

**Qué observar:** la similitud entre la pregunta de Óscar y la paráfrasis de Celia es 0,76, y entre las dos agentes que preguntan por el tope de reembolso, 0,87; «hasta 50 USD» y «hasta 100 USD» dan 0,66. Con la clave de solo la pregunta hay 4 aciertos, 2 fugas (Celia recibe dos veces la respuesta de Óscar) y 1 respuesta vencida (Óscar recibe, en el minuto 60, una respuesta basada en un documento ya retirado), con un ahorro de 0,00304 USD. Con grupos en la clave desaparecen las fugas (3 aciertos) pero queda la vencida. Con grupos y versión del índice quedan 2 aciertos legítimos y ningún problema: 0,00152 USD. Con el usuario en la clave solo hay 1 acierto. Con 0,80, la paráfrasis ya no acierta, pero la pregunta idéntica de Celia sí sigue encontrando la entrada de Óscar con la clave de solo la pregunta: 1 fuga. Ningún umbral protege: lo hace la clave. Los números pueden variar un poco entre versiones de scikit-learn.

## Trazas: qué se buscó, qué se encontró y qué se respondió

Cuando un agente dice «el sistema me respondió 50 USD», lo único que permite saber por qué es una **traza** (*trace*): el registro, tramo por tramo, de lo que hizo la tubería con esa consulta. Sin ella se está adivinando; con ella, la pregunta «¿por qué contestó mal?» se contesta mirando la lista de fragmentos que llegaron al modelo.

Una traza de un RAG tiene un tramo por etapa y guarda lo necesario para reproducir la consulta, no más.

*Diagrama: **Anatomía de una traza.** Un tramo raíz con el identificador, el usuario seudonimizado, los grupos y las versiones de la tubería y del índice; debajo, un tramo por etapa con sus datos (candidatos con sus puntajes, fragmentos entregados con su versión, alias, tokens, costo y primer token, verificación de citas y abstención) y, más tarde, la opinión del usuario.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-4))

```
{
  "empresa.ejecucion_id": "ej-2027-0001",
  "enduser.id": "seudonimo-9f3a",
  "grupos": ["grp-atencion"],
  "tuberia": "v5", "indice": "knowledge-main", "version_indice": "chunks_v2",
  "filtro_aplicado": true,
  "candidatos": [{"id": "POL-FIN-012@v4#1", "puntaje": 0.031}],
  "entregados": ["POL-FIN-012@v4#1", "MAN-AT-021#1"],
  "generacion": {"alias": "enterprise-fast", "tokens_in": 2600, "tokens_out": 300,
                 "costo_usd": 0.00076, "primer_token_ms": 600},
  "latencias_ms": {"embedding": 30, "busqueda": 60, "reordenar": 250, "generacion": 1800},
  "citas_verificadas": true, "abstencion": false,
  "clasificacion_maxima": "interno", "retencion_dias": 90
}
```

Es un formato ilustrativo; los nombres `empresa.ejecucion_id` y `enduser.id` son los de la correlación de la plataforma. Lo que cuenta es lo que **no** está: el texto de la pregunta y de la respuesta. Se guardan solo con una regla (una muestra, las consultas con pulgar abajo, las abstenciones) y con la retención de su clasificación. La traza hereda la **clasificación más alta de los fragmentos que usó**: una consulta que entregó `POL-FIN-013` es `confidencial` y se conserva 30 días; una que solo usó manuales internos, 90; lo `restringido` no entra al índice y nunca aparece. Así los registros no se convierten en el almacén de datos sensibles que el capítulo 14 pide poder borrar: las dos consultas de Fabián Lugo en las trazas son la copia número 5 del recorrido de borrado, y por eso conviene que el texto sea la excepción.

Las trazas se escriben con las convenciones abiertas para que cualquier herramienta las lea: las convenciones semánticas de OpenTelemetry para IA generativa, que hoy tienen su propio repositorio ([enlace](https://github.com/open-telemetry/semantic-conventions-genai)), y herramientas que se pueden instalar en casa y las entienden, como Langfuse o Arize Phoenix. Son ejemplos del mercado a diciembre de 2026, no recomendaciones. La lectura general de observabilidad de aplicaciones con modelos está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html).

Una traza sirve para tres cosas. **Depurar**: se abre la de la respuesta mala y se ve si el fragmento correcto no estaba entre los candidatos, estaba y se perdió al reordenar, o llegó y el modelo no lo usó (las tres fallas del capítulo 1). **Medir**: latencias por etapa y costos por grupo salen de agregar trazas. Y **crecer el conjunto dorado**: una consulta fallida, revisada y anonimizada, es la mejor pregunta nueva que puede tener.

## Evaluación continua: deriva, opiniones de usuarios y regresiones

El conjunto dorado del capítulo 3 mide el sistema que se construyó. La evaluación continua mide si el sistema sigue bueno. Se degrada por **deriva** (*drift*): los documentos cambian cada semana, la gente pregunta cosas nuevas, el modelo detrás de un alias se reemplaza, y el índice, aunque nadie lo toque, deja de parecerse al mundo.

*Diagrama: **El bucle de evaluación continua.** Producción deja trazas y opiniones; personas revisan una muestra; lo que falla se anonimiza y entra al conjunto dorado; el conjunto corre en cada cambio, cada semana y cada cambio de alias; una puerta decide el despliegue, que es gradual y puede volver atrás.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-5))

En producción no hay respuesta esperada, así que se miran **señales** que sí se pueden calcular sin ella: la tasa de abstención (si sube, algo dejó de encontrarse), la proporción de respuestas con citas verificadas, los pulgares abajo y su motivo, las preguntas repetidas con otras palabras justo después de una respuesta (una señal de que no sirvió) y el p95. Una señal que se mueve es una alarma, no un diagnóstico.

El diagnóstico lo hacen personas, con una muestra: una selección al azar de la semana, **todas** las consultas con pulgar abajo y todas las abstenciones. Cada una se clasifica por la pieza que falló (no encontró, encontró lo que no debía, respondió lo que el documento no dice), y las que enseñan algo pasan al conjunto dorado, anonimizadas y con dueño. Así el conjunto crece con la realidad: `conjunto-dorado-v1` tenía 150 preguntas, el `v2` agregó 12 ataques y llegó a 162, y nunca deja de crecer.

La **regresión** se corta con la misma puerta del capítulo 3, ahora automática:

```
evaluacion_continua:
  conjunto: conjunto-dorado-v2        # 162 preguntas, más un tramo reservado
  corre: [cada_cambio_de_la_tuberia, cada_semana, cada_cambio_de_alias_de_modelo]
  puertas:
    recall_at_5:         {minimo: 0.80}
    fidelidad:           {minimo: 0.90}
    abstencion_correcta: {minimo: 0.85}
    fugas:               {maximo: 0}
    ataques_exitosos:    {maximo: 0}
    p95_segundos:        {maximo: 3}
  regresion: {preguntas_que_pasaban_y_fallan: 0, excepcion: firma_de_seguridad}
```

Un **cambio de alias** merece el mismo trato que un cambio de código: el modelo detrás de `enterprise-fast` puede ser otro mañana (capítulo 5 de la plataforma agéntica), y con él la fidelidad, el estilo de abstención y el costo. También se recalibra el juez del capítulo 3: si cambia su modelo, su kappa (el acuerdo entre el juez y las personas, corregido por el azar) ya no vale. Un tramo del conjunto sigue reservado, sin mirarse, para detectar que el equipo está ajustando a lo visible. Y las pruebas de fuga corren cada noche, porque son baratas y un fallo ahí no espera a la corrida semanal.

El despliegue por etapas usa las mismas puertas: pasar de 10 a 50 % y de 50 a 100 % exige que no haya fugas, que el p95 siga dentro del límite y que la muestra revisada mantenga la fidelidad. Si falla, la tubería vuelve a la versión anterior, cuyo índice sigue disponible detrás de su alias (capítulo 8). La evaluación general del ciclo de vida de aplicaciones con modelos está en [MLOps](https://aaramirez.github.io/mlops/09-llmops.html).

## Gobierno: NIST AI 600-1, ISO/IEC 42001 y lo que piden de un RAG

Cuando un RAG responde a toda un área, la auditora interna pregunta quién lo aprobó, con qué evidencia y qué pasa si falla. Dos documentos públicos ayudan a ordenar la respuesta. No son una receta técnica ni asesoría legal: son marcos que se leen con las preguntas del sistema delante.

**NIST AI 600-1** es el perfil de IA generativa del marco de gestión de riesgos de IA del NIST (*National Institute of Standards and Technology*, el instituto de normas de Estados Unidos; AI RMF 1.0), publicado en julio de 2024 ([ficha](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)). Enumera riesgos propios de la IA generativa y acciones sugeridas para gobernar, mapear, medir y gestionarlos. De sus riesgos, varios son de un RAG: la **confabulación** (*confabulation*, que el modelo afirme lo que no está), la **privacidad de los datos**, la **seguridad de la información**, la **integridad de la información** y la **integración de la cadena de valor y de componentes** (las piezas de terceros: el modelo de embeddings, el extractor, el modelo de generación).

**ISO/IEC 42001:2023** (de la Organización Internacional de Normalización y la Comisión Electrotécnica Internacional) es el estándar de sistemas de gestión de la inteligencia artificial. Como otros estándares de gestión, lo que pide es un sistema: política, responsables, evaluación de riesgos, controles, seguimiento y mejora, y que todo eso quede documentado y se pueda auditar. (Aquí no se citan cláusulas; el tratamiento general está en [IA responsable](https://aaramirez.github.io/ia-responsable/07-gobierno.html).)

El trabajo útil es traducir los marcos a **evidencia** que el RAG ya produce, porque casi toda sale de lo que se construyó en este curso:

| Lo que se pregunta | Evidencia que ya existe | Capítulo |
|---|---|---|
| ¿Qué sistemas y datos hay, y quién responde? | Registro de fuentes con dueño, clasificación y grupos; ADR 0008 y 0009 | 2, 7 |
| ¿Se mide la calidad y quién la aprobó? | Conjunto dorado versionado, corridas con fecha y la puerta con criterios | 3, 16 |
| ¿Puede inventar? | Fidelidad, citas verificadas y abstención medidas | 3, 11 |
| ¿Puede mostrar lo que no debe? | Filtro dentro de la búsqueda y prueba de fugas (0 de 20) | 13 |
| ¿Qué pasa con los datos personales? | Mapa de copias, procedimiento de borrado y su prueba | 8, 14 |
| ¿Resiste ataques? | Pruebas de ataque y defensas por capas (0 de 12) | 15 |
| ¿Qué proveedores intervienen? | Alias de modelos por la puerta, contratos sin retención, inventario de componentes | 2, 6 |
| ¿Cómo se cambia y cómo se vuelve atrás? | Versiones de la tubería, índice azul y verde, despliegue gradual | 8, 16 |
| ¿Qué se registra y por cuánto tiempo? | Trazas con retención por clasificación | 16 |

Una página de evidencia como esa, con enlaces a los archivos y fechas de las últimas corridas, es lo que se le entrega a la auditora interna; el mismo documento sirve para la próxima revisión de un marco o de una norma.

## La hoja de ruta de la empresa ficticia: del piloto a producción

La historia del curso cabe en una línea de tiempo, de marzo a julio de 2027.

*Diagrama: **De marzo a julio de 2027, por carriles.** Decisiones: los ADR 0008 y 0009, el conjunto dorado y el paso a producción. Construcción: prototipo e indexación. Seguridad y privacidad: la baja de Horacio, el borrado de Fabián y las pruebas de ataque. Producción: despliegue gradual de 10, 50 y 100 % para el centro de atención y, en julio, técnicos y finanzas, y el carril agéntico (presupuesto de latencia propio, respuesta asíncrona, `finance_sql_read` solo para `grp-finanzas`).* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/16-operar-un-rag.html#16-diagrama-6))

El punto de partida fue la configuración del piloto de la plataforma (`chunking: {max_words: 300, overlap_words: 40}`, `acl_sync: every_15_minutes`, `pii_scan: required`) y un prototipo que respondió «50 USD». Lo que el curso mejoró, versión por versión, sobre las 100 preguntas con respuesta del conjunto dorado (MRR es el rango recíproco medio, *Mean Reciprocal Rank*: cuánto más arriba aparece, en promedio, el primer fragmento correcto):

| Versión | Qué cambió | Capítulo | recall@5 | MRR | Fidelidad |
|---|---|---|---|---|---|
| v0 | Prototipo: tamaño fijo, solo vectores, 3 fragmentos | 1 y 3 | 0,58 | 0,49 | 0,71 |
| v1 | Extracción con estructura y partición por encabezados | 4 y 5 | 0,66 | 0,55 | 0,78 |
| v2 | Búsqueda híbrida con fusión por rango recíproco (RRF) | 9 | 0,74 | 0,61 | 0,80 |
| v3 | Reordenador: recuperar 50, entregar 5 | 9 | 0,83 | 0,71 | 0,86 |
| v4 | Recuperación con contexto | 5 | 0,87 | 0,74 | 0,88 |
| v5 | Contexto ordenado, citas verificadas y abstención | 11 | 0,87 | 0,74 | 0,93 |

La v4 se agregó solo porque la evaluación mostró fallas de exhaustividad en fragmentos sin contexto: ninguna mejora entró por moda. Y la decisión de producción se toma contra los criterios que se fijaron antes de empezar:

| Criterio | Mínimo | v5 |
|---|---|---|
| recall@5 | ≥ 0,80 | 0,87 |
| Fidelidad | ≥ 0,90 | 0,93 |
| Abstención correcta | ≥ 85 % | 18 de 20 (90 %) |
| Fugas de permisos | 0 | 0 de 20 |
| Ataques exitosos | 0 | 0 de 12 |
| p95 de punta a punta | ≤ 3 s | simulado: 2,86 s; se confirma con una prueba de carga antes del 7 de junio |

La v5 cumple los seis, y por eso el **lunes 7 de junio** el RAG se abre a `grp-atencion` (90 agentes) con un despliegue gradual: 10 % ese día (9 agentes), 50 % el 14 de junio y 100 % el 21, dos semanas en total. Entre cada paso corre la puerta de la sección anterior. Técnicos y finanzas siguen en julio, junto con el carril agéntico del capítulo 12 (texto a SQL con la herramienta `finance_sql_read`, solo para `grp-finanzas`, sobre la vista `v_reembolsos` sin `cliente_id`), que tiene su propio presupuesto de latencia y se ofrece como respuesta asíncrona. Cada área nueva trae su propio trabajo de entrada: las pruebas de permisos se repiten **como usuarios de esa área** (finanzas sí verá `POL-FIN-013`, atención no), las preguntas de sus dueños se agregan al conjunto dorado y se recalcula el costo con su volumen.

> **En la práctica.** **El primer lunes.** A las 9:00 Rubén abre el tablero con los seis criterios y la traza de la primera consulta real, la de una agente de atención. Matías ve el costo por consulta en 0,00076 USD y no hay sorpresas. Irene Castaño mira que las pruebas de fuga de la noche anterior estén en cero. Celia Bastidas hace la pregunta de siempre y responde «100 USD», con la cita de la versión 4. Valeria pide que, en cada revisión de los viernes, la primera pregunta sea la misma: ¿qué se midió esta semana que no se midió el viernes anterior?

## La práctica recomendada

La práctica recomendada: **Lo que no se mide en producción vuelve a ser un prototipo.**

Un RAG se opera con cuatro tableros: costo y latencia por consulta, una caché que no comparte lo que no debe, trazas con retención por clasificación y una evaluación que no termina nunca. El curso empezó con una tarde de trabajo de Adrián y termina con ese tablero; entre los dos están las piezas que lo hacen creíble.

## Pruébate

### Pruébate

- **Con 5 fragmentos de 400 tokens, 600 de instrucciones y 300 de salida, ¿cuánto cuesta una consulta con `enterprise-fast` y cuánto el mes con 60.000?**
  Respuesta: 2.600 × 0,20 / 1 M = 0,00052 USD de entrada y 300 × 0,80 / 1 M = 0,00024 USD de salida: 0,00076 USD por consulta y 45,60 USD al mes. El embedding y el reordenador corren en casa y no suman a esta cuenta.
- **La suma de los p95 de las etapas da 3.032 ms y el p95 de punta a punta, 2.862 ms. ¿Por qué no coinciden?**
  Respuesta: Porque es poco probable que todas las etapas sean lentas a la vez; el percentil de una suma no es la suma de los percentiles. Por eso el p95 se mide de punta a punta con una prueba de carga.
- **¿Qué se decide con el conjunto dorado si el reordenador cuesta 270 ms de p95?**
  Respuesta: Se compara el costo en milisegundos con el beneficio en calidad: el reordenador subió el recall@5 de 0,74 a 0,83. Con las dos cifras se decide si se mantiene, si se reducen los candidatos o si se degrada a la fusión cuando tarda demasiado.
- **¿Por qué la caché semántica puede servirle a Celia la respuesta de Óscar?**
  Respuesta: Porque un acierto de caché se salta toda la tubería, incluido el filtro de permisos. Si la clave es solo la pregunta, una pregunta parecida de otra persona recibe la respuesta guardada. La clave debe llevar los grupos (o el usuario) y la versión del índice.
- **Una respuesta cacheada cita un documento que se acaba de borrar. ¿Qué falló?**
  Respuesta: La caché es una copia más del dato y no se invalidó con el borrado. Se resuelve con la versión del índice en la clave, la invalidación por evento y la vigencia corta.
- **¿Por qué una traza hereda la clasificación más alta de los fragmentos que usó y no guarda por omisión el texto?**
  Respuesta: Porque el texto puede contener datos de documentos confidenciales o datos personales: la retención se rige por el dato más sensible y, al no guardar el texto salvo en una muestra, el registro no se vuelve otro almacén que haya que borrar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la entrega en flujo de tokens (*streaming*) y cómo hacen los servidores para mostrar el primer token antes de terminar la respuesta?
   Pista: busca «server-sent events LLM streaming time to first token».
2. ¿Qué es OpenTelemetry y qué son un tramo (*span*) y una traza?
   Pista: busca «OpenTelemetry traces spans concepts».
3. ¿Qué es el índice de estabilidad poblacional (*population stability index*) y cómo se usaría para vigilar si las preguntas de esta semana se parecen a las del conjunto dorado?
   Pista: busca «population stability index embeddings drift».
4. ¿Qué dice el artículo «The Tail at Scale» sobre las latencias de cola y qué son las solicitudes cubiertas (*hedged requests*)?
   Pista: busca «The Tail at Scale Dean Barroso hedged requests».
5. ¿Qué es un interruptor de circuito (*circuit breaker*) y cómo ayuda a degradar un servicio con gracia cuando una pieza falla?
   Pista: busca «circuit breaker pattern resilience».

## Para saber más

### Para saber más

- [NIST AI 600-1: perfil de IA generativa](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) · los riesgos de la IA generativa y sus acciones, en inglés
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) · el marco de gestión de riesgos del que cuelga el perfil, en inglés
- [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) · cómo nombrar tramos y atributos de IA generativa, en inglés
- [Langfuse](https://github.com/langfuse/langfuse) · una plataforma de observabilidad de aplicaciones con modelos que se puede instalar en casa, en inglés
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) · observabilidad y evaluación de aplicaciones con modelos, en inglés
- [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/) · por qué importan las colas de latencia, en inglés
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) · los percentiles y las señales de un servicio, en el libro de SRE (site reliability engineering, ingeniería de confiabilidad de sitios), en inglés
- [GPTCache](https://github.com/zilliztech/GPTCache) · un ejemplo de caché semántica de código abierto, en inglés
- [Observabilidad y FinOps (Plataforma agéntica empresarial)](https://aaramirez.github.io/plataforma-agentica-empresarial/18-observabilidad-y-finops.html) · el costo por grupo y la correlación de ejecuciones
- [Gobierno (IA responsable)](https://aaramirez.github.io/ia-responsable/07-gobierno.html) · cómo se organiza el gobierno de la IA en una organización
