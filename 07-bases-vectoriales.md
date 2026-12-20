---
titulo: "La base vectorial por dentro: índices, filtros, inquilinos y cuantización"
curso: "RAG en producción"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La base vectorial por dentro: índices, filtros, inquilinos y cuantización

*Una base vectorial se elige casi siempre por un gráfico de velocidad, y casi siempre se sufre por otra cosa: un filtro que devuelve menos resultados de los pedidos, un índice que nadie sabe reconstruir o un respaldo que guarda lo que debía borrarse. Este capítulo abre el índice (HNSW e IVF), muestra por qué filtrar lo cambia todo y deja escrito cómo se separan las áreas, qué es una copia y qué es la fuente de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html.

## Búsqueda exacta y aproximada: por qué no se compara contra todo

Viernes 23 de abril de 2027. Rubén Aldana llega a la reunión con Valeria Quintero con una sola diapositiva: dos barras. La primera dice «búsqueda exacta, 52.000 fragmentos: 12 ms». «Antes de pedirte un índice», dice, «quiero que veas que no lo necesitamos para esta escala.» Valeria levanta una ceja. «Entonces, ¿para qué es el ADR (*Architecture Decision Record*, registro de decisión de arquitectura)?»

> **Imagínalo así.** Buscar en una biblioteca por orden de estantes, mirando cada libro, siempre encuentra lo que existe, pero tarda más cuanto más grande es la biblioteca. Un índice es el plano que dice «los libros de contabilidad están en esa ala»: se llega rápido, aunque a veces el plano manda a un pasillo y el libro estaba en el de al lado. Rapidez a cambio de un poco de certeza: eso es un índice aproximado.

La **búsqueda exacta** (*exact search*, *brute force*, en las bases llamada *flat*) compara la pregunta contra todos los vectores y devuelve los más cercanos de verdad. Es simple, no necesita construir nada y no se equivoca. Su costo crece en línea con el número de vectores: el doble de fragmentos, el doble de tiempo. Para medirlo, la práctica de este capítulo multiplica una matriz de 52.000 × 1.024 por un vector con NumPy; en la computadora donde se escribió esto tardó una mediana de 12 ms. A la escala de la empresa ficticia, la búsqueda exacta es viable, y es un dato que casi nadie mide antes de comprar una base.

Entonces, ¿por qué un índice? Hay tres razones honestas. La primera es el crecimiento: 52.000 fragmentos son los de hoy, y cada fuente nueva, cada versión conservada y cada cambio de partición los multiplica, con la misma latencia exigida (p95 de 3 s para toda la consulta). La segunda, la concurrencia: 12 ms de cómputo por consulta no escalan a muchas consultas a la vez. La tercera, que el índice aproximado es lo que traen todas las bases, y conviene entenderlo porque se rompe de formas que la búsqueda exacta no conoce, sobre todo con filtros. Y una cuarta, que sirve para el resto del capítulo: la búsqueda exacta queda como **referencia**. Para saber si el índice aproximado se equivoca se compara con ella.

Los dos índices más usados, **HNSW** (*Hierarchical Navigable Small World*, mundo pequeño navegable jerárquico) e **IVF** (*inverted file*, archivo invertido), se explican en la sección siguiente. Un **vecino más cercano aproximado** (*approximate nearest neighbor*, **ANN**) es justo eso: una búsqueda que devuelve vecinos muy cercanos, sin garantizar que sean los más cercanos, a cambio de mirar una fracción del índice. La calidad se mide con la **exhaustividad** (*recall*) del índice: de los diez vecinos que devolvería la búsqueda exacta, cuántos devuelve el índice. No es la exhaustividad del RAG (que el fragmento correcto esté entre los cinco primeros): es una exhaustividad de la base, previa y distinta, y hay que cuidar no mezclarlas.

*Diagrama: **Exacta: compara contra todo. Aproximada: recorre un camino.** A la izquierda, la búsqueda exacta traza una distancia a cada vector: en el juguete de la práctica son 3.000, y el resultado es exacto. A la derecha, un índice HNSW salta por el grafo y visita solo unos cientos de vectores: con `ef` 40 encuentra el 80 % de los vecinos exactos con 167 distancias; con `ef` 160, el 98 % con 541. El esfuerzo extra se paga en pasos, no en espacio.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-1))

## HNSW e IVF: dos índices aproximados y sus perillas

Los dos índices que se encuentran en casi toda base vectorial son **HNSW** e **IVF**.

**HNSW**, propuesto por Malkov y Yashunin ([arXiv 1603.09320](https://arxiv.org/abs/1603.09320)), construye un grafo en el que cada vector se conecta con sus vecinos cercanos, y lo organiza en capas. Cada vector nuevo recibe una capa máxima al azar con una distribución que hace que pocos lleguen arriba. La capa de arriba tiene pocos nodos y saltos largos, como los vuelos entre ciudades; la de abajo tiene todos y saltos cortos, como las calles. La búsqueda entra por la capa más alta, avanza al vecino más cercano a la pregunta, baja una capa cuando no mejora y repite. En la capa base mantiene una lista de candidatos y devuelve los mejores. Es la misma idea que ir de una ciudad a otra: primero el avión, después el tren, al final a pie.

*Diagrama: **HNSW: de los saltos largos a los vecinos cercanos.** La capa 2, arriba, tiene pocos nodos; la capa 1 tiene más; la capa 0 los tiene todos. El camino rosa entra por el nodo de entrada, avanza al vecino más cercano de la pregunta, baja cuando no mejora y en la capa 0 explora los candidatos. Abajo, las tres perillas: `m` (vecinos por nodo), `ef_construction` (candidatos al construir) y `ef_search` (candidatos al buscar).* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-2))

