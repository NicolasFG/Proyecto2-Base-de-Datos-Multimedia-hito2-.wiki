
<h1 id="Base de Datos Multimedia">Proyecto 2 (Hito 2): Base de Datos Multimedia</h1>
<p><strong>Curso</strong>: Base de datos II<br>
<strong>Fecha</strong>:  9 de diciembre del 2020<br>
<strong>Integrantes</strong>:</p>
<ul>
<li>Caballero Falcón, Cristian Andrés (201810431)</li>
<li>Figueroa Gómez, Nicolas Jorge (201810294)</li>
</ul>
<h2 id="índice">Índice</h2>
<ol>
<li><strong>Introducción</strong><br>
1.1 Requisitos previos<br>
1.2 Objetivos<br>
1.3 Descripción de datos<br>
<li><strong>Técnicas</strong><br>
2.1 Construcción del KNN con índice Rtree<br>
2.2 Implementación del KNN secuencial<br>
<li><strong>Experimentación</strong></li>
3.1 Tiempos de ejecución (KNN-Rtree vs KNN-Secuencial) <br>
<li><strong>Conclusiones</strong></li>
<li><strong>FrontEnd</strong></li>

</ol>
<h2 id="introducción">1. Introducción</h2>
<p>En este informe presentaremos cómo aplicar los algoritmos de búsqueda y recuperación de la información basado en el contenido. Para ello, aplicamos una construcción óptima de una estructura multidimensional para dar soporte a las búsquedas y recuperación eficientes de imágenes en un servicio de reconocimiento facial. Para ello, más adelante explicaremos la lógica que aplicamos y los métodos que hemos creado.</p>

<p><strong>1.1 Requisitos previos y consideraciones</strong><br>

* Se debe realizar la correcta instalación de la librería face_recognition. (Se puede ver en el siguiente enlace http://vis-www.cs.umass.edu/lfw/ ).

* El código adjunto en este repositorio está comentado detalladamente que realiza cada función, además de usar nombres claves en las funciones para la comprensión del mismo.

* Antes de proceder con la búsqueda de imágenes, se debe cargar el vector característico con la función CreacionVectorCaractetistico(). Esta, creará un archivo .json que guardará todos estos datos.
</p>



<p><strong>1.2 Objetivos</strong><br>

* Extracción de características de las imágenes (que formarán parte de nuestra base de datos) y guardarlo en un contenedor.
* Indexar en vectores características para búsquedas eficientes.
* Implementar algoritmos de búsquedas de los K-vecinos más cercanos.

<p><strong>1.3 Descripción de datos </strong><br>

Los datos que hemos usado para formar nuestra base de datos, fueron descargados de la Labeled Faces in the Wild. De ahí, descargamos una carpeta comprimida .zip, que contiene aproximadamente 13 mil imágenes de rostros de personas.

</p> 
<h2 id="técnicas">2. Técnicas</h2>

<p><strong>2.1 Construcción del KNN con índice Rtree </strong><br>

Para ello, se implementó una librería ya establecía por python llamada rtree.
Gracias a esta librería nos permite hacer un import del index. Así, usamos index.Property(). Este, iniciará por un index por defecto, para luego poder instanciar una dimensión de 256 y una capacidad de su buffer de 23. Es importante recalcar que se usa una dimensión de 256, porque la liberia face_recognition devuelve un vector de tamaño 128, así este lo concatenamos ese vector consigo mismo llegando al tamaño de 256 y podremos asignarlo dentro del índice y su propiedad de las tuplas no se vea alterada.
Después, para la extracción de los knn se usa la función brindada por el index, que es nearest(coordinates=Tupla, num_results=K). Allí es donde Tupla representa el vector sobre el que la función buscará los vecinos más cercanos y K es la cantidad de vecinos más cercanos quiero retornar. 

</p>

<p><strong>2.2 Implementación del KNN secuencial </strong><br>

Para ello, se recorre el vector característico ya obtenido secuencialmente.
Luego se guardará en una estructura heap, por eso realizamos un import de heapq. Ahí, se insertarán tuplas de [score, imagen]. Esto hasta que llegue a la longitud del K que hemos pasado por parámetro. Finalmente cuando se llega a dicho tamaño, se extrae luego al menor. (En este caso será el más negativo) para solo quedarnos con los K vecinos más cercanos.





<h3 id="experimentación">3. Experimentación</h3>
<p>
Para la parte de la experimentación realizamos una comparación en el tiempo de ejecución entre el KNN-Rtree y el KNN-Secuencial. Para esto, se probó diferentes N(Tamaño de colección de la base de datos) y un K de 8. Se pudo obtener lo siguiente:

Tiempo | KNN-RTree | KNN-Secuencial 
-- | -- | --
N=100 | 0,0048 |0,0237
N=200 |0,0017|0,0957
N=400|0,0023|0,1474
N=800|0,0043|0,2583
N=1600|0,0082|0,4933
N=6400|0,1065|4,0670
N=12800|0,1115|4,1543
</p>

<h4 id="conclusiones">4. Conclusiones</h4>
<p>
Al haber obtenido estos resultados, nos damos cuenta que la búsqueda usando un KNN- Secuencial para grandes datos, es ineficiente. Por otro lado, la búsqueda usando un KNN-RTree es mucho más eficiente que la otra. Esto se da porque no tiene la funcionalidad de estar comparando con todos los datos, si no que lo hace con pequeños grupos cada vez estos reduciéndose.

</p>
<h5 id="frontend">5. FrontEnd</h5>
<p>
En el apartado visual tendremos una página en donde podremos insertar nuestra imagen que queremos buscar, además del número de resultados que deseamos.
Una vez realizado eso, le damos a cagar y nos redirigirá a otra pagina en donde podemos observar las imágenes iguales o similares a la que cargamos que tendremos en nuestra base de datos.
</p>

<h6 id="Video">6. Video</h6>
<p>
Este es el link del video subido a google drive: https://drive.google.com/file/d/13FU3e9OCeQTDcywpNarFgHiSo6J57kkS/view?usp=sharing
</p>