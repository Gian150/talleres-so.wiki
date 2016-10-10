#Administración de memoria

##Repaso de Orga II
**NOTA**: Esta sección contiene breves descripciones sobre conceptos ya vistos y bien definidos en la materia Organización del Computador II. Las descripciones presentadas son solamente ayudas a la memoria no los conceptos bien explicados.

* **Memoria física**:

	> Es la memoria física (hardware: RAM). A cada posición de la memoria se le asigna una dirección usada por el CPU para acceder a la misma. El tamaño de cada posición de memoria es determinado por el hardware.

* **Memoria virutal**: 
	
	> Cada programa tiene su propio espacio de memoria divido en __paginas__. Cada página es una rango de continuo direcciones y está mapeada continuo de direcciones físicas de memoria. Cuando un programa referencia su espacio de memoria, el __Memory Managment Unit (MMU)__ transforma la dirección virtual en una dirección física.

* **Segmentación**:

	![Segmentación](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/segmentacion.png)
	> Además de la paginación, Intel, usa la segmentación de memoria para indicar el tipo de datos que contiene un segmento de memoria y cuales son las operaciones que se pueden realizar sobre dichas posiciones. Para acceder a un segmento se usan direcciones lógicas que estan compuestas por un selector y un offset, indicando el segmento y la posición del segmento a la que se desea acceder, respectivamente.

	> Se ve que una dirección lógica debe ser convertida a una dirección lineal (virtual) y luego a una dirección física para poder acceder al dato pedido.

* **Paginación**:
	> Es una de las técnicas mas usada para referenciar conjuntos de direcciones de memoria. Todas las páginas tienen tamaño fijo y el conjunto de direcciones físicas mapeadas a cada página se llama __page frame__ o __marco de página__.

	> Esto permite dividir un programa en varias partes y, al momento de ejecutarlo, ir cargandolo en memoria de a partes. Si el proceso necesita ejecutar una instrucción que se encuentra en una página no cargada en memoria, el sistema operativo carga el page frame asociado a la página pedida. El descriptor de cada página posee un bit __Present/Absent__ que indica si la misma fue cargada en memoria o no.

* **Tabla de páginas y directorio de tablas de páginas**:
	![Paginación](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/paginacion.png)

	> En el dibujo se muestra como Intel transforma una dirección lineal (o virtual) a una física. Primero busca la tabla de páginas en el directorio de páginas, después busca la entrada correspondiente a la página pedida en la tabla encontrada. En esta entrada se encuentra la dirección física de la page frame asociado a dicha página y si dicho frame esta cargado o no en memoria. Por último se accede al page frame y se suma el offset a la dirección del mismo para acceder al dato/instrucción pedido.


## Paginación
### Algoritmos de remplazo
En el caso de que se produzca un page fault, se realiza la siguiente secuencia de pasos:

1. Busca la posición de la página deseada en el disco
2. Busca un marco de página libre en memoria:
	a. Si hay algún frame libre, lo usa.
	b. Si no ningún fame libre, se usa un algoritmo de remplazo de página para elegir que frame desalojar.
	c. Se escribe en el disco el frame elegido y se actualizan las tablas de páginas.
3. Se escribe la pagina deseada en el frame liberado y se actualizan las tablas de páginas.
4. Se reanuda el proceso desde donde ocurrió el page fault.

Los algoritmos más conocidos son los siguientes:

* **FIFO**: First In, First Out. La página que hace más tiempo que está en memoria es elegida. Este algoritmo es fácil implementar, sin embargo no tiene un buen rendimiento ya que la página remplazada podría ser una página muy requerida por los procesos lo que podría causar otro page fault de manera inmediata y otra pagina debería ser remplazada. Se puede ver que, en este caso aumenta la cantidad de page faults y ralentiza la ejecución del proceso
* **NRU**: Not Recently Used. Hace uso de dos flags para cada página _R_ (referenciada) y _M_ (modificada) de los cuales, el primero es seteado a 0 cada intervalos regulares de tiempo para distinguir páginas que no han sido referenciadas recientemente. El algoritmo clasifica las páginas en 4 clases y elige cualquier página perteneciente a la clase de menor número que no esté vacía: 
	* Clase 0: No referenciadas, no modificadas.
	* Clase 1: No referenciadas, modificadas.
	* Clase 2: Referenciadas, no modificadas.
	* Clase 3: Referenciadas, modificadas.



* **Second-Chance**: Es una modificación del FIFO que evita el problema de elegir paginas muy usadas. En este caso, se usa un flag _R_ para indicar si una página fue o no referenciada desde que fue pusheada a la cola. De esta forma, cuando se necesite remplazar una página se checkea que dicho flag sea cero. Si esto pasa, entonces la página no se usó y es remplazada. Si el flag está activado, entonces el bit es seteado a 0, la página se mueve al final de la cola y se continua la búsqueda.
* **LRU**: Least Recently Used. Cada página tiene un campo que indica la última vez que fue usada. El algoritmo elige aquella con el menor tiempo, es decir, la que hace más tiempo que no se usa. Este algoritmo es simple de implementar y moderadamente eficiente.
