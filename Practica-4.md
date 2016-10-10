#Administración de memoria

##Repaso de Orga II
**NOTA**: Esta sección contiene breves descripciones sobre conceptos ya vistos y bien definidos en la materia Organización del Computador II. Las descripciones presentadas son solamente ayudas a la memoria no los conceptos bien explicados.

* **Memoria física**:

	> Es la memoria física (hardware: RAM). A cada posición de la memoria se le asigna una dirección usada por el CPU para acceder a la misma. El tamaño de cada posición de memoria es determinado por el hardware.

* **Memoria virutal**: 
	
	> Cada programa tiene su propio espacio de memoria divido en __paginas__. Cada página es una rango de continuo direcciones y está mapeada continuo de direcciones físicas de memoria. Cuando un programa referencia su espacio de memoria, el __Memory Managment Unit (MMU)__ transforma la dirección virtual en una dirección física.

* **Paginación**:
	> Es una de las técnicas mas usada para referenciar conjuntos de direcciones de memoria. Todas las páginas tienen tamaño fijo y el conjunto de direcciones físicas mapeadas a cada página se llama __page frame__ o __marco de página__.

	> Esto permite dividir un programa en varias partes y, al momento de ejecutarlo, ir cargandolo en memoria de a partes. Si el proceso necesita ejecutar una instrucción que se encuentra en una página no cargada en memoria, el sistema operativo carga el page frame asociado a la página pedida. El descriptor de cada página posee un bit __Present/Absent__ que indica si la misma fue cargada en memoria o no.

* **Tabla de páginas y directorio de tablas de páginas**:
	![Paginación](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/paginacion.png)

	> En el dibujo se muestra como Intel transforma una dirección lineal (o virtual) a una física. Primero busca la tabla de páginas en el directorio de páginas, después busca la entrada correspondiente a la página pedida en la tabla encontrada. En esta entrada se encuentra la dirección física de la page frame asociado a dicha página y si dicho page frame esta cargado o no en memoria. Por último se accede al page frame y se suma el offset a la dirección del mismo para acceder al dato/instrucción pedido.

* **Segmentación**:

	![Segmentación](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/segmentacion.png)
	> Además de la paginación, Intel, usa la segmentación de memoria para indicar el tipo de datos que contiene un segmento de memoria y cuales son las operaciones que se pueden realizar sobre dichas posiciones. Para acceder a un segmento se usan direcciones lógicas que estan compuestas por un selector y un offset, indicando el segmento y la posición del segmento a la que se desea acceder, respectivamente.

	> Se ve que una dirección lógica debe ser convertida a una dirección lineal (virtual) y luego a una dirección física para poder acceder al dato pedido.

## Paginación
### Algoritmos de remoción