Tiene tres perillas, con los valores por omisión de la documentación de pgvector entre paréntesis:

- **`m`** (16): el máximo de conexiones de cada nodo por capa (en el artículo original, el doble en la capa base). Más conexiones, más memoria y mejor exhaustividad, y un índice más lento de construir.
- **`ef_construction`** (64): cuántos candidatos se evalúan al insertar cada vector. Más alto da un grafo mejor y una construcción más lenta; se paga una vez.
- **`ef_search`** (40 en pgvector, `hnsw.ef_search`): cuántos candidatos se mantienen al buscar. Es la perilla que se mueve en producción, consulta por consulta, para cambiar exhaustividad por latencia.

**IVF** hace otra cosa: agrupa los vectores en **listas** (*lists*), cada una alrededor de un centroide, y al buscar compara la pregunta con los centroides y mira solo las `probes` listas más cercanas. Es más simple y más chico que HNSW, se construye más rápido y exige tener datos antes de crearlo, porque los centroides salen de los datos. Si el vecino verdadero cayó en una lista que no se visitó, se pierde. pgvector, que lo llama IVFFlat, sugiere `lists` igual a filas / 1.000 hasta un millón de filas y raíz de filas para más; y desde la versión 1.0.0 la cantidad de listas visitadas por omisión es la raíz de `lists`.

*Diagrama: **IVF: listas, centroides y cuántas se visitan.** El espacio se divide en seis listas, cada una con su centroide (+). La pregunta se compara primero con los centroides y solo se buscan los vectores de las dos listas más cercanas (`probes` = 2); los demás no se miran. Subir `probes` mejora la exhaustividad y cuesta tiempo; `lists` se decide al construir.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-3))

La elección no es cuestión de gusto. HNSW suele dar mejor equilibrio entre exhaustividad y velocidad y admite insertar vectores en cualquier momento, a cambio de más memoria por el grafo; IVF ocupa menos y se construye antes, a cambio de peor exhaustividad a igual velocidad y de que sus centroides envejecen si los datos cambian mucho. Hay más variantes (IVF con compresión de producto, HNSW cuantizado): Milvus, por ejemplo, ofrece `IVF_FLAT`, `IVF_SQ8`, `IVF_PQ`, `HNSW` y combinaciones de HNSW con cuantización. La empresa ficticia elige HNSW con `m` 16 y `ef_construction` 64 (los valores por omisión de pgvector) y mide, en lugar de ajustar de memoria.

La memoria del índice, en **RAM** (memoria de trabajo del servidor), es la del capítulo 6 más el grafo: con `m` 16, cada vector guarda decenas de enlaces, y eso se suma a los 213 MB de los vectores (se mide en la base real, porque depende de la implementación).

> **Laboratorio interactivo: Recorre un HNSW: sigue la búsqueda por capas y mira cómo cambian la exhaustividad y los pasos al mover las perillas**
>
> Empieza con `ef_search` 3 y mira cuántos de los tres vecinos verdaderos encuentra la búsqueda y cuántos nodos visita. Súbelo a 10 y a 20. Baja `m` a 2: el grafo tiene menos enlaces, ¿qué pasa con la exhaustividad? Mueve la pregunta con «Otra pregunta» y comprueba si el índice acierta en todas partes por igual.
>
> Toca el mapa para mover la pregunta, o usa los deslizadores o las flechas con el mapa enfocado. Son 70 puntos fijos en un plano; un índice real tiene decenas de miles de vectores de cientos de dimensiones.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-lab-1

### Práctica (en la terminal): Un HNSW de juguete: mide la exhaustividad contra la búsqueda exacta

Vas a construir un HNSW de un centenar de líneas en Python y a medir, contra la búsqueda exacta, qué exhaustividad logra con distintos `m` y `ef`. Es un juguete: 3.000 vectores de 32 dimensiones en 40 grupos, sin optimizaciones. Sirve para ver las perillas y no para producir. Usa NumPy en un entorno virtual:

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

Guarda este programa como `hnsw_juguete.py`:

