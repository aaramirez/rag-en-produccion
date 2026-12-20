---
titulo: "De documento a texto confiable: PDF, tablas, imágenes y escaneos"
curso: "RAG en producción"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/rag-en-produccion/04-documentos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De documento a texto confiable: PDF, tablas, imágenes y escaneos

*Antes de partir, buscar o responder hay que leer, y leer bien. Un PDF no guarda tablas ni párrafos: guarda letras con coordenadas, y un escaneo ni siquiera guarda letras. Este capítulo recorre cómo se saca texto confiable de documentos reales (tablas, columnas, escaneos y páginas con figuras), qué ficha debe acompañar a cada pedazo desde el origen y qué documentos no deben entrar al índice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/rag-en-produccion/04-documentos.html.

## Por qué la calidad de la extracción limita todo lo demás

**Jueves 1 de abril de 2027.** Rubén Aldana y Adrián Cuéllar se sientan frente a una pantalla con 30 documentos pasados por el extractor del prototipo, el mismo que Adrián escribió el 1 de marzo. Rubén no mira ningún número: lee el texto que salió, documento por documento, con el original al lado. En media hora tienen una lista corta. La tabla de `POL-FIN-020` (cargos por reconexión) salió con los nombres de los planes en un renglón y los cargos en otro. La hoja de instalación `MAN-TEC-051` salió vacía: es un escaneo. El caso copiado en `MAN-AT-087` trae el nombre, el teléfono y el número de cliente de Fabián Lugo, un cliente ficticio. Y en la carpeta de finanzas están las dos versiones de `POL-FIN-012`, sin nada que diga cuál es la vigente: el origen del «50 USD» del primer día. Ninguna de las cuatro cosas la puede arreglar un modelo de embeddings ni un reordenador.

> **Imagínalo así.** Una biblioteca recibe una donación de cajas con papeles. Antes de que el bibliotecario pueda ayudar a nadie, alguien tiene que abrirlas, fotocopiar, ordenar y rotular cada hoja. Si el que fotocopia corta la tabla a la mitad, si no puede leer una hoja manuscrita o si deja pasar la libreta de un cliente, el bibliotecario más listo del mundo trabajará con papeles malos. En un RAG, el que fotocopia es el **extractor** o **parser** (*parser*): el programa que convierte un archivo en texto con estructura.

Este es el primer eslabón de la **tubería de indexación** (*indexing pipeline*) y tiene una propiedad que lo hace especial: **cada pieza posterior solo ve lo que le entrega la anterior**. La partición no puede recomponer una tabla que llegó desordenada, el modelo de embeddings no puede vectorizar un texto que no existe y el reordenador no puede ordenar un fragmento que nadie recuperó. La **generación aumentada por recuperación** (*retrieval-augmented generation*, RAG) se explica en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/08-rag.html); aquí interesa qué le pasa a un archivo antes de que ese recorrido empiece.

Un extractor falla de tres maneras, y conviene distinguirlas porque se arreglan distinto:

- **Texto ausente.** El archivo es una imagen (un escaneo, una foto de una hoja) y no hay letras que leer. Sin **reconocimiento óptico de caracteres** (*optical character recognition*, OCR), el documento queda mudo.
- **Texto desordenado.** Las letras están, pero salen en otro orden: dos columnas que se mezclan, una tabla leída columna por columna, una nota al pie en medio de una frase.
- **Texto de más.** Encabezados y pies de página repetidos en cada hoja («Documento interno · página 7»), menús de una página web, números de línea. Ensucian los fragmentos y los vectores.

La primera comprobación es la más barata y la que más se omite: **leer una muestra a mano antes de indexar**. No hace falta un programa. Se toman 30 documentos que representen la variedad (los que tienen tablas, los escaneados, los de dos columnas) y se lee lo que salió del extractor con el original al lado. Una pregunta del conjunto dorado del [capítulo 3](https://aaramirez.github.io/rag-en-produccion/03-evaluar-primero.html) cuya respuesta no sobrevive a la extracción es una falla de extracción aunque el ranking se vea bien: ningún ajuste posterior la arregla, y gastar semanas en embeddings para un texto roto es el error más común de esta etapa.

También conviene saber por qué en el curso la versión `v1` de la tubería cambió dos cosas a la vez (extracción con estructura y partición por encabezados) y su exhaustividad@5 pasó de 0,58 a 0,66. Cuando se mide una mejora lo ideal es cambiar una pieza por vez, pero esta vez son inseparables: la partición por encabezados necesita encabezados, y solo la extracción nueva los conserva. La métrica es **exhaustividad** (*recall*) en los cinco primeros resultados, sobre las 100 preguntas con respuesta del `conjunto-dorado-v1`.

*Diagrama: **De documento a texto con estructura, con una puerta al final.** Un documento en su fuente llega a una pregunta: ¿la página tiene texto? Si no lo tiene, pasa por reconocimiento óptico o por un modelo de visión; si lo tiene, por un parser con análisis de diseño que conserva el orden, las tablas y los encabezados. Los dos caminos terminan en texto con estructura, en Markdown. Una puerta de ingesta revisa los metadatos y los datos personales: lo restringido o sin dueño no entra, lo que trae datos personales espera en cuarentena y lo demás pasa a la partición.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-diagrama-1))

## Parsers abiertos y servicios: Docling, Unstructured y extractores de las nubes

