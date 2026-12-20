---
titulo: "Elegir el modelo de embeddings: idioma, tamaño, costo y dónde corre"
curso: "RAG en producción"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/rag-en-produccion/06-embeddings.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Elegir el modelo de embeddings: idioma, tamaño, costo y dónde corre

*Un modelo de embeddings es la pieza que decide qué se parece a qué, y casi nadie la mira hasta que una pregunta con un código de error devuelve el fragmento equivocado. Este capítulo compara candidatos con las preguntas de la empresa y no con una tabla pública, cuenta la memoria que ocupa cada decisión de dimensión y cuantización, decide si el texto sale de casa y deja escrito qué se rehace cuando el modelo cambia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/06-embeddings.html.

## Qué hace un modelo de embeddings en un RAG (en un repaso)

Martes 6 de abril de 2027. La partición por encabezados (capítulo 5) ya está en el índice de pruebas y Adrián Cuéllar tiene en pantalla la tabla que Rubén Aldana le pidió el lunes: tres modelos de embeddings, la misma partición, las mismas 100 preguntas con respuesta del `conjunto-dorado-v1`. «No me digas cuál suena mejor», dice Rubén. «Dime cuántas veces aparece el fragmento correcto entre los cinco primeros.»

> **Imagínalo así.** Piensa en un bibliotecario que no lee las palabras sino que cuelga cada libro en un mapa gigante, cerca de los que tratan de lo mismo. Para encontrar algo, no busca el título: ubica tu pregunta en el mapa y mira qué hay alrededor. El modelo de embeddings es quien dibuja el mapa. Si dibuja mal (si pone «reembolso» lejos de «devolución»), ninguna búsqueda posterior lo arregla.

Un **modelo de embeddings** (*embedding model*) convierte un texto en una lista de números de largo fijo, el **embedding** (se deja en inglés; en el texto, «vector»), de modo que los textos con significado parecido queden cerca. Qué es un embedding por dentro y cómo se entrena se explica en [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/02-embeddings.html); aquí interesa lo que cambia cuando el modelo es una pieza de producción. En un **RAG** (*retrieval-augmented generation*, generación aumentada por recuperación) el modelo trabaja en las dos **tuberías** (*pipelines*): en la **tubería de indexación** (*indexing pipeline*) convierte cada **fragmento** (*chunk*) una sola vez, y en la **tubería de consulta** (*query pipeline*) convierte cada pregunta, en cada consulta. Esa asimetría manda: el costo y la latencia de la pregunta se pagan 60.000 veces al mes; el de los fragmentos, una vez por cada reindexación.

*Diagrama: **Un solo modelo para guardar y para preguntar.** Arriba, la indexación: un fragmento pasa por el modelo A y su vector de 1.024 números se guarda en el índice junto con el nombre del modelo. Abajo, la consulta: la pregunta pasa por el mismo modelo, en unos 30 ms en el ejemplo, y su vector se compara con los del índice. Si el modelo cambia de un lado y no del otro, las distancias dejan de significar algo; por eso el índice recuerda con qué modelo se construyó.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-diagrama-1))

Hay dos consecuencias que se olvidan con facilidad. La primera: el modelo solo conoce lo que vio al entrenarse, y no sabe nada de los códigos, las siglas ni los nombres de producto de la empresa; los trata como sílabas sueltas. La segunda: la cercanía es una propiedad del modelo, no del texto. Dos modelos distintos ordenan los mismos fragmentos de forma distinta, y por eso la elección se mide.

*Diagrama: **El espacio de vectores, proyectado a dos dimensiones.** Los fragmentos del mismo tema quedan juntos: los de reembolsos (políticas 012 y 013, guía de reclamos), los códigos de error del equipo y las tarifas con el cierre contable. La pregunta de Celia, Q-001, cae dentro del grupo de reembolsos y sus tres vecinos más cercanos (líneas punteadas) son los fragmentos de ese tema. Es un dibujo ilustrativo: el espacio real tiene 1.024 dimensiones y no se puede dibujar.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-diagrama-2))

> **Laboratorio interactivo: Busca con vectores: mueve la pregunta en un mapa de dos dimensiones y mira qué fragmentos quedan más cerca**
>
> Empieza con Q-001 (la pregunta de Celia) y mira los tres más cercanos: las versiones 3 y 4 de la política de reembolsos quedan casi en el mismo punto. Marca «solo la versión vigente» y compara. Después elige Q-014 (el error E-214): ¿cuál es el fragmento más cercano? Mueve la pregunta un poco y mira cuándo cambia. Prueba la medida «coseno» y mira qué pasa con dos puntos que están en la misma dirección pero a distinta distancia.
>
> Toca el mapa para mover la pregunta, o usa los deslizadores o las flechas del teclado con el mapa enfocado. El mapa es ilustrativo: un modelo real usa 1.024 dimensiones.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-lab-1

## Tablas de comparación como MTEB y por qué no reemplazan tu conjunto dorado