```
"""Un HNSW de juguete (capas, M, ef_construction, ef de busqueda) para ver como se comporta. No es para produccion."""
import heapq
import math
import random
import sys

import numpy as np

class HNSW:
    def __init__(self, vectores, M=16, ef_construction=64, semilla=1):
        self.v = vectores
        self.M, self.M0 = M, 2 * M          # maximo de vecinos por capa (en la capa 0 es el doble)
        self.ef_c = ef_construction
        self.capas = []                     # capas[l] = {nodo: [vecinos]}
        self.nivel = {}
        self.entrada = None
        self.visitados = 0                  # distancias calculadas (el "costo" de la busqueda)
        self.rng = random.Random(semilla)
        for i in range(len(vectores)):
            self._insertar(i)

    def _d(self, a, b):                     # distancia coseno entre dos nodos o un vector
        va = self.v[a] if isinstance(a, int) else a
        vb = self.v[b] if isinstance(b, int) else b
        self.visitados += 1
        return 1.0 - float(va @ vb)

    def _buscar_capa(self, q, entradas, ef, capa, acepta=None):
        """Busqueda best-first en una capa. 'acepta' decide que nodos pueden quedar en el resultado."""
        visto = set(entradas)
        cand, res = [], []
        for e in entradas:
            d = self._d(q, e)
            heapq.heappush(cand, (d, e))
            if acepta is None or acepta(e):
                heapq.heappush(res, (-d, e))
        while cand:
            d, c = heapq.heappop(cand)
            if len(res) >= ef and d > -res[0][0]:
                break
            for n in self.capas[capa][c]:
                if n in visto:
                    continue
                visto.add(n)
                dn = self._d(q, n)
                if len(res) < ef or dn < -res[0][0]:
                    heapq.heappush(cand, (dn, n))
                    if acepta is None or acepta(n):
                        heapq.heappush(res, (-dn, n))
                        if len(res) > ef:
                            heapq.heappop(res)
        return sorted((-d, n) for d, n in res)

    def _insertar(self, i):
        nivel = int(-math.log(1.0 - self.rng.random()) / math.log(self.M))
        self.nivel[i] = nivel
        while len(self.capas) <= nivel:
            self.capas.append({})
        for l in range(nivel + 1):
            self.capas[l][i] = []
        if self.entrada is None:
            self.entrada = i
            return
        q, ep = self.v[i], [self.entrada]
        for l in range(len(self.capas) - 1, nivel, -1):
            ep = [self._buscar_capa(q, ep, 1, l)[0][1]]
        for l in range(min(nivel, self.nivel[self.entrada]), -1, -1):
            cand = self._buscar_capa(q, ep, self.ef_c, l)
            maximo = self.M0 if l == 0 else self.M
            vecinos = [n for _, n in cand[:self.M]]
            self.capas[l][i] = list(vecinos)
            for n in vecinos:
                self.capas[l][n].append(i)
                if len(self.capas[l][n]) > maximo:
                    mejores = sorted(self.capas[l][n], key=lambda x: 1.0 - float(self.v[n] @ self.v[x]))
                    self.capas[l][n] = mejores[:maximo]
            ep = [n for _, n in cand]
        if nivel > self.nivel[self.entrada]:
            self.entrada = i

    def buscar(self, q, k=10, ef=40, acepta=None):
        ep = [self.entrada]
        for l in range(len(self.capas) - 1, 0, -1):
            ep = [self._buscar_capa(q, ep, 1, l)[0][1]]
        res = self._buscar_capa(q, ep, max(ef, k), 0, acepta)
        return [n for _, n in res[:k]]

def datos(n=3000, dim=32, temas=40, semilla=3):
    rng = np.random.default_rng(semilla)
    centros = rng.standard_normal((temas, dim))
    v = centros[rng.integers(0, temas, n)] + 0.7 * rng.standard_normal((n, dim))
    return (v / np.linalg.norm(v, axis=1, keepdims=True)).astype(np.float32)

def exacto(v, q, k=10, permitido=None):
    s = v @ q
    if permitido is not None:
        s = np.where(permitido, s, -9.0)
    return list(np.argsort(-s)[:k])

if __name__ == "__main__":
    N = 3000
    v = datos(N)
    rng = np.random.default_rng(9)
    consultas = v[rng.choice(N, 100, replace=False)] + 0.15 * rng.standard_normal((100, v.shape[1])).astype(np.float32)
    consultas /= np.linalg.norm(consultas, axis=1, keepdims=True)
    print(f"{N} vectores de {v.shape[1]} dimensiones, 100 consultas, top 10")
    print(f"{'M':>3} {'capas':>5} {'ef':>4} {'exhaustividad':>14} {'distancias por consulta':>24}")
    for M in (4, 16):
        g = HNSW(v, M=M, ef_construction=64)
        for ef in (10, 20, 40, 80, 160):
            g.visitados = 0
            r = np.mean([len(set(g.buscar(q, 10, ef)) & set(exacto(v, q))) / 10 for q in consultas])
            print(f"{M:>3} {len(g.capas):>5} {ef:>4} {r:>14.2f} {g.visitados / len(consultas):>24.0f}")
    print(f"(comparar con la busqueda exacta: {N} distancias por consulta)")

    # Cuanto cuesta la busqueda exacta a la escala de la empresa ficticia: 52.000 fragmentos de 1.024 dimensiones
    import time
    grande = np.random.default_rng(1).standard_normal((52_000, 1024)).astype(np.float32)
    q = grande[0]
    tiempos = []
    for _ in range(30):
        t = time.perf_counter()
        np.argsort(-(grande @ q))[:10]
        tiempos.append((time.perf_counter() - t) * 1000)
    print(f"Busqueda exacta de 52.000 x 1.024 en esta maquina: mediana {np.median(tiempos):.0f} ms ({grande.nbytes / 1e6:.0f} MB)")
```

```
# Windows
python hnsw_juguete.py

# macOS y Linux
python3 hnsw_juguete.py
```

La salida en esta máquina (la última línea depende de tu computadora):