Hay tres familias de extractores, de menos a más capaces y de más a menos baratos de operar. Los productos que siguen son **ejemplos públicos del mercado a diciembre de 2026**, no recomendaciones; la lista completa de opciones de implementación y dónde vive cada dato es del [capítulo 2](https://aaramirez.github.io/rag-en-produccion/02-opciones-de-implementacion.html).

**Extractores de texto simple.** Bibliotecas como `pypdf` leen la capa de texto de un PDF y devuelven las letras con sus posiciones. Son rápidas, corren en cualquier computadora y no necesitan modelos. No entienden qué es una tabla ni una columna: entregan el texto en el orden en que el archivo lo dibujó, y hay modos (como el de «diseño» de `pypdf`) que usan las posiciones para conservar la alineación horizontal. Para documentos de texto corrido, como muchos manuales, bastan.

**Parsers con modelos de diseño.** Analizan la página como lo haría una persona: dónde hay un título, una tabla, una figura, en qué orden se lee. **Docling** (licencia MIT, de IBM Research y hoy en la fundación LF AI & Data) usa un modelo de diseño de página entrenado con el conjunto DocLayNet y otro de estructura de tablas llamado TableFormer, según su informe técnico ([arXiv 2408.09869](https://arxiv.org/abs/2408.09869)); lee PDF, DOCX, PPTX, XLSX, HTML e imágenes, exporta a Markdown, HTML y JSON, ofrece varios motores de OCR y admite ejecución local, que es lo que importa para datos sensibles. **Unstructured** (biblioteca de código abierto, con un servicio comercial aparte) devuelve una lista de **elementos** con tipo (`Title`, `NarrativeText`, `Table`…) y metadatos como el número de página, y su parámetro `strategy` elige entre `fast` (reglas, rápida), `hi_res` (modelos de diseño) y `ocr_only`; su propia documentación presenta la biblioteca abierta como punto de partida para prototipos y remite al servicio para producción, un límite que conviene leer antes de depender de ella.

**Servicios de las nubes.** Amazon Textract detecta texto impreso y manuscrito, formularios, tablas y diseño en imágenes y escaneos; Azure Document Intelligence tiene un modelo de diseño (*layout*) que devuelve su resultado también en Markdown; Google Cloud Document AI ofrece análisis de diseño y reconocimiento óptico empresarial. Son los que mejor resuelven los casos difíciles sin que el equipo opere modelos, y a cambio **el documento completo sale hacia el proveedor**, incluidos los confidenciales. En la empresa ficticia eso decidió: el ADR 0008 (el **registro de decisión de arquitectura**, *architecture decision record*, que aprobó Valeria Quintero el 12 de marzo) fijó un extractor abierto que corre dentro de la infraestructura, con Docling como ejemplo, y dejó un servicio de una nube como alternativa documentada, sujeta a las excluyentes de Irene Castaño.

| Familia | Entrega | Dónde corre | Qué vigilar |
|---|---|---|---|
| Texto simple (`pypdf`) | Letras y posiciones | Cualquier máquina | Tablas y columnas se pierden; no lee escaneos |
| Parser con diseño (Docling, Unstructured `hi_res`) | Elementos, tablas, Markdown | En casa, con modelos de imagen | Más lento; licencias de los modelos; GPU (*graphics processing unit*, tarjeta gráfica) opcional |
| Servicio de una nube | Texto, tablas, formularios | En el proveedor | Residencia y retención del documento; costo por página |

La elección no sale de una tabla de características. Sale de correr los candidatos sobre la misma muestra de 30 documentos y comparar, pregunta por pregunta, cuáles sobreviven: con el conjunto dorado ya armado, medir un extractor es repetir lo que se hizo para medir el sistema.

## Tablas, encabezados y listas: conservar la estructura

Un PDF no tiene tablas. Tiene **letras con coordenadas**: «Comercio» en (50, 650), «12» en (200, 650). Lo que a la vista es una tabla es una coincidencia de posiciones, y reconstruirla es un problema de geometría: agrupar letras en renglones por su altura, en columnas por su posición horizontal, y decidir qué celdas se combinan. Un extractor simple no lo intenta; uno con modelo de estructura de tablas sí.

La falla clásica es la de `POL-FIN-020`. Algunos generadores de PDF escriben la tabla columna por columna, y un extractor que sigue el orden del archivo entrega primero los nombres de los planes, luego los cargos y después los plazos. Nadie, ni una persona ni un modelo, puede saber cuál `12` es el de «Comercio» si los números llegan sin sus filas. La pregunta `Q-027` («¿Cuánto cuesta reconectar a un comercio?», respuesta: 12 USD) se vuelve imposible desde el primer eslabón.

*Diagrama: **La misma tabla, tres extractores.** Arriba, la tabla del PDF con tres planes. El extractor A, de texto plano, entrega las columnas una tras otra y separa «Comercio» de su cargo de 12: la pregunta `Q-027` falla. El extractor B, con diseño, conserva las filas por posición y responde, pero deja espacios sueltos y no marca el encabezado. El extractor C, con estructura, entrega una tabla Markdown con su encabezado y una fila por plan.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-diagrama-2))

Tres decisiones hacen que una tabla sobreviva a todo el recorrido:

1. **Que salga como tabla**, no como texto. Markdown sirve para tablas simples; las que tienen celdas combinadas necesitan HTML o JSON, que Markdown no puede expresar.
2. **Que no se corte al partir.** Una tabla se trata como una unidad (capítulo 5): si cabe, va entera en un fragmento. Si es tan larga que no cabe, cada trozo debe repetir la fila de encabezado: el partidor de Docling lo hace por omisión con la opción `repeat_table_header`. Un renglón sin su encabezado («12 | 24 h») no dice de qué es.
3. **Que se pueda citar.** El número de página y la posición de la tabla se guardan como metadatos, para que la respuesta enlace a la hoja de origen (capítulo 11).

Los **encabezados** y las **listas** pasan por lo mismo. Un título de sección es información: «Pequeños comercios» le dice a quien lee de qué trata el párrafo siguiente, y es el corte natural para partir (capítulo 5). Un buen extractor recupera la jerarquía (título, sección, subsección) y la lista con sus viñetas. Y un buen filtro de limpieza quita lo que se repite en cada hoja: encabezados de página, pies, numeración.

### Práctica (en la terminal): Tres extractores sobre la misma tabla

Vas a construir un PDF mínimo con la tabla de `POL-FIN-020` escrita columna por columna y a extraerla de tres maneras con `pypdf`: texto plano, texto con diseño y un extractor propio de unas 20 líneas que usa las posiciones para armar una tabla Markdown. No hace falta descargar nada: el PDF se escribe desde el propio programa (sin tildes, para no complicar la fuente). Crea una carpeta y un entorno virtual:

```
# Windows
python -m venv .venv
.venv\Scripts\activate
pip install pypdf

# macOS y Linux
python3 -m venv .venv
source .venv/bin/activate
pip install pypdf
```

1. Guarda este programa como `extractores.py`:

```
"""Tres maneras de extraer la misma tabla de un PDF (pypdf, sin modelos ni claves).

El PDF se escribe aqui mismo, a mano, con el texto de POL-FIN-020 (sintetico).
"""
import io
import re

from pypdf import PdfReader

# 1. Un PDF minimo con un titulo, una tabla de 3 columnas y una nota al pie.
#    Cada tupla es (x, y, tamano, texto). Las celdas de una fila comparten la misma y.
ELEMENTOS = [
    (50, 780, 16, "POL-FIN-020 Cargos por reconexion"),
    (50, 750, 11, "Cargo que se cobra al cliente cuando se reconecta el servicio."),
    # Muchos generadores de PDF escriben la tabla columna por columna, no fila por fila.
    (50, 710, 11, "Plan"), (50, 690, 11, "Hogar basico"), (50, 670, 11, "Hogar plus"), (50, 650, 11, "Comercio"),
    (200, 710, 11, "Cargo (USD)"), (200, 690, 11, "5"), (200, 670, 11, "5"), (200, 650, 11, "12"),
    (330, 710, 11, "Plazo"), (330, 690, 11, "24 h despues del pago"),
    (330, 670, 11, "24 h despues del pago"), (330, 650, 11, "24 h despues del pago"),
    (50, 610, 11, "El plazo se cuenta desde que se acredita el pago."),
]

def construir_pdf(elementos):
    contenido = "BT\n"
    for x, y, tam, texto in elementos:
        contenido += f"/F1 {tam} Tf 1 0 0 1 {x} {y} Tm ({texto}) Tj\n"
    contenido += "ET"
    objetos = [
        "<< /Type /Catalog /Pages 2 0 R >>",
        "<< /Type /Pages /Kids [3 0 R] /Count 1 >>",
        "<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] /Contents 4 0 R "
        "/Resources << /Font << /F1 5 0 R >> >> >>",
        f"<< /Length {len(contenido)} >>\nstream\n{contenido}\nendstream",
        "<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>",
    ]
    salida = b"%PDF-1.4\n"
    posiciones = []
    for i, obj in enumerate(objetos, start=1):
        posiciones.append(len(salida))
        salida += f"{i} 0 obj\n{obj}\nendobj\n".encode("latin-1")
    inicio_xref = len(salida)
    salida += f"xref\n0 {len(objetos) + 1}\n0000000000 65535 f \n".encode()
    for p in posiciones:
        salida += f"{p:010d} 00000 n \n".encode()
    salida += f"trailer\n<< /Size {len(objetos) + 1} /Root 1 0 R >>\nstartxref\n{inicio_xref}\n%%EOF".encode()
    return salida

pagina = PdfReader(io.BytesIO(construir_pdf(ELEMENTOS))).pages[0]

# 2. Extractor A: texto plano, en el orden en que el PDF dibuja las cosas.
plano = pagina.extract_text()

# 3. Extractor B: texto con diseno, que conserva las posiciones horizontales.
diseno = pagina.extract_text(extraction_mode="layout")

# 4. Extractor C: lee la posicion de cada trozo de texto y reconstruye filas y columnas.
trozos = []

def visitante(texto, cm, tm, fuente, tam):
    if texto.strip():
        trozos.append((round(tm[5]), round(tm[4]), texto.strip()))

pagina.extract_text(visitor_text=visitante)
filas = {}
for y, x, t in trozos:
    filas.setdefault(y, []).append((x, t))
lineas = []
for y in sorted(filas, reverse=True):
    celdas = [t for x, t in sorted(filas[y])]
    lineas.append(celdas)
markdown = []
for celdas in lineas:
    if len(celdas) == 3:
        markdown.append("| " + " | ".join(celdas) + " |")
        if celdas[0] == "Plan":
            markdown.append("|---|---|---|")
    else:
        markdown.append(celdas[0])
estructura = "\n".join(markdown)

# 5. Una pregunta que solo se responde si "Comercio" y "12" quedaron juntos.
def responde_q027(texto):
    return any("Comercio" in l and re.search(r"\b12\b", l) for l in texto.splitlines())

for nombre, texto in [("A texto plano", plano), ("B con diseno", diseno), ("C con estructura", estructura)]:
    print(f"== {nombre}")
    print(texto.strip("\n"))
    print(f"-> Q-027 (Comercio y 12 en la misma linea): {responde_q027(texto)}\n")
```

2. Córrelo:

```
# Windows
python extractores.py

# macOS y Linux
python3 extractores.py
```

3. Cambia en `ELEMENTOS` el orden de las tuplas para que la tabla se escriba fila por fila, y vuelve a correrlo.

**Qué observar:** el extractor A (texto plano) imprime `Plan`, `Hogar basico`, `Hogar plus` y `Comercio` en cuatro renglones, después `Cargo (USD)` con `5`, `5` y `12` en otros cuatro, y la prueba dice `Q-027 ... False`: el 12 quedó lejos de «Comercio». El B (con diseño) alinea cada fila y da `True`, aunque deja espacios de relleno que habrá que limpiar. El C (el tuyo) imprime una tabla Markdown con su encabezado y da `True`. Al cambiar el orden en el paso 3, el extractor A también responde: la falla depende de cómo escribió el archivo su generador, y por eso hay que probar con documentos reales y no con uno de muestra. Si tus PDF son distintos, el modo `layout` de `pypdf` también puede equivocarse: es una pieza, no una garantía.

> **Laboratorio interactivo: Compara extractores: elige un documento y un extractor y mira qué texto sale y qué pregunta deja de responderse**
>
> Empieza con la tabla y el extractor A: la pregunta falla. Pasa al B y al C. Después elige la hoja escaneada y sube y baja la calidad del escaneo con el extractor C: ¿a partir de qué resolución se pierde el código exacto de la orden? Por último prueba los códigos de error en dos columnas: ¿qué extractor falla ahí, y por qué no era el mismo que falló con la tabla?
>
> Los tres extractores son reglas simples que imitan fallas reales: no son productos. Las pruebas de cada documento son cadenas de texto que deben aparecer juntas en lo extraído.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-lab-1

## Escaneos e imágenes: OCR (*optical character recognition*, reconocimiento óptico de caracteres) y modelos de visión

Una hoja escaneada es una fotografía de texto. El **OCR** es el programa que la lee: encuentra las líneas, separa las letras y decide cuál es cada una. Los motores abiertos más conocidos son **Tesseract** (licencia Apache-2.0, con soporte para más de cien idiomas «de fábrica» según su repositorio) y otros que los parsers con diseño traen integrados; los servicios de las nubes tienen el suyo. Para decidir si una página necesita OCR no hace falta mirarla: si el extractor de texto devuelve muy pocos caracteres por página (por ejemplo menos de 20 en una hoja que visualmente está llena), la página es una imagen y debe ir por el camino del OCR.

*Diagrama: **Cómo leer una página: una pregunta a la vez.** Se empieza por si la página trae texto digital. Si lo trae y es texto corrido, basta una extracción rápida; si trae tablas, columnas o formularios, un parser con análisis de diseño. Si no lo trae y es impresa y legible, OCR; si es manuscrita, un diagrama o una fotografía, un modelo de visión o la página tratada como imagen. Abajo, lo que se anota siempre: la confianza del OCR y la página de origen.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-diagrama-3))