La primera tentación es abrir una tabla pública y elegir al primero. La más conocida es **MTEB** (*Massive Text Embedding Benchmark*, banco de pruebas masivo de embeddings de texto), propuesto por Muennighoff y otros en 2022 ([arXiv 2210.07316](https://arxiv.org/abs/2210.07316)): reúne muchos conjuntos de datos de varias tareas (recuperación, clasificación, agrupamiento y otras) y su tabla pública, el [leaderboard de MTEB](https://huggingface.co/spaces/mteb/leaderboard), se actualiza con modelos nuevos. Es un buen punto de partida para armar una lista corta, y nada más.

Tiene límites que importan en producción. Promedia tareas que no son la tuya: un buen promedio puede esconder un mal resultado en recuperación de manuales en español. Sus conjuntos son públicos, así que un modelo pudo haberlos visto al entrenarse, y conviene mirar si el puntaje lo midió un tercero o lo informó quien publicó el modelo. Y no mide lo que a la empresa ficticia le duele: códigos como E-214, la sigla «NC» (nota de crédito), tablas convertidas en texto y preguntas escritas por una supervisora con prisa.

Por eso el criterio del curso es otro: el **conjunto dorado** (*golden set*, capítulo 3) decide. Adrián corrió los tres candidatos con la misma partición y las mismas 100 preguntas, y midió la **exhaustividad** (*recall*) en los cinco primeros, la fracción de preguntas cuyo fragmento correcto está entre los cinco que devuelve la búsqueda:

| Candidato | Qué es | recall@5 |
|---|---|---|
| A | Abierto, multilingüe, 1.024 dimensiones, corre en la infraestructura de la empresa | 0,66 |
| B | Por **API** (*application programming interface*, interfaz de programación) de un proveedor, multilingüe | 0,68 |
| C | Entrenado solo con texto en inglés | 0,51 |

Los tres son candidatos anónimos: los resultados son sintéticos y no se atribuyen a ningún producto. Lo que enseñan es cómo se lee una tabla así. C queda claramente atrás: 15 puntos porcentuales no son ruido. Entre A y B hay 2 puntos. Con 100 preguntas, el error estándar de una proporción cercana a 0,67 es de unos 4,7 puntos (la raíz de 0,67 × 0,33 / 100), de modo que una diferencia de 2 puntos está dentro del ruido: con otras 100 preguntas podría invertirse. Rubén propone elegir A, y la razón no es el número: A no saca texto de la casa y B sí. Cuando dos candidatos empatan, decide el requisito que no se mide en la tabla.

## Español y varios idiomas: modelos multilingües y preguntas que mezclan idiomas

C no falló por casualidad. Un modelo entrenado solo con inglés ve el español como una lengua que no conoce: «reembolso» y «devolución» no quedan cerca porque nunca los vio usarse de la misma manera. Para documentos en español hay dos familias de opciones. Los **modelos multilingües** (*multilingual models*) se entrenan con muchas lenguas a la vez y ponen en el mismo mapa un fragmento en español y una pregunta en inglés; algunos ejemplos públicos a diciembre de 2026 son [BGE-M3](https://huggingface.co/BAAI/bge-m3) (1.024 dimensiones, entradas de hasta 8.192 **tokens**, los pedazos de palabra con que un modelo cuenta el texto, más de 100 lenguas, licencia MIT, y genera vectores densos, dispersos y de varios vectores por texto), [multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large) y [Qwen3-Embedding-0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) (hasta 1.024 dimensiones, más de 100 lenguas, licencia Apache-2.0). Son ejemplos del mercado, no recomendaciones: la lista de opciones de implementación es del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html), y la decisión, de tu conjunto dorado.

La otra familia son los modelos específicos de un idioma o de un dominio, que pueden ganar en lo suyo y perder fuera. Para una empresa que escribe en español y guarda arquitectura en un repositorio con documentos en inglés, un multilingüe resuelve dos cosas a la vez.

El caso que más se olvida es el de las **preguntas que mezclan idiomas**. Un técnico escribe «¿qué hago con el error E-214 del router?» y un manual de `kb-arquitectura` dice «gateway timeout». Una atención escribe en español sobre un documento en inglés. Para no descubrirlo en producción, el conjunto dorado incluye algunas preguntas en español sobre documentos en inglés y algunas con términos en inglés dentro de una frase en español, y se mide aparte.

Dos detalles prácticos que rompen resultados sin dar error. Algunos modelos esperan un texto distinto para la pregunta y para el fragmento: un prefijo («query: » y «passage: » en la familia e5) o una instrucción para la pregunta, como la que admite Qwen3-Embedding. Si se olvida, los vectores existen y la búsqueda funciona, solo que peor. Y los modelos tienen un largo máximo de entrada: lo que sobra se corta sin aviso, así que un fragmento de 1.200 palabras en un modelo de 512 tokens se indexa solo por su principio. El largo máximo es un dato más del modelo que la partición debe respetar.

## Dimensión, embeddings Matryoshka y cuantización: memoria frente a calidad

Cada fragmento ocupa en el índice tantos números como dimensiones tenga el modelo, y cada número ocupa lo que diga su tipo. La cuenta de la empresa ficticia es corta: 52.000 fragmentos × 1.024 dimensiones × 4 bytes (un número de 32 bits, **float32**) son 213 MB de **RAM** (memoria de trabajo del servidor), sin contar el grafo del índice, que se suma encima (capítulo 7). Es poco para esta escala, y por eso conviene entender qué pasaría con un corpus 20 veces mayor, o con varios índices por área.

Hay tres perillas, y cada una cambia memoria y calidad:

- **Menos dimensiones.** Los **embeddings Matryoshka** (*Matryoshka representation learning*, aprendizaje de representaciones tipo muñeca rusa), propuestos por Kusupati y otros en 2022 ([arXiv 2205.13147](https://arxiv.org/abs/2205.13147)), se entrenan para que las primeras dimensiones ya sean un buen vector por sí solas: se puede cortar un vector de 1.024 a 256 y seguir buscando. Solo funciona sin gran pérdida con modelos entrenados así: el modelo de Qwen3 que se citó admite dimensiones de 32 a 1.024, y la API de OpenAI permite acortar sus `text-embedding-3` con el parámetro `dimensions` (de 1.536 o 3.072 dimensiones de partida). Cortar a mano el vector de un modelo que no es Matryoshka es una mala idea; y si se corta, hay que volver a normalizarlo.
- **Números más chicos.** La **cuantización** (*quantization*) guarda cada número con menos bits: **int8** (un byte, 4 veces menos memoria) o **binaria** (un bit por dimensión, 32 veces menos). La documentación de Qdrant da esos mismos factores, y la de pgvector ofrece `halfvec` (2 bytes por número), `bit` y la función `binary_quantize`.
- **Reordenar con los originales.** Con cuantización agresiva se buscan, por ejemplo, 100 candidatos con los vectores chicos y se reordenan con los vectores completos, que quedan en disco. Es lo que Qdrant llama *rescoring* y pgvector recomienda para el binario.

La memoria sale de una multiplicación; la calidad, no, y hay que medirla. El laboratorio calcula la memoria exacta y estima la caída de la exhaustividad con factores supuestos, y la práctica siguiente la mide en un corpus sintético.

*Diagrama: **Memoria y calidad: lo que ocupa cada representación.** Las barras muestran la memoria de 52.000 fragmentos de 1.024 dimensiones: 213 MB en float32, 53 en int8, 6,7 en binario (un bit por dimensión); y 53 MB si se trunca a 256 dimensiones. A la derecha, el recall@5 de un corpus sintético de juguete (la práctica siguiente): cuantizar a int8 no se nota, el binario, sin reordenar, pierde casi la mitad, el binario con reordenamiento de los 100 mejores vuelve al nivel original y truncar sin entrenar con Matryoshka cuesta mucho.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-diagrama-3))

> **Laboratorio interactivo: Dimensión y memoria: elige dimensión, cuantización y cantidad de fragmentos y mira cuánta memoria ocupa el índice y cuánto cae la exhaustividad**
>
> Parte de la cuenta del capítulo (52.000 fragmentos, 1.024 dimensiones, float32: 213 MB). Cambia la cuantización a int8 y luego a binario. Prueba «binario + reordenar» y mira dónde quedan los originales. Sube los fragmentos a un millón y mira cuándo float32 deja de caber en una máquina de 2 GB de RAM. ¿Qué combinación te deja menos memoria sin perder más de un punto de exhaustividad estimada?
>
> La memoria es una cuenta exacta (fragmentos × dimensiones × bytes), sin contar el grafo del índice. La exhaustividad es **ilustrativa**: parte de 0,66 (el candidato A del capítulo) y le aplica factores supuestos, no medidos. Mide los tuyos con el conjunto dorado.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-lab-2

### Práctica (en la terminal): Mide la memoria y la calidad de cada representación

Vas a calcular la memoria de los 52.000 fragmentos y a medir qué cuesta cuantizar o truncar en un corpus sintético: 200 temas con 100 fragmentos parecidos cada uno, y consultas que son un fragmento con ruido. Es un juguete (la varianza decae por dimensión para imitar un modelo Matryoshka), no un modelo real; sirve para ver los órdenes de magnitud. Crea una carpeta y un entorno virtual:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install numpy scikit-learn

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scikit-learn
```

Guarda este programa como `memoria_vectores.py`:

```
"""Memoria y calidad de un indice de vectores: float32, int8, binario y vectores truncados (datos sinteticos)."""
import numpy as np

# 1) La cuenta del indice de la empresa ficticia: 52.000 fragmentos de 1.024 dimensiones
FRAGMENTOS, DIM = 52_000, 1024
for nombre, bytes_por_dim in [("float32", 4), ("int8", 1), ("binario (1 bit)", 1 / 8)]:
    mb = FRAGMENTOS * DIM * bytes_por_dim / 1e6
    print(f"{nombre:16s} {mb:8.1f} MB")

# 2) Calidad en un corpus sintetico: 200 temas, 100 fragmentos por tema (todos parecidos entre si).
#    Cada consulta es el vector de UN fragmento con ruido: ese es el fragmento correcto.
#    La varianza decae por dimension, como en un modelo entrenado con Matryoshka. Es un juguete, no un modelo real.
rng = np.random.default_rng(7)
TEMAS, POR_TEMA, Q, K = 200, 100, 300, 5
peso = 1.0 / np.sqrt(1.0 + np.arange(DIM) / 120.0)
centros = rng.standard_normal((TEMAS, DIM)).astype(np.float32) * peso
base = np.repeat(centros, POR_TEMA, axis=0) + 0.55 * rng.standard_normal((TEMAS * POR_TEMA, DIM)).astype(np.float32) * peso
base /= np.linalg.norm(base, axis=1, keepdims=True)
correcto = rng.choice(len(base), Q, replace=False)
consultas = base[correcto] + 1.8 * rng.standard_normal((Q, DIM)).astype(np.float32) * peso / np.sqrt(DIM) * 4
consultas /= np.linalg.norm(consultas, axis=1, keepdims=True)

def acierto(puntajes, k=K):
    """Fraccion de consultas cuyo fragmento correcto queda entre los k primeros (recall@k)."""
    mejores = np.argsort(-puntajes, axis=1)[:, :k]
    return np.mean([c in m for c, m in zip(correcto, mejores)])

print(f"\nrecall@{K}: el fragmento correcto entre los {K} primeros ({len(base)} fragmentos, {Q} consultas)")
print(f"float32 completo             {acierto(consultas @ base.T):.2f}")

# int8: un factor por dimension, valores entre -127 y 127
escala = np.abs(base).max(axis=0) / 127
b8 = np.round(base / escala).astype(np.int8)
print(f"int8                         {acierto((consultas * escala) @ b8.T.astype(np.float32)):.2f}")

# binario: solo el signo de cada dimension; la distancia de Hamming equivale al producto de los signos
pbin = np.sign(consultas) @ np.sign(base).T
print(f"binario (1 bit)              {acierto(pbin):.2f}")

# binario + reordenar los 100 mejores con el float32 original (rescore)
resc = np.full_like(pbin, -9.0)
for i, q in enumerate(consultas):
    c = np.argsort(-pbin[i])[:100]
    resc[i, c] = base[c] @ q
print(f"binario + reordenar 100      {acierto(resc):.2f}")

# truncar a las primeras dimensiones y renormalizar (Matryoshka)
for d in (512, 256, 128):
    bt = base[:, :d] / np.linalg.norm(base[:, :d], axis=1, keepdims=True)
    qt = consultas[:, :d] / np.linalg.norm(consultas[:, :d], axis=1, keepdims=True)
    print(f"truncado a {d:4d} dimensiones   {acierto(qt @ bt.T):.2f}   ({FRAGMENTOS * d * 4 / 1e6:.0f} MB para {FRAGMENTOS} fragmentos)")
```

```
# Windows
python memoria_vectores.py

# macOS y Linux
python3 memoria_vectores.py
```

La salida (en esta máquina; las cifras de recall dependen de la semilla, pero el orden no):

```
float32             213.0 MB
int8                 53.2 MB
binario (1 bit)       6.7 MB

recall@5: el fragmento correcto entre los 5 primeros (20000 fragmentos, 300 consultas)
float32 completo             0.94
int8                         0.94
binario (1 bit)              0.53
binario + reordenar 100      0.94
truncado a  512 dimensiones   0.77   (106 MB para 52000 fragmentos)
truncado a  256 dimensiones   0.46   (53 MB para 52000 fragmentos)
truncado a  128 dimensiones   0.20   (27 MB para 52000 fragmentos)
```

1. Compara el recall@5 del float32 con el de int8 y con el del binario.
2. Mira la fila «binario + reordenar 100»: usa los bits para elegir 100 candidatos y el float32 para ordenarlos.
3. Cambia `1.8 * rng` (el ruido de la consulta) por `1.0 * rng` y por `2.4 * rng` y vuelve a correrlo.

**Qué observar:** pasar de float32 a int8 reduce la memoria 4 veces y no mueve el recall en este corpus; el binario reduce 32 veces pero pierde calidad cuando la pregunta es ruidosa, y reordenar los 100 mejores con los originales la recupera casi por completo. Truncar a 256 dimensiones cuesta mucho aquí porque el juguete no se entrenó con Matryoshka. Con menos ruido todo se acerca; con más, las diferencias se abren: la cuantización se mide con las preguntas más difíciles de tu conjunto dorado, no con las fáciles.

## Por API o en tu infraestructura: costo, latencia y qué texto sale de casa

Un modelo se consume por API de un proveedor o se corre en la infraestructura de la empresa. Las diferencias reales son cuatro.

**Qué texto sale de casa.** Con una API, cada fragmento que se indexa y cada pregunta viajan al proveedor. Para lo `interno` puede ser aceptable con un contrato adecuado; para lo `confidencial`, las reglas de Irene Castaño del **ADR 0008** (*Architecture Decision Record*, registro de decisión de arquitectura: el documento corto donde la plataforma anota qué decidió y por qué) lo permiten solo hacia modelos aprobados por la puerta de modelos y con contrato sin retención; y lo `restringido` ni siquiera entra al índice. Un modelo propio no mueve ningún dato. Esto, y no un punto de exhaustividad, es lo que inclinó la balanza hacia A.

**Costo.** Una API cobra por token de entrada. Para ver la escala con un precio hipotético de 0,10 USD por millón de tokens (inventado para la cuenta, no es de un proveedor): indexar 52.000 fragmentos de unos 400 tokens son 20,8 millones de tokens, es decir, 2,08 USD cada vez; y 60.000 preguntas al mes de unos 30 tokens son 1,8 millones, unos 0,18 USD. Con cualquier precio parecido, el costo de embeber no decide nada; lo que decide es qué sale de casa y qué se hace al cambiar de modelo. Un modelo propio cambia esa cuenta por infraestructura: un servidor con **CPU** (*central processing unit*, procesador) basta para un modelo chico o cuantizado, y una tarjeta gráfica (**GPU**) acelera la reindexación masiva. La biblioteca [fastembed](https://github.com/qdrant/fastembed), de licencia Apache-2.0, corre modelos con ONNX (*Open Neural Network Exchange*, un formato abierto de modelos) y su motor de ejecución, en CPU sin GPU, y es un ejemplo de cómo se ejecuta uno localmente.

**Latencia.** El presupuesto de la consulta (capítulo 16) asigna 30 ms al embedding de la pregunta con el modelo propio. Una API suma el viaje de red y su cola; si el proveedor tiene un mal día, la cola de la pregunta es la de tu sistema. La indexación, en cambio, no tiene prisa y tolera cualquiera de las dos.

**Control.** Un modelo propio se queda fijo: no cambia sin que lo decidas. Una API puede retirar o sustituir un modelo, y entonces la decisión de reindexar la toma el proveedor. Es el punto en que [Modelos de IA](https://aaramirez.github.io/modelos-de-ia/10-abiertos-cerrados-y-costo.html) compara modelos abiertos y cerrados con más detalle.

La decisión de la empresa ficticia queda en una línea del ADR: modelo A, abierto y multilingüe, en casa, con B por API como alternativa documentada si algún día A deja de alcanzar.

## Versionar el modelo: un índice por modelo y cuándo reindexar

Un vector solo se puede comparar con otro del mismo modelo. Si se cambia el modelo de la pregunta y no el de los fragmentos, no hay error: hay una búsqueda que ordena casi al azar. Y si el nuevo modelo tiene otra dimensión, la base se queja en voz alta (con pgvector, una columna `vector(1024)` rechaza un vector de 768); el peor caso es el silencioso, dos modelos con la misma dimensión, que la base acepta sin chistar.

La regla es **un índice por modelo**, con los metadatos que lo describen, y la consulta lee de ahí con qué modelo debe embeber:

*Diagrama: **Un índice por modelo, y una vista que decide cuál se consulta.** La tabla `chunks_v1` se construyó con el modelo A, de 1.024 dimensiones, y atiende hoy. La tabla `chunks_v2` se construye al lado con otro modelo. La vista `knowledge_main`, el nombre lógico `knowledge-main` del índice, apunta a la primera. Para cambiar: construir `chunks_v2`, evaluarla con el conjunto dorado y, si no empeora nada, mover la vista; recién entonces se borra `chunks_v1`. La consulta lee el modelo y la dimensión de los metadatos de la tabla a la que apunta la vista.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-diagrama-4))

```
indice:
  nombre_logico: knowledge-main
  vista: knowledge_main
  destino: chunks_v1
  modelo_embeddings: modelo-a
  version_modelo: "2027-04"
  dimension: 1024
  normalizado: true
  prefijo_pregunta: ""
  particion: v1-encabezados-300
  fragmentos: 52000
```

Es un formato propuesto, no un estándar. Cada campo cierra un error silencioso: `normalizado` y `prefijo_pregunta` si el cliente cambia, `particion` porque cambiarla también obliga a recalcular, y `version_modelo` porque un proveedor puede actualizar el mismo nombre. La consulta compara esos campos con su configuración al arrancar y se niega a iniciar si no coinciden.

**Cuándo se reindexa.** Siempre que cambie algo de lo que genera los vectores: el modelo o su versión, la dimensión, la normalización, los prefijos, la partición (capítulo 5) o el texto que se embebe (por ejemplo, al agregar contexto a cada fragmento). Reindexar significa volver a calcular los 52.000 vectores; cómo se hace sin cortar el servicio, con índice azul y verde, es del [capítulo 8](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html). Y como el texto de los fragmentos vive en una tabla propia (capítulo 7), reindexar no exige volver a procesar los documentos originales.

## Embeddings densos y dispersos (*sparse*): dos maneras de representar un texto

Todo lo anterior habla de **embeddings densos** (*dense embeddings*): vectores cortos, de cientos de dimensiones, donde todas las casillas tienen un valor y ninguna significa una palabra. Existe otra representación, la de los **embeddings dispersos** (*sparse embeddings*): un vector con una casilla por cada palabra del vocabulario, casi todas en cero y unas pocas con un peso. Mira la figura.

*Diagrama: **Disperso y denso: dos maneras de representar el mismo texto.** El texto es el código E-214 con su explicación. A la izquierda, el vector disperso: una casilla por palabra del vocabulario, casi todas en cero y unas pocas con peso (e-214, sincronía, red). A la derecha, el vector denso: pocas casillas, todas con valor, que no significan palabras. El disperso encuentra el código exacto y no sabe que «devolver dinero» es «reembolso»; el denso encuentra el sentido y puede confundir E-214 con E-118.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html#06-diagrama-5))

El ejemplo clásico del disperso es **TF-IDF** (*term frequency, inverse document frequency*, frecuencia de término por frecuencia inversa de documento): cada palabra pesa más cuanto más aparece en el fragmento y menos en el resto del corpus. Su pariente más usado en búsqueda es **BM25** (*Best Matching 25*), que es del [capítulo 9](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html). Hay también dispersos **aprendidos**, en los que una red decide qué palabras pesan y agrega palabras relacionadas que no estaban en el texto: SPLADE ([arXiv 2107.05720](https://arxiv.org/abs/2107.05720)) es el más citado, y BGE-M3 produce vectores densos y dispersos con el mismo modelo.

La diferencia práctica es cuándo gana cada uno. El disperso gana cuando la pregunta contiene un identificador exacto: E-214, `FAC-2027-004512`, «NC». El denso gana cuando la pregunta usa otras palabras que el documento. Las bases vectoriales ya guardan los dos: pgvector tiene el tipo `sparsevec` (se indexa hasta 1.000 valores distintos de cero por vector) y Qdrant guarda vectores dispersos, que describe como vectores con muchos ceros guardados en un formato especial. Cómo se combinan los dos es el tema del capítulo 9; aquí se ve la diferencia.

### Práctica (en la terminal): Disperso y denso sobre el mismo minicorpus

Vas a construir las dos representaciones con scikit-learn: TF-IDF (disperso) y una compresión a 6 dimensiones con SVD (*singular value decomposition*, descomposición en valores singulares), el **análisis semántico latente** (*latent semantic analysis*, LSA), que es un modelo denso clásico y diminuto entrenado con el propio corpus. No es un modelo neuronal ni se usaría en producción; sirve para ver el contraste sin descargar nada. Usa el mismo entorno de la práctica anterior y guarda este programa como `denso_y_disperso.py`:

```
"""Representacion dispersa (TF-IDF) y densa (LSA, de juguete) del mismo minicorpus: que encuentra cada una."""
import numpy as np
from sklearn.decomposition import TruncatedSVD
from sklearn.feature_extraction.text import TfidfVectorizer

FRAGMENTOS = {
    "POL-FIN-012 v4": "El centro de atención aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado. Para pequeños comercios, el reembolso se hace como nota de crédito (NC) en la factura siguiente.",
    "POL-FIN-013": "Los reembolsos de más de 100 USD requieren aprobación de finanzas, el comprobante y, por encima de 1.000 USD, la firma de la jefatura de finanzas.",
    "POL-FIN-020": "Cargos por reconexión: Hogar básico 5 USD, Hogar plus 5 USD, Comercio 12 USD. Plazo de reconexión: 24 horas después del pago.",
    "MAN-AT-021": "Ante un reclamo por cobro duplicado abre un ticket y explica a la clienta el plazo de la devolución de su dinero.",
    "MAN-AT-030 (relleno)": "La devolución del dinero, también llamada reembolso, se acredita en la cuenta de la clienta cuando finanzas confirma el comprobante.",
    "MAN-TEC-044": "E-214: sin sincronía con la red; revisar el cable de entrada y reiniciar el equipo. Si persiste, abrir una orden de trabajo.",
    "MAN-TEC-044 (E-210)": "E-210: equipo sin energía; revisar el cargador y la toma de corriente.",
    "MAN-TEC-046 (relleno)": "E-118: la luz de la red parpadea; revisar el cable y la conexión del conector, y reiniciar el equipo.",
    "FIN-CIE-003": "El cierre contable mensual concilia las facturas, las notas de crédito y los reembolsos antes del día 5.",
    "ARQ-007": "El portal de clientes usa un servicio de facturación y un servicio de tickets; la autenticación pasa por el proveedor de identidad.",
    "MAN-AT-040 (relleno)": "Guía para cambiar la contraseña del portal y recuperar el acceso a la cuenta de un cliente.",
    "MAN-TEC-050 (relleno)": "Procedimiento de instalación: verifica la señal, conecta el equipo y registra la orden de trabajo.",
}
PREGUNTAS = [
    "¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado?",
    "¿Qué significa el error E-214?",
    "¿Qué es una NC?",
    "cómo devuelvo el dinero de un cobro doble a la clienta",
]
ids = list(FRAGMENTOS)
textos = list(FRAGMENTOS.values())

# Disperso: una dimension por palabra (token). Casi todo es cero; solo cuentan las palabras que aparecen.
PALABRAS_VACIAS = ["a", "al", "el", "la", "las", "los", "un", "una", "de", "del", "en", "es", "que", "y", "o", "para", "por", "con", "su", "se", "le", "como", "hasta", "puedo", "si", "no", "me", "mi"]
disperso = TfidfVectorizer(strip_accents="unicode", lowercase=True, token_pattern=r"(?u)\b[\w-]+\b", stop_words=[w for w in PALABRAS_VACIAS])
D = disperso.fit_transform(textos)
print(f"Disperso: {D.shape[1]} dimensiones por fragmento, {D.nnz / D.shape[0]:.0f} con valor distinto de cero en promedio")

# Denso: se comprime ese espacio a 6 dimensiones con SVD (analisis semantico latente). Es un modelo clasico y
# diminuto, entrenado con este mismo corpus: sirve para ver la idea, no para producir.
svd = TruncatedSVD(n_components=6, random_state=0)
E = svd.fit_transform(D)
E /= np.linalg.norm(E, axis=1, keepdims=True) + 1e-9
print(f"Denso   : {E.shape[1]} dimensiones por fragmento, todas con valor\n")

for p in PREGUNTAS:
    qd = disperso.transform([p])
    sd = (D @ qd.T).toarray().ravel()
    qe = svd.transform(qd)
    qe /= np.linalg.norm(qe) + 1e-9
    se = E @ qe.ravel()
    print(f"Pregunta: {p}")
    for nombre, s in (("disperso", sd), ("denso   ", se)):
        top = np.argsort(-s)[:2]
        print(f"  {nombre}: " + " | ".join(f"{ids[i]} ({s[i]:.2f})" for i in top))
    print()
```

```
# Windows
python denso_y_disperso.py

# macOS y Linux
python3 denso_y_disperso.py
```

La salida en esta máquina:

```
Disperso: 109 dimensiones por fragmento, 12 con valor distinto de cero en promedio
Denso   : 6 dimensiones por fragmento, todas con valor

Pregunta: ¿Hasta qué monto puedo aprobar un reembolso por cobro duplicado?
  disperso: POL-FIN-012 v4 (0.36) | MAN-AT-021 (0.32)
  denso   : MAN-AT-021 (0.96) | POL-FIN-012 v4 (0.76)

Pregunta: ¿Qué significa el error E-214?
  disperso: MAN-TEC-044 (0.31) | POL-FIN-012 v4 (0.00)
  denso   : MAN-TEC-044 (1.00) | MAN-TEC-046 (relleno) (0.87)

Pregunta: ¿Qué es una NC?
  disperso: POL-FIN-012 v4 (0.24) | POL-FIN-013 (0.00)
  denso   : POL-FIN-012 v4 (0.98) | FIN-CIE-003 (0.86)

Pregunta: cómo devuelvo el dinero de un cobro doble a la clienta
  disperso: MAN-AT-021 (0.48) | MAN-AT-030 (relleno) (0.31)
  denso   : MAN-AT-021 (0.99) | MAN-AT-030 (relleno) (0.83)
```

1. Mira la pregunta del error E-214: los dos devuelven primero la fila correcta, pero el disperso deja al segundo en 0,00 y el denso deja a otro código de error (E-118) a solo 0,13 de distancia: si un modelo real los confundiera, el primer lugar sería el equivocado.
2. Mira Q-001: el disperso prefiere `POL-FIN-012 v4` y el denso, `MAN-AT-021`. Los dos son razonables; no coinciden.
3. Agrega al corpus un fragmento nuevo con otro código de error y mira cómo cambia el segundo lugar del denso.

**Qué observar:** el disperso trata E-214 como una palabra exacta, que casi no aparece en otros fragmentos, y por eso la encuentra; el denso (6 números por fragmento) pone los códigos de error en una misma zona, y por eso el segundo lugar, otro código, queda cerca del primero (1,00 contra 0,87). Para preguntas con sentido (Q-001), los dos traen fragmentos útiles, pero ordenan distinto. En este LSA de 12 fragmentos el denso no muestra una ventaja nítida con los sinónimos: el corpus es demasiado chico para aprender esa relación. Esa ventaja es la razón de ser de un modelo real entrenado con millones de textos, y por eso se usan las dos representaciones juntas.

> **En la práctica.** **La tabla que cerró la discusión.** Adrián presentó los tres candidatos sin nombres, con el recall@5 de cada uno y el intervalo de ruido. Rubén anotó en el ADR 0008, que ya había fijado «modelo abierto multilingüe en casa», que el candidato concreto era A por dos razones: no saca texto de la casa y está dentro del ruido de B. Valeria Quintero preguntó qué pasaba si A dejaba de alcanzar y Rubén contestó con el campo `modelo_embeddings` del índice: «lo cambiamos con otra tabla al lado y la vista». Esa semana Adrián agregó al conjunto dorado las preguntas que mezclan idiomas, y el número que había que mirar dejó de ser el promedio y pasó a ser el recall@5 por tipo de pregunta.

## La práctica recomendada

La práctica recomendada: **El mejor modelo de embeddings es el que gana en tus preguntas y corre donde tus datos pueden ir.**

Compara dos o tres candidatos con la misma partición y tu conjunto dorado, desempata con los requisitos de datos y no con un punto de diferencia, guarda el modelo, su versión y su dimensión junto al índice, y trata cualquier cambio de lo que genera los vectores como una reindexación.

## Pruébate

### Pruébate

- **¿Por qué MTEB no reemplaza al conjunto dorado?**
  Respuesta: Promedia tareas que no son las tuyas, sus conjuntos son públicos y no mide tus códigos, siglas ni tablas. Sirve para la lista corta; la decisión se toma con las preguntas de la empresa.
- **Los candidatos A y B tienen 0,66 y 0,68 de recall@5 en 100 preguntas. ¿Cuál es mejor?**
  Respuesta: No se puede decir: el error estándar con 100 preguntas es de unos 4,7 puntos y 2 puntos están dentro del ruido. Desempatan los requisitos, como que el texto no salga de casa.
- **¿Cuánto ocupan 52.000 vectores de 1.024 dimensiones en float32, int8 y binario?**
  Respuesta: 213 MB, 53 MB y 6,7 MB (sin el grafo del índice).
- **¿Por qué un modelo no entrenado con Matryoshka no se debe cortar a menos dimensiones?**
  Respuesta: Sus primeras dimensiones no están entrenadas para valer por sí solas, así que la calidad cae mucho más que en un modelo Matryoshka; y el vector cortado hay que volver a normalizarlo.
- **¿Qué pasa si la pregunta se embebe con un modelo y los fragmentos con otro de la misma dimensión?**
  Respuesta: No hay error: la base acepta los vectores y la búsqueda ordena casi al azar. Por eso el índice guarda su modelo y la consulta lo comprueba.
- **¿Cuándo gana un vector disperso y cuándo uno denso?**
  Respuesta: El disperso gana cuando la pregunta trae un identificador exacto (E-214, un número de factura, una sigla); el denso, cuando la pregunta usa otras palabras que el documento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se entrena un modelo de embeddings con una pérdida contrastiva y qué papel tienen los pares «pregunta, fragmento» y los ejemplos negativos difíciles?
   Pista: busca «contrastive learning embeddings hard negatives».
2. ¿Por qué con vectores normalizados el coseno y el producto punto ordenan igual, y qué medida de distancia espera el índice que creaste?
   Pista: busca «cosine similarity dot product normalized vectors».
3. ¿Cómo elige la cuantización escalar los límites del rango (por ejemplo, un cuantil) para convertir float32 en int8?
   Pista: busca «scalar quantization int8 quantile Qdrant».
4. ¿Qué son los embeddings de varios vectores por texto (*late interaction*, como los de ColBERT) y en qué se diferencian de uno denso?
   Pista: busca «ColBERT late interaction multi-vector».
5. ¿Qué papel tiene la regularización de dispersidad en un modelo como SPLADE y qué pasa con el tamaño del índice si se afloja?
   Pista: busca «SPLADE sparsity regularization».

## Para saber más

### Para saber más

- [Modelos de IA: embeddings](https://aaramirez.github.io/modelos-de-ia/02-embeddings.html) · qué es un embedding por dentro
- [MTEB: Massive Text Embedding Benchmark](https://arxiv.org/abs/2210.07316) · el artículo que propone el banco de pruebas, en inglés
- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147) · embeddings que se pueden acortar, en inglés
- [BGE-M3](https://huggingface.co/BAAI/bge-m3) · ejemplo de modelo multilingüe con vectores densos y dispersos, en inglés
- [Qdrant: cuantización](https://qdrant.tech/documentation/guides/quantization/) · escalar, binaria y de producto, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · tipos halfvec, bit y sparsevec, en inglés