```
3000 vectores de 32 dimensiones, 100 consultas, top 10
  M capas   ef  exhaustividad  distancias por consulta
  4     5   10           0.34                       72
  4     5   20           0.44                      101
  4     5   40           0.54                      136
  4     5   80           0.66                      205
  4     5  160           0.82                      367
 16     3   10           0.72                      125
 16     3   20           0.75                      140
 16     3   40           0.80                      167
 16     3   80           0.92                      283
 16     3  160           0.98                      541
(comparar con la busqueda exacta: 3000 distancias por consulta)
Busqueda exacta de 52.000 x 1.024 en esta maquina: mediana 12 ms (213 MB)
```

1. Compara las filas con `ef` 10 y `ef` 160 para `m` 16: cuánto sube la exhaustividad y cuánto suben las distancias.
2. Compara `m` 4 y `m` 16 con el mismo `ef`. ¿Cuál se acerca antes a 1?
3. Cambia `ef_construction=64` por `16` en el segundo `HNSW(...)` y vuelve a medir.

**Qué observar:** la exhaustividad sube con `ef` y las distancias también: con `m` 16, de 0,72 y 125 distancias (`ef` 10) a 0,98 y 541 (`ef` 160), y aun así menos que las 3.000 de la búsqueda exacta. Con `m` 4 el grafo tiene pocos enlaces y se queda en 0,82 incluso con `ef` 160. La última línea mide la búsqueda exacta a la escala de la empresa: 12 ms en esta máquina. El índice no es gratis ni siempre necesario: se justifica por el crecimiento y la concurrencia, y se verifica contra la búsqueda exacta.

## Filtros por metadatos antes, durante o después de buscar

El problema que más sorprende llega con los permisos. Una persona de atención solo puede ver los fragmentos de `grp-atencion`: ¿cuándo se aplica ese filtro? Hay tres momentos, y el resultado cambia.

**Después de buscar** (*post-filtering*): el índice devuelve los `ef` candidatos más cercanos y recién entonces se descartan los que la persona no puede ver. Es lo más fácil de hacer y falla de la peor manera: si el 90 % del índice no es suyo, de 40 candidatos quedan 4 y la persona recibe cuatro fragmentos aunque existieran muchos más. No hay fuga; hay pérdida, y es silenciosa.

**Durante el recorrido** (*filtered search*, *in-search filtering*): el recorrido del grafo pasa por todos los nodos, pero solo los permitidos entran al resultado. Devuelve siempre los `k` pedidos, y si el filtro es muy estrecho el recorrido casi visita todo el índice. Por eso Qdrant, que lo llama *filterable HNSW*, agrega aristas pensadas para cada valor indexado del campo, y solo las construye si el índice del campo se creó antes que el HNSW. OpenSearch ofrece filtrado eficiente con sus motores Lucene, Faiss y JVector.

**Antes de buscar** (*pre-filtering*): se calcula primero el subconjunto permitido y se busca solo ahí, con búsqueda exacta si es chico. Funciona cuando el subconjunto es pequeño; deja de funcionar cuando es grande.

pgvector hace una cuarta cosa: **recorridos iterativos** (*iterative index scans*), disponibles desde la versión 0.8.0 (octubre de 2024) y activados por omisión para HNSW en la 1.0.0 (8 de diciembre de 2026). Si tras filtrar faltan resultados, el índice sigue buscando más candidatos, hasta reunirlos o hasta un tope (`hnsw.max_scan_tuples`, 20.000 por omisión). Las preguntas frecuentes del README, «¿por qué hay menos resultados después de agregar un índice HNSW?», responden con los topes de recorrido y con los recorridos iterativos: antes de la 1.0 había que activarlos a mano. Es lo que hace la práctica siguiente con un `ef` que se duplica.

*Diagrama: **Filtrar después, durante o con búsqueda iterativa.** Resultados en el juguete de 3.000 fragmentos, con `k` = 10 y `ef` = 40, según qué parte del índice puede ver la persona. Después de buscar: con 10 % visible quedan 4 resultados; con 2 %, 1. Durante el recorrido: siempre 10, pero con 2 % visible calcula 2.778 de las 3.000 distancias. Con búsqueda iterativa (repite con un `ef` mayor): 10 resultados, con 797 distancias al 10 % y 3.437 al 2 %. Con pocos valores distintos sirven los índices parciales o las particiones por grupo.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-4))

> **Laboratorio interactivo: Filtrar después rompe: aplica un filtro de permisos antes y después de buscar y mira cuántos resultados quedan**
>
> Elige a Celia y «Después de buscar» con 8 candidatos: ¿cuántos de los 5 fragmentos pedidos le llegan? Cambia a «Durante el recorrido» y a «Búsqueda iterativa». Después elige a Germán, que tiene casi nada en la lista de arriba, y baja el tope de la búsqueda iterativa a 8. ¿Con qué combinación de persona y modo se queda sin resultados aunque existan fragmentos para él?
>
> La pregunta es Q-001 («¿hasta qué monto puedo aprobar un reembolso…?»). La lista es el orden de similitud de 24 fragmentos del minicorpus, fijo y ilustrativo.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-lab-2

### Práctica (en la terminal): Filtrar después, durante o con búsqueda iterativa

Con el HNSW de la práctica anterior (guárdalo en la misma carpeta como `hnsw_juguete.py`), vas a repartir los 3.000 fragmentos entre grupos y a medir qué pasa cuando una persona solo ve el 50 %, el 10 % o el 2 %. Guarda este programa como `filtros.py`:

```
"""Filtrar despues, durante o con busqueda iterativa: cuantos resultados quedan (usa hnsw_juguete.py)."""
import numpy as np

from hnsw_juguete import HNSW, datos, exacto

N, K, EF = 3000, 10, 40
v = datos(N)
g = HNSW(v, M=16, ef_construction=64)
rng = np.random.default_rng(5)
consultas = v[rng.choice(N, 100, replace=False)] + 0.15 * rng.standard_normal((100, v.shape[1])).astype(np.float32)
consultas /= np.linalg.norm(consultas, axis=1, keepdims=True)

print(f"{N} fragmentos, K = {K}, ef = {EF}. Cada fragmento tiene un grupo; la persona solo ve un grupo.")
print(f"{'visible':>8} | {'despues: resultados':>20} | {'durante: resultados':>20} {'distancias':>11} | {'iterativa: resultados':>22} {'distancias':>11}")
for grupos in (2, 10, 50):  # 50 % , 10 % y 2 % del indice
    grupo = rng.integers(0, grupos, N)
    suyo = grupo == 0
    out = {"despues": [], "durante": [], "iter": []}
    costo = {"durante": 0, "iter": 0}
    for q in consultas:
        # 1) Despues: los mejores EF del indice, y luego se quitan los que no puede ver
        r = [n for n in g.buscar(q, EF, EF) if suyo[n]][:K]
        out["despues"].append(len(r))
        # 2) Durante: el recorrido pasa por todo, pero solo los permitidos entran al resultado
        g.visitados = 0
        r = g.buscar(q, K, EF, acepta=lambda n: bool(suyo[n]))
        out["durante"].append(len(r))
        costo["durante"] += g.visitados
        # 3) Iterativa: filtrar despues, y si faltan resultados, repetir con un ef mayor (hasta un tope)
        g.visitados = 0
        ef = EF
        while True:
            r = [n for n in g.buscar(q, ef, ef) if suyo[n]][:K]
            if len(r) >= K or ef >= 2560:
                break
            ef *= 2
        out["iter"].append(len(r))
        costo["iter"] += g.visitados
    print(f"{100 / grupos:>7.0f}% | {np.mean(out['despues']):>20.1f} | {np.mean(out['durante']):>20.1f} {costo['durante'] / len(consultas):>11.0f} | {np.mean(out['iter']):>22.1f} {costo['iter'] / len(consultas):>11.0f}")
```

```
# Windows
python filtros.py

# macOS y Linux
python3 filtros.py
```

La salida en esta máquina:

```
3000 fragmentos, K = 10, ef = 40. Cada fragmento tiene un grupo; la persona solo ve un grupo.
 visible |  despues: resultados |  durante: resultados  distancias |  iterativa: resultados  distancias
     50% |                 10.0 |                 10.0         258 |                   10.0         162
     10% |                  4.0 |                 10.0        1065 |                   10.0         797
      2% |                  1.0 |                 10.0        2778 |                   10.0        3437
```

1. Mira la columna «después»: cuántos resultados de 10 quedan en cada caso.
2. Compara las distancias de «durante» e «iterativa» al 2 %.
3. Cambia `EF = 40` a `EF = 200` y vuelve a correr. ¿Se arregla «después» con 2 % visible? (Pista: con un 2 % visible, 200 candidatos traen en promedio 4 permitidos; para reunir 10 harían falta unos 500, porque 10 / 0,02 = 500.)

**Qué observar:** con el 50 % visible, los tres métodos devuelven 10. Con el 10 %, «después» devuelve 4 y con el 2 %, 1: la pérdida crece cuanto más estrecho es el permiso, y es silenciosa porque no hay error. «Durante» e «iterativa» devuelven siempre 10, pero con el 2 % miran casi todo el índice (2.778 y 3.437 distancias de 3.000 vectores), que es exactamente el trabajo que el índice quería evitar. Un permiso muy estrecho es, en el fondo, una búsqueda exacta sobre un subconjunto, y las bases lo resuelven con particiones o con aristas pensadas para el filtro. La conclusión de diseño: el filtro de permisos va dentro de la búsqueda (capítulo 13), y se mide con el conjunto dorado de las preguntas cruzadas.

## Inquilinos (*multi-tenancy*): una colección por área o un filtro en una sola

Un **inquilino** (*tenant*, *multi-tenancy*) es una parte de los datos que debe verse como independiente de las demás: un cliente, un área, una clasificación. La empresa ficticia tiene cuatro fuentes y cuatro grupos, y hay un documento, el manual de técnicos `MAN-TEC-044`, que pueden ver `grp-tecnicos` y `grp-atencion`. Hay dos maneras de separar:

**Una colección o tabla por área.** `col-atencion`, `col-tecnicos`, `col-finanzas`. Aísla de verdad (otro índice, a veces otro cifrado) y borrar un área entera es borrar una colección. Pero un documento visible por dos grupos se guarda dos veces, hay que mantener las dos copias sincronizadas y borrar a una persona obliga a recorrer todas. Qdrant lo desaconseja para muchos inquilinos: «crear una colección separada para cada inquilino rara vez es el enfoque más eficiente», y cada clúster de Qdrant Cloud limita por omisión las colecciones a 1.000. pgvector, por su parte, recomienda para esto la partición por lista o tablas separadas.