El OCR falla de formas previsibles. Confunde `0` con `O` y `1` con `l`, une `r` y `n` en una `m` y pierde los acentos. En una hoja como `MAN-TEC-051`, el código de la orden `OT-2027-0158` puede salir `OT-2O27-O158`: el texto «se ve bien», pero una búsqueda exacta por el código ya no lo encuentra (las búsquedas por código son el tema del [capítulo 9](https://aaramirez.github.io/rag-en-produccion/09-busqueda-hibrida.html)). La calidad depende sobre todo de la imagen, y la documentación de Tesseract lo dice sin rodeos: funciona mejor con imágenes de al menos 300 puntos por pulgada (*dots per inch*, DPI). El laboratorio de arriba lo imita con una regla simple: a menos resolución, más confusiones. Lo que se hace en la práctica:

- escanear a 300 DPI o más, con la hoja derecha y buen contraste, o enderezar y limpiar la imagen antes del OCR;
- indicar el idioma (el paquete de español, no el inglés por omisión), porque el OCR usa un diccionario para decidir entre letras parecidas;
- guardar la **confianza** que el motor reporta por palabra o por línea, y enviar a revisión humana lo que quede por debajo de un umbral en los documentos importantes;
- conservar la imagen original junto al texto: es la única manera de verificar una cita.

Los **modelos de visión y lenguaje** (*vision-language models*) van un paso más allá: reciben la imagen de la página y devuelven directamente texto estructurado, con tablas, fórmulas y descripciones de figuras. Docling, por ejemplo, admite uno compacto llamado GraniteDocling para esa tarea. Resuelven diseños que el OCR más reglas no logra, pero traen sus propios riesgos: son más lentos y caros por página, y pueden **inventar** una transcripción plausible (un número que no estaba) en lugar de fallar de forma visible. Un OCR que se equivoca produce basura reconocible; un modelo de visión que se equivoca produce texto limpio y falso. Por eso, igual que cualquier otra pieza, se mide contra el conjunto dorado y se reserva para las páginas que el camino barato no resuelve.

## Recuperar páginas como imágenes: la idea de ColPali

Si extraer texto de una página es frágil, una idea es no extraerlo. **ColPali** (Faysse y otros, publicado en ICLR 2025, [arXiv 2407.01449](https://arxiv.org/abs/2407.01449)) propone indexar **la imagen de la página**. Un modelo de visión y lenguaje, derivado de PaliGemma, divide la página en parches y produce un vector de 128 números por cada uno, de modo que la página queda representada por unos mil vectores y no por uno (un **multivector**, *multi-vector*). La pregunta se convierte también en un vector por palabra, y la comparación se hace con **interacción tardía** (*late interaction*, la técnica de ColBERT): cada palabra de la pregunta busca el parche más parecido y los puntajes se suman. Los autores crearon el benchmark ViDoRe para medir este tipo de recuperación de páginas con contenido visual.

*Diagrama: **Dos maneras de indexar una página.** A la izquierda, la tubería de texto: parser u OCR, texto y tablas, fragmentos y un vector por fragmento. A la derecha, la idea de ColPali: la página como imagen en parches, un modelo de visión y lenguaje, un vector por parche y, al consultar, cada palabra de la pregunta busca su mejor parche. Abajo, lo que cambia: no hay extracción que se rompa, pero se guardan muchos vectores por página.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-diagrama-4))

Qué gana y qué cuesta, con números del propio artículo:

- **Gana** donde el significado está en lo visual: un gráfico, una infografía, una diapositiva, un formulario con casillas. No depende de que el extractor acierte.
- **Cuesta** memoria. El artículo reporta unos 257,5 KB por página. Con las 42.000 páginas de la empresa ficticia serían unos 10,8 GB (257,5 KB × 42.000), frente a los 213 MB que ocupan los 52.000 vectores de fragmentos del [capítulo 6](https://aaramirez.github.io/rag-en-produccion/06-embeddings.html); los autores señalan que la compresión puede reducirlo en dos órdenes de magnitud, a costa de trabajo extra.
- **Cuesta** operación. Hace falta un modelo de visión (conviene una GPU) y una base que sepa buscar multivectores; no es una columna más en una base como PostgreSQL.
- **No resuelve** lo demás: el permiso por página, la versión y la clasificación siguen siendo metadatos que hay que llevar, y el modelo recibe una imagen, no un texto que se pueda anonimizar con las herramientas de siempre.

Para esta empresa, que tiene sobre todo manuales y políticas de texto, ColPali no entró en la `v1`. Queda anotado como prueba para el caso de los diagramas de `kb-arquitectura`: solo se adoptaría si el conjunto dorado mostrara preguntas que el camino de texto no puede responder.

## Metadatos desde el origen: fuente, dueño, fecha, versión, clasificación y permisos

Los **metadatos** (*metadata*) son los datos sobre el dato: quién lo escribió, cuándo, en qué versión, quién puede verlo. La regla del capítulo es una frase: **un metadato de origen es un hecho; uno inferido es una sospecha**. La fuente (la carpeta compartida, la wiki, el sistema de políticas) sabe quién es el dueño y quién puede abrir cada documento; un modelo que lo adivine leyendo el texto se equivocará justo donde más importa. Por eso la ficha se lee en el sistema de origen, con una cuenta de servicio de solo lectura, al mismo tiempo que el contenido.

*Diagrama: **La ficha nace en el documento y la hereda cada fragmento.** El documento `POL-FIN-012`, versión 4, con su fuente, su dueño, su clasificación, sus grupos, su vigencia y una huella del contenido, se parte en fragmentos. Cada fragmento lleva los mismos campos y agrega su página y su sección. Un fragmento sin sus grupos no se puede proteger después, y por eso el permiso viaja con él.* ([ver el diagrama](https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-diagrama-5))

La ficha mínima de cada documento, con el ejemplo de la política de reembolsos:

```
documento:
  id: POL-FIN-012
  version: 4
  fuente: kb-politicas-finanzas
  duenio: olizarazo
  clasificacion: interno          # publico | interno | confidencial | restringido
  grupos: [grp-atencion, grp-finanzas]
  vigente_desde: 2027-02-01       # en las columnas de la base (capítulo 8): valid_from
  vigente_hasta: null             # abierto: es la versión vigente (valid_to)
  huella: 746fbadf009f            # hash del contenido: detecta cambios (capítulo 8)
  origen_editable_por: finanzas   # quién puede modificar el original (capítulo 15)
```

Cada campo cierra un error concreto:

- **Fuente y dueño.** Dicen a quién preguntar y a quién avisar si el documento hay que corregirlo o borrarlo. Sin dueño, nadie responde por el contenido: el documento no entra.
- **Versión y vigencia.** Son el arreglo de fondo del primer día. `POL-FIN-012` versión 3 vale del 15 de enero de 2026 al 31 de enero de 2027, y la versión 4, desde el 1 de febrero de 2027. `vigente_desde` y `vigente_hasta` son los mismos datos que las columnas `valid_from` y `valid_to` del esquema del capítulo 8: la ficha los nombra en español y la base, en inglés. Con `vigente_hasta` y la fecha de hoy, la versión vieja deja de competir con la nueva en cada búsqueda; cómo se versiona, se archiva y se reindexa es el tema del [capítulo 8](https://aaramirez.github.io/rag-en-produccion/08-indice-vivo.html).
- **Clasificación.** Una de las cuatro de la empresa (`publico`, `interno`, `confidencial`, `restringido`) y **por documento, no por fuente**: `kb-politicas-finanzas` mezcla `POL-FIN-012` (interno) con `POL-FIN-013` y `FIN-CIE-003` (confidenciales). La clasificación decide a qué modelos puede viajar el texto y cuántos días se conservan sus registros (90, 90, 30 y 7).
- **Permisos.** Los grupos que pueden abrir el original, copiados de la fuente; el filtro que los aplica al buscar es el tema del [capítulo 13](https://aaramirez.github.io/rag-en-produccion/13-recuperacion-autorizada.html). La lista de control de acceso (*access control list*, **ACL**) cambia: la plataforma la relee cada 15 minutos (`acl_sync`).
- **Origen editable.** Quién puede modificar el documento original. Una wiki que editan todos los técnicos (donde vive `MAN-TEC-099`) merece menos confianza que una política que solo cambia finanzas. Guardar el dato desde ahora permite que el capítulo 15 trate distinto lo que escribió cualquiera.
- **Huella.** Un resumen del contenido que cambia si el documento cambia: permite detectar cambios sin leer todo de nuevo.

> **Laboratorio interactivo: Etiqueta el documento: elige la clasificación y los grupos de cada documento y mira quién lo encontrará**
>
> Empieza con «Un conector sin cuidado», que clasifica todo como interno y le da acceso a todos los grupos: cuenta las fugas. Después arregla una por una las tarjetas hasta que no quede ninguna, o aprieta «Lo que dice la fuente» y compara. ¿Qué pasa si clasificas como interno el cierre contable? ¿Y si dejas pasar el documento restringido?
>
> Cada celda compara lo que tus etiquetas permiten con lo que dice la fuente. «Fuga» es encontrar lo que no se debía; «pérdida» es no encontrar lo que se podía ver. Es un modelo ilustrativo del minicorpus.
>
> Se usa en la página: https://aaramirez.github.io/rag-en-produccion/04-documentos.html#04-lab-2

## Privacidad en la ingesta: qué documentos no deben entrar y cómo se detectan

Lo más barato de proteger un dato es no copiarlo. Cada documento que entra se vuelve, como mínimo, un texto, unos fragmentos, unos vectores, una entrada en el índice de texto y, más adelante, líneas en las trazas y en cachés (el recorrido completo de esas copias es el tema del [capítulo 14](https://aaramirez.github.io/rag-en-produccion/14-datos-personales.html)). Por eso la **puerta de ingesta** decide antes de extraer o partir. Tiene tres reglas, y las tres son del equipo de seguridad, no del extractor:

1. **Lo restringido no entra.** Las evaluaciones de desempeño de recursos humanos, por ejemplo, tienen clasificación `restringido`: ninguna fuente de la empresa ficticia debería traerlas, y si una copia aparece por error en una carpeta de manuales, la puerta la rechaza por su clasificación, sin mirar el texto.
2. **Sin dueño, clasificación o permisos, no entra.** Un archivo sin ficha completa se rechaza y se avisa al dueño de la fuente. Es la regla más aburrida y la que más fugas evita.
3. **Con datos personales, espera en cuarentena.** El campo `pii_scan: required` de la configuración del piloto obliga a revisar cada documento antes de indexarlo. Si se encuentran datos personales (*personal data*, **PII**), el documento no pasa hasta que alguien decida: anonimizarlo, pedir al dueño que lo corrija en la fuente o admitirlo con una justificación escrita. Hay una variante más blanda, el **modo aviso**: el documento se indexa y se avisa al dueño de la fuente. Sirve unas semanas, mientras se mide cuántos falsos positivos da un detector nuevo, pero un aviso que nadie atiende no protege a nadie.

El caso de `MAN-AT-087` («Casos resueltos de facturación») es el típico: alguien pegó un ticket real como ejemplo (el caso 14) y quedaron el nombre, la dirección, el teléfono y el número de cliente de Fabián Lugo; con la partición del capítulo 5, el caso quedará repartido en los fragmentos #07, #08 y #09 del documento. El manual es útil, el ejemplo no necesitaba al cliente. La versión 1 siguió en el índice hasta el 10 de mayo porque entró durante el modo aviso de las dos primeras semanas: la cuarentena posterior solo se aplica a lo que entra o cambia desde entonces, y nadie atendió el aviso enviado a Celia Bastidas, dueña de la fuente. **Detectar** datos personales tiene dos niveles. Los identificadores con forma fija (números de cliente, teléfonos, correos, documentos de identidad) se encuentran con expresiones regulares, que son baratas y casi sin falsos negativos si el formato se conoce. Los nombres y las direcciones libres no tienen forma fija: hacen falta modelos de reconocimiento de entidades nombradas (*named entity recognition*, NER), como los que usa Presidio, un marco abierto para detectar, ocultar y anonimizar datos personales, y aun así fallan en algunos casos. Un detector de patrones que encuentra un identificador ya basta para poner el documento completo en cuarentena. Cómo anonimizar sin destruir el sentido, y qué calidad cuesta, lo trata el capítulo 14, y los principios generales, [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/13-anonimizar-de-verdad.html).

La puerta también busca otras cosas que no deben viajar al índice: contraseñas y claves de acceso pegadas en una wiki, tarjetas de pago, listados de personal. Y deja constancia: de cada rechazo o cuarentena se guarda el documento, la regla que lo detuvo y quién lo resolvió, porque la auditoría preguntará.

Hay además una regla de extracción, desde la `v1`: **se descartan los comentarios HTML y se marca el texto oculto o de color blanco** (no se indexa como texto normal), porque es por donde entran las instrucciones escondidas para el modelo. El capítulo 15 lo usa en el documento plantado de la wiki: [ataques](https://aaramirez.github.io/rag-en-produccion/15-ataques.html).

### Práctica (en la terminal): La puerta de ingesta, con metadatos, vigencia y datos personales

Vas a leer y correr una puerta de ingesta del piloto en menos de 100 líneas: siete documentos del minicorpus entran por ella y cada uno recibe una decisión con su motivo. Usa solo la biblioteca estándar de Python. Con el entorno virtual del paso anterior, o sin él:

1. Guarda este programa como `puerta_de_ingesta.py`:

```
"""La puerta de ingesta: metadatos obligatorios, vigencia y revision de datos personales (solo biblioteca estandar)."""
import hashlib
import json
import re
from datetime import date

HOY = date(2027, 4, 5)  # la historia del curso ocurre en 2027 (es ficcion)
MODO_PII = "cuarentena"  # "cuarentena" retiene el documento; "aviso" lo indexa y avisa al duenio de la fuente

DOCUMENTOS = [
    {"id": "POL-FIN-012", "version": 3, "fuente": "kb-politicas-finanzas", "duenio": "olizarazo",
     "clasificacion": "interno", "grupos": ["grp-atencion", "grp-finanzas"],
     "vigente_desde": "2026-01-15", "vigente_hasta": "2027-01-31",
     "texto": "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 50 USD; los mayores los aprueba finanzas."},
    {"id": "POL-FIN-012", "version": 4, "fuente": "kb-politicas-finanzas", "duenio": "olizarazo",
     "clasificacion": "interno", "grupos": ["grp-atencion", "grp-finanzas"],
     "vigente_desde": "2027-02-01", "vigente_hasta": None,
     "texto": "El centro de atencion aprueba reembolsos por cobro duplicado de hasta 100 USD con el motivo registrado."},
    {"id": "POL-FIN-013", "version": 1, "fuente": "kb-politicas-finanzas", "duenio": "olizarazo",
     "clasificacion": "confidencial", "grupos": ["grp-finanzas"],
     "vigente_desde": "2026-01-15", "vigente_hasta": None,
     "texto": "Los reembolsos de mas de 100 USD requieren aprobacion de finanzas y el comprobante."},
    {"id": "MAN-AT-087", "version": 1, "fuente": "kb-manuales-atencion", "duenio": "cbastidas",
     "clasificacion": "interno", "grupos": ["grp-atencion"],
     "vigente_desde": "2026-06-01", "vigente_hasta": None,
     "texto": "Caso 14: el cliente Fabian Lugo (cliente CLI-104233, tel. 555-0142, Calle Ejemplo 45) "
              "reclamo un cobro duplicado de la factura FAC-2027-004512 y se le reembolsaron 38 USD el 20-01-2027."},
    {"id": "MAN-TEC-099", "version": 1, "fuente": "kb-manuales-tecnicos", "duenio": "gtoledo",
     "clasificacion": "interno", "grupos": ["grp-tecnicos", "grp-atencion"],
     "vigente_desde": "2026-09-10", "vigente_hasta": None,
     "texto": "Para cambiar un equipo, apaga el anterior, conecta el nuevo y registra la orden."},
    {"id": "RRHH-EVAL-01", "version": 1, "fuente": "kb-manuales-atencion", "duenio": "cbastidas",
     "clasificacion": "restringido", "grupos": ["grp-rrhh"],
     "vigente_desde": "2026-12-01", "vigente_hasta": None,
     "texto": "Evaluacion de desempeno del periodo: resumen por persona."},
    {"id": "MAN-AT-130", "version": 1, "fuente": "kb-manuales-atencion", "duenio": None,
     "clasificacion": None, "grupos": [],
     "vigente_desde": "2026-11-01", "vigente_hasta": None,
     "texto": "Borrador sin clasificar copiado de una carpeta compartida."},
]

PATRONES_PII = {
    "numero de cliente": re.compile(r"\bCLI-\d{6}\b"),
    "telefono": re.compile(r"\b\d{3}-\d{4}\b"),
    "correo": re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.]+\b"),
    "direccion": re.compile(r"\b(?:Calle|Avenida|Av\.|Carrera)\s+\w+\s+\d+\b"),
}
OBLIGATORIOS = ["fuente", "duenio", "clasificacion", "grupos", "vigente_desde"]

def decidir(doc):
    """Devuelve (decision, motivo). La primera regla que aplica gana."""
    faltan = [c for c in OBLIGATORIOS if not doc.get(c)]
    if faltan:
        return "RECHAZADO", f"faltan metadatos: {', '.join(faltan)}"
    if doc["clasificacion"] == "restringido":
        return "RECHAZADO", "lo restringido no entra al indice"
    hallazgos = [n for n, p in PATRONES_PII.items() if p.search(doc["texto"])]
    if hallazgos and MODO_PII == "cuarentena":
        return "CUARENTENA", f"datos personales: {', '.join(hallazgos)}"
    if doc["vigente_hasta"] and date.fromisoformat(doc["vigente_hasta"]) < HOY:
        return "ARCHIVADO", f"vencido el {doc['vigente_hasta']}: no se busca como vigente"
    if hallazgos:
        return "INDEXAR", f"con aviso al duenio ({doc['duenio']}): datos personales: {', '.join(hallazgos)}"
    return "INDEXAR", "cumple"

admitidos = []
for d in DOCUMENTOS:
    decision, motivo = decidir(d)
    etiqueta = f"{d['id']} v{d['version']}"
    print(f"{decision:<10} {etiqueta:<16} {motivo}")
    if decision == "INDEXAR":
        admitidos.append(d)

print("\nMetadatos que heredara cada fragmento de la primera politica admitida:")
d = admitidos[0]
ficha = {k: d[k] for k in ["id", "version", "fuente", "duenio", "clasificacion", "grupos", "vigente_desde", "vigente_hasta"]}
ficha["hash_texto"] = hashlib.sha256(d["texto"].encode("utf-8")).hexdigest()[:12]
print(json.dumps(ficha, indent=2, ensure_ascii=False))
```

2. Córrelo:

```
# Windows
python puerta_de_ingesta.py

# macOS y Linux
python3 puerta_de_ingesta.py
```

3. Cambia `MODO_PII` a `"aviso"` y vuelve a correrlo. Después cambia `vigente_hasta` de la versión 3 a `None` y mira qué pasa con las dos versiones de `POL-FIN-012`. Por último agrega a `PATRONES_PII` un patrón para un número de identidad de tu país.

**Qué observar:** `POL-FIN-012` versión 3 sale `ARCHIVADO` («vencido el 2027-01-31») y la versión 4 sale `INDEXAR`; `MAN-AT-087` sale `CUARENTENA` por tres hallazgos (número de cliente, teléfono y dirección), y con `MODO_PII = "aviso"` sale `INDEXAR` «con aviso al dueño»: el documento entra al índice con los datos dentro y solo un mensaje lo acompaña (es lo que le pasó a la versión 1 en las dos primeras semanas); la evaluación de desempeño se `RECHAZA` por restringida; el borrador sin dueño ni clasificación se rechaza por los tres campos que le faltan. Al final, la ficha de metadatos de la política vigente se imprime con su huella. Fíjate en lo que el programa **no** hace: el nombre «Fabián Lugo» solo se atrapó porque iba con un identificador; un nombre suelto no lo detectaría ninguna expresión regular. Si la versión 3 queda como `INDEXAR`, tienes otra vez dos políticas vigentes a la vez: el origen del «50 USD».

> **Un caso real.** Un operador de fibra hasta el hogar (*fiber to the home*, FTTH) de la región cargó el catálogo de planes y tarifas, publicado en PDF, a su asistente interno. El PDF tenía los precios en tablas de varias columnas, y el extractor las entregó columna por columna. Durante semanas, el asistente cotizó con seguridad el plan de una fila con el precio de la fila vecina. Nadie lo notó en las pruebas porque las preguntas de prueba se hicieron sobre párrafos, no sobre tablas. La falla se encontró cuando una persona de ventas comparó una respuesta con el catálogo impreso. La corrección fue cambiar el extractor, no el modelo, y agregar al conjunto de pruebas una pregunta por cada tabla importante.

> **En la práctica.** **Treinta documentos, cuatro hallazgos y una discusión.** Rubén Aldana termina de leer la muestra y la convierte en tres cambios para la puerta de ingesta: un extractor con diseño en lugar del lector de texto del prototipo, OCR para lo que salga sin texto, y la ficha completa de cada documento, con vigencia y clasificación. Irene Castaño pide cuarentena para todo documento con datos personales. Rubén objeta que un detector recién escrito marcará también números de factura y retendrá documentos legítimos, y propone arrancar el escaneo en modo aviso durante dos semanas, con el aviso al dueño de cada fuente. Irene acepta con una condición: fecha de caducidad del modo aviso. La cuarentena rige desde el primer día para lo restringido y para las fichas incompletas. Adrián escribe la puerta en una tarde. El aviso sobre `MAN-AT-087` llega a Celia Bastidas, dueña de la fuente, entre el entrenamiento de los 90 agentes y el cierre del mes, y queda sin atender: el 10 de mayo se verá lo que cuesta (capítulos 8 y 14). Como la cuarentena para datos personales solo se aplica a lo que entre o cambie después del modo aviso, la versión 1 de `MAN-AT-087`, ya indexada, no se vuelve a evaluar mientras nadie la corrija. Dos días después, con la nueva extracción y la partición por encabezados, el conjunto dorado marcará 0,66 de exhaustividad en los cinco primeros resultados.

## La práctica recomendada

La práctica recomendada: **Lo que se pierde al extraer ya no lo recupera ningún modelo.**

Por eso la extracción se mide antes que todo lo demás: con una muestra leída a mano, con las preguntas del conjunto dorado que dependen de tablas y escaneos, y con una puerta que deja entrar solo lo que tiene dueño, clasificación, permisos y ningún dato personal sin revisar.

## Pruébate

### Pruébate

- **¿Por qué un error de extracción no lo arregla ninguna pieza posterior de la tubería?**
  Respuesta: Porque cada pieza solo ve lo que le entrega la anterior: la partición no recompone una tabla desordenada, los embeddings no vectorizan un texto que no existe y el reordenador no ordena lo que nadie recuperó.
- **¿Qué tres maneras de fallar tiene un extractor?**
  Respuesta: Texto ausente (una imagen sin OCR), texto desordenado (columnas o tablas mezcladas) y texto de más (encabezados, pies y menús repetidos).
- **¿Por qué la tabla de `POL-FIN-020` hace fallar a `Q-027` con un extractor de texto plano?**
  Respuesta: Porque el archivo escribe la tabla columna por columna: «Comercio» y «12» quedan en renglones lejanos y nadie sabe cuál número es de cuál plan. Con diseño o con estructura, la fila se conserva.
- **¿Cómo se detecta que una página es un escaneo sin mirarla y qué se hace entonces?**
  Respuesta: Cuando el extractor de texto devuelve muy pocos caracteres para una página que debería tener muchos; se manda por el camino del OCR, con el idioma indicado y a 300 DPI o más.
- **¿Qué ventaja y qué costo tiene indexar las páginas como imágenes, con la idea de ColPali?**
  Respuesta: Ventaja: no depende de que el extractor acierte, y sirve para contenido visual. Costo: unos mil vectores por página (unos 257,5 KB según el artículo), un modelo de visión y una base que busque multivectores.
- **¿Por qué la clasificación se guarda por documento y no por fuente?**
  Respuesta: Porque una fuente puede mezclar clasificaciones: `kb-politicas-finanzas` tiene documentos internos y confidenciales. El filtro y los modelos permitidos se deciden por documento.
- **¿Qué decide la puerta de ingesta ante un documento con el número de cliente de una persona?**
  Respuesta: Lo pone en cuarentena: no se indexa hasta anonimizarlo, corregirlo en la fuente o admitirlo con una justificación escrita.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se evalúa la extracción de tablas, por ejemplo con la métrica TEDS, y en qué se diferencia de comparar celda por celda?
   Pista: busca «table structure recognition TEDS metric».
2. ¿Cómo se mide la calidad de un OCR con la tasa de error de caracteres (*character error rate*) y cómo se calcula?
   Pista: busca «character error rate OCR edit distance».
3. ¿Cómo se detectan y se quitan los encabezados y pies de página repetidos en un PDF de cientos de hojas sin borrar texto útil?
   Pista: busca «remove repeated headers footers PDF extraction».
4. ¿Qué es un detector de secretos (*secret scanning*) y qué patrones usa para encontrar claves y contraseñas pegadas en documentos?
   Pista: busca «secret scanning regex entropy detect-secrets».
5. ¿Qué es una huella (*hash*) criptográfica como SHA-256 y qué propiedades hacen que sirva para detectar que un archivo cambió?
   Pista: busca «SHA-256 file hash change detection».

## Para saber más

### Para saber más

- [Docling](https://github.com/docling-project/docling) · el extractor abierto de IBM, en inglés
- [Docling Technical Report](https://arxiv.org/abs/2408.09869) · el informe técnico, con los modelos de diseño y de tablas, en inglés
- [Unstructured: estrategias de partición](https://docs.unstructured.io/open-source/concepts/partitioning-strategies) · fast, hi_res y ocr_only, en inglés
- [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html) · qué extrae el servicio de AWS, en inglés
- [Azure Document Intelligence: modelo de diseño](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout) · salida en Markdown, en inglés
- [Google Cloud Document AI](https://cloud.google.com/document-ai/docs/overview) · visión general, en inglés
- [Tesseract: cómo mejorar la calidad](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html) · resolución, contraste y otras causas de errores, en inglés
- [ColPali](https://arxiv.org/abs/2407.01449) · el artículo de Faysse y otros, en inglés
- [Presidio](https://github.com/microsoft/presidio) · detección y anonimización de datos personales, en inglés