**Una colección con un campo de grupos y un filtro en cada consulta.** Cada fragmento lleva `grupos: ["grp-tecnicos", "grp-atencion"]` y la consulta pide «que el campo contenga alguno de los grupos de este usuario». El documento se guarda una vez, un cambio de permisos es un cambio de metadatos y la clasificación también es un campo. Su riesgo es el del apartado anterior: el filtro tiene que estar dentro del índice, y un descuido en un solo lugar de la aplicación es una fuga entre áreas. Qdrant lo resuelve marcando el campo del inquilino con `is_tenant` (desde la versión 1.11), lo que agrupa en disco los vectores de cada inquilino, y con `payload_m` distinto de cero y `m` en 0 se desactiva el grafo global y se construyen enlaces por valor del campo.

*Diagrama: **Inquilinos: una colección por área o un filtro en una sola.** A la izquierda, una colección por área: el manual `MAN-TEC-044`, que ven técnicos y atención, vive en dos colecciones y hay que mantener, y borrar, dos copias. A la derecha, una sola colección con un campo `grupos` en cada fragmento y un filtro en cada consulta: el manual se guarda una vez. Abajo, cuándo conviene cada una.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-5))

La decisión de la empresa es una colección con filtro por grupos para las áreas (muchas, con documentos compartidos y permisos que cambian cada 15 minutos) y, como excepción que el [capítulo 13](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html) desarrolla, una partición por clasificación, cada una con su propio índice, para lo de mayor clasificación. Un inquilino, en cambio, que fuera un cliente externo con contrato y cifrado propios pediría su propia colección.

## pgvector, Qdrant, OpenSearch, Milvus y servicios administrados: qué resuelve cada uno

La pregunta que hacen todos es «¿cuál es la mejor base vectorial?», y es la pregunta equivocada. La útil es «¿qué resuelve cada una y qué me queda de mi lado?». Son ejemplos del mercado a diciembre de 2026; la lista completa de opciones y sus servicios administrados es del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html).

| Opción | Qué es | Qué resuelve | Qué queda de tu lado |
|---|---|---|---|
| [pgvector](https://github.com/pgvector/pgvector) | Extensión de PostgreSQL | Vectores, texto, permisos y fragmentos en la misma base y la misma transacción; HNSW e IVFFlat; `halfvec`, `bit` y `sparsevec`; filtros con **SQL** (*Structured Query Language*, lenguaje de consulta estructurado) normal | Operar PostgreSQL; ajustar `ef_search` y los recorridos iterativos; el límite de 2.000 dimensiones indexadas para `vector` (4.000 para `halfvec`) |
| [Qdrant](https://qdrant.tech/) | Motor vectorial dedicado | Filtros dentro del recorrido, cuantización escalar, binaria y de producto, inquilinos con `is_tenant`, vectores dispersos | Un servicio más que desplegar, respaldar y asegurar |
| [OpenSearch](https://opensearch.org/) | Motor de búsqueda y analítica | Texto, vectores y filtros en un solo motor, con filtrado eficiente en Lucene, Faiss y JVector | Un clúster que dimensionar; la complejidad de un buscador |
| [Milvus](https://milvus.io/) | Base vectorial distribuida | Muchos tipos de índice (HNSW, IVF con cuantización y otros) pensados para volúmenes grandes | Operar un sistema distribuido con varias piezas |
| Servicios administrados de las nubes | Búsqueda o base vectorial como servicio | Operación, respaldo y escalado a cargo del proveedor | Dónde viven los datos, su retención y los límites del servicio (capítulo 2) |

Con esta tabla Rubén argumentó el **ADR 0009** «Índice en el PostgreSQL de la plataforma con pgvector»: HNSW con `m` 16 y `ef_construction` 64, y **una partición por clasificación** (`interno` y `confidencial`, cada una con su propio índice HNSW), que propone dentro del mismo ADR y que el capítulo 13 usa. Las razones, ninguna de velocidad: la plataforma ya opera PostgreSQL para sus registros; los permisos por documento y los fragmentos viven en la misma base y se actualizan en la misma transacción; el filtro de permisos es SQL; y para 52.000 fragmentos (y el crecimiento previsible) HNSW de pgvector alcanza, con la búsqueda exacta como referencia para medir. **Qdrant** queda como alternativa documentada para el caso de que el volumen o los filtros estrechos lo exijan. Valeria Quintero lo aprobó ese mismo viernes.

Así queda el esquema, con la sintaxis de la documentación de pgvector (no se ejecuta en las prácticas, que no requieren una base de datos):

```
CREATE EXTENSION IF NOT EXISTS vector;

-- Los documentos: una fila por versión, con su clasificación, sus grupos y su vigencia
CREATE TABLE documentos (
  doc_id text NOT NULL,
  fuente text NOT NULL,
  titulo text NOT NULL,
  version int NOT NULL,
  clasificacion text NOT NULL,
  grupos text[] NOT NULL,
  valid_from date NOT NULL,
  valid_to date,
  huella text NOT NULL,
  PRIMARY KEY (doc_id, version)
);

-- Los fragmentos, con clasificación, grupos y vigencia copiados del documento
-- para filtrar sin JOIN. Partición por lista: una por clasificación.
CREATE TABLE chunks (
  chunk_id bigint GENERATED ALWAYS AS IDENTITY,
  doc_id text NOT NULL,
  version int NOT NULL,
  texto text NOT NULL,
  contexto text,
  embedding vector(1024) NOT NULL,
  tsv tsvector,
  clasificacion text NOT NULL,
  grupos text[] NOT NULL,
  valid_from date NOT NULL,
  valid_to date,
  PRIMARY KEY (chunk_id, clasificacion)
) PARTITION BY LIST (clasificacion);
CREATE TABLE chunks_interno PARTITION OF chunks FOR VALUES IN ('interno');
CREATE TABLE chunks_confidencial PARTITION OF chunks FOR VALUES IN ('confidencial');

-- Un índice HNSW por partición (al crearlo en la tabla madre, PostgreSQL lo crea en cada una)
CREATE INDEX chunks_hnsw ON chunks USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);
CREATE INDEX chunks_tsv ON chunks USING gin (tsv);
CREATE INDEX chunks_grupos ON chunks USING gin (grupos);

-- En producción cada versión de la tubería es una tabla con la forma de chunks
-- (chunks_v1, luego chunks_v2) y la vista dice cuál atiende. El nombre lógico
-- del índice sigue siendo knowledge-main.
CREATE VIEW knowledge_main AS SELECT * FROM chunks_v1;

SET hnsw.ef_search = 100;
SELECT chunk_id, doc_id, texto
FROM knowledge_main
WHERE grupos && ARRAY['grp-atencion']
  AND valid_from <= current_date
  AND (valid_to IS NULL OR valid_to >= current_date)
ORDER BY embedding <=> $1
LIMIT 5;
```

Los filtros de permisos y de vigencia van en el `WHERE` de cada búsqueda, dentro de la consulta y nunca después de ordenar. El operador `<=>` es la distancia coseno, `&&` pregunta si dos arreglos comparten algún elemento y el índice **GIN** (*Generalized Inverted Index*, índice invertido generalizado) lo acelera. Con pocos valores distintos de un campo, la documentación de pgvector sugiere un índice parcial (`WHERE categoria = 123`); con muchos, particionar la tabla. Y la **seguridad por fila** (*row-level security*, [documentación de PostgreSQL](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)) permite que sea la propia base la que aplique el permiso, como segunda línea de defensa (capítulo 13).

## El índice como copia reconstruible: la fuente de verdad está en otro lado

Un principio que ahorra sustos: **el índice vectorial es una copia derivada**, no la fuente de verdad. La verdad son los documentos originales en sus fuentes, y el texto de cada fragmento, con sus metadatos, en una tabla propia de la plataforma. Los vectores salen de aplicar un modelo a ese texto, y se pueden recalcular.

*Diagrama: **El índice se puede reconstruir; la fuente no.** A la izquierda, la fuente de verdad: los documentos en sus fuentes y la tabla de fragmentos con su texto, metadatos y versión. En el centro, la tubería de indexación con el modelo de embeddings. A la derecha, el índice vectorial. Si se pierde o se corrompe, se reconstruye desde la fuente. Abajo, las tres protecciones: cifrado en reposo, red privada con TLS (*Transport Layer Security*, seguridad de la capa de transporte) y respaldos con vencimiento.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/07-bases-vectoriales.html#07-diagrama-6))

Tiene tres consecuencias. Primera: perder el índice es un incidente de tiempo, no de datos: se reconstruye (en horas de cómputo para 52.000 fragmentos) y mientras tanto la consulta puede degradarse a búsqueda léxica. Segunda: cada cambio de lo que genera los vectores (modelo, partición, contexto) es una reconstrucción, que el [capítulo 8](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html) hace sin cortar el servicio. Tercera: **borrar** una persona del índice no es lo mismo que borrarla de todas partes: un vector borrado en un HNSW suele quedar como borrado lógico hasta que una compactación o una reconstrucción lo elimina (pgvector, por ejemplo, documenta `VACUUM` y recomienda un `REINDEX` previo porque vaciar un HNSW tarda). El mecanismo y la prueba de borrado son del capítulo 8.

## Cifrado, red y respaldos de la base vectorial

Los vectores no son un derivado inocente: contienen información del texto, y trabajos como Vec2Text ([arXiv 2310.06816](https://arxiv.org/abs/2310.06816)) muestran que a partir de un embedding se puede reconstruir buena parte del texto original. Por eso la base vectorial se protege como la base de los documentos de los que sale, no como un índice. El [capítulo 14](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html) trata el riesgo de fondo; aquí, lo operativo.

- **Cifrado en reposo.** Los discos o volúmenes de la base, y de sus respaldos, cifrados, con las claves fuera de la base. Verifica qué ofrece tu versión de la base o el servicio administrado: algunas ediciones se apoyan en el cifrado del disco o del volumen y no en uno propio.
- **Red y TLS.** La base no tiene un puerto público: solo la alcanzan las tuberías y el servicio de consulta, dentro de una red privada, con TLS y una **cuenta de servicio** distinta para cada una, con los mínimos permisos: quien indexa escribe, quien consulta solo lee.
- **Respaldos.** El respaldo nocturno de la base de la empresa ficticia vive 35 días, más que los 30 del requisito de borrado del ADR 0008: es una **excepción documentada** por Irene Castaño y la delegada de protección de datos. No se edita: contiene lo que se había borrado de la base viva. Se documenta, se deja vencer, y si algún día se restaura, los borrados pendientes se vuelven a aplicar (capítulo 14). Como el índice es reconstruible, el respaldo que más importa es el de lo que no lo es: los documentos y la tabla de fragmentos.
- **Registros de consulta.** Qué se buscó puede ser tan sensible como el índice: se registran los identificadores de los fragmentos, no el texto, salvo lo que el capítulo 16 decida y por el plazo de la clasificación.

Irene Castaño leyó la lista y puso una condición: la prueba de restauración de un respaldo, trimestral, ejecutada en un entorno aislado y con el borrado pendiente reaplicado antes de abrir al público.

> **En la práctica.** **El viernes del ADR.** Valeria preguntó si la elección de pgvector se podía deshacer. Rubén abrió el esquema de `chunks` y mostró que el texto, los metadatos y los grupos viven en columnas normales: si un día hay que cambiar a Qdrant, se exportan los fragmentos, se recalculan o se copian los vectores y se mueve la vista `knowledge_main` del capítulo 6. «El índice es la parte barata de cambiar», dijo. «Lo caro es dejar los permisos en el índice y no en una tabla.» Antes de cerrar, Adrián pidió dejar anotada la práctica de esta semana: en las pruebas, cada índice nuevo se compara con la búsqueda exacta sobre las mismas 100 preguntas, y no entra si pierde más de un punto de exhaustividad frente a ella.

## La práctica recomendada

La práctica recomendada: **Elige la base por cómo filtra y cómo se opera, no por un benchmark de velocidad.**

Mide la búsqueda exacta antes de pedir un índice, usa la búsqueda exacta como referencia para medir el índice, prueba los filtros con permisos estrechos (no solo con el promedio), guarda el texto y los permisos en una tabla propia y trata el índice como una copia que se puede reconstruir.

## Pruébate

### Pruébate

- **¿Para qué sirve la búsqueda exacta si ya hay un índice aproximado?**
  Respuesta: Para medir el índice: se compara la lista que devuelve con la exacta y se obtiene su exhaustividad. A escala chica (52.000 fragmentos, 12 ms en el ejemplo) también puede ser suficiente.
- **¿Qué hacen `m`, `ef_construction` y `ef_search` en un HNSW?**
  Respuesta: `m` es el número de vecinos de cada nodo; `ef_construction`, cuántos candidatos se evalúan al insertar; `ef_search`, cuántos se mantienen al buscar. Las dos primeras se pagan al construir; la última se mueve en cada consulta.
- **¿Por qué filtrar después de buscar puede dejar a una persona sin resultados?**
  Respuesta: Porque el índice devuelve primero los `ef` candidatos más cercanos de todo el índice y luego se descartan los que la persona no puede ver; si casi todo es de otro grupo, quedan pocos o ninguno aunque existan otros permitidos.
- **¿Qué hace la búsqueda iterativa de pgvector?**
  Respuesta: Si tras filtrar faltan resultados, sigue buscando más candidatos hasta reunir los pedidos o llegar a un tope (`hnsw.max_scan_tuples`).
- **¿Cuándo conviene una colección por área y cuándo un filtro en una sola?**
  Respuesta: Una por área cuando hay pocos inquilinos muy distintos que necesitan aislamiento fuerte; un filtro cuando son muchos, comparten documentos o sus permisos cambian a menudo.
- **Si el índice se corrompe, ¿qué se pierde?**
  Respuesta: Tiempo, no datos: los vectores se recalculan desde la tabla de fragmentos y los documentos. Por eso la fuente de verdad se respalda aparte del índice.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo elige HNSW los vecinos de un nodo nuevo (la heurística de selección frente a quedarse con los más cercanos) y por qué importa en datos con grupos?
   Pista: busca «HNSW neighbor selection heuristic Malkov».
2. ¿Cómo se entrena un cuantizador de producto (*product quantization*) y qué pierde frente a la cuantización escalar?
   Pista: busca «product quantization vector search explained».
3. ¿Qué es DiskANN y en qué se diferencia de HNSW cuando el índice no cabe en RAM?
   Pista: busca «DiskANN Vamana graph disk».
4. ¿Cómo funciona la seguridad por fila de PostgreSQL y cómo se escribe una política `CREATE POLICY` que use el usuario de la sesión?
   Pista: busca «PostgreSQL row level security CREATE POLICY current_setting».
5. ¿Qué es `EXPLAIN (ANALYZE)` y cómo se usa para ver si una consulta usó el índice HNSW o recorrió la tabla completa?
   Pista: busca «pgvector EXPLAIN ANALYZE index scan».

## Para saber más

### Para saber más

- [Bases de datos: almacenamiento e índices](https://aaramirez.github.io/bases-de-datos/09-almacenamiento-e-indices.html) · cómo funciona un índice en una base de datos
- [HNSW: Malkov y Yashunin](https://arxiv.org/abs/1603.09320) · el artículo original, en inglés
- [pgvector](https://github.com/pgvector/pgvector) · HNSW, IVFFlat, filtros y recorridos iterativos, en inglés
- [Qdrant: multitenancy](https://qdrant.tech/documentation/guides/multiple-partitions/) · cómo separa inquilinos, en inglés
- [Qdrant: indexación](https://qdrant.tech/documentation/concepts/indexing/) · índices de carga útil y HNSW filtrable, en inglés
- [OpenSearch: filtrado eficiente de k-NN](https://docs.opensearch.org/latest/vector-search/filter-search-knn/efficient-knn-filtering/) · en inglés
- [Milvus: índices explicados](https://milvus.io/docs/index-explained.md) · los tipos de índice, en inglés
