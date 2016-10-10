#Administración de memoria

##Repaso de Orga II

* **Memoria física**:

	> Es la memoria física (hardware: RAM). A cada posición de la memoria se le asigna una dirección usada por el CPU para acceder a la misma. El tamaño de cada posición de memoria es determinado por el hardware.

* **Memoria virutal**: 
	
	> Cada programa tiene su propio espacio de memoria divido en __paginas__. Cada página es una rango de continuo direcciones y está mapeada continuo de direcciones físicas de memoria. Cuando un programa referencia su espacio de memoria, el __Memory Managment Unit (MMU)__ transforma la dirección virtual en una dirección física.

* **Paginación**:
	> Es una de las técnicas mas usada para referenciar conjuntos de direcciones de memoria. Todas las páginas tienen tamaño fijo y el conjunto de direcciones físicas mapeadas a cada página se llama __page frame_ o __marco de página__.

	> Esto permite dividir un programa en varias partes y, al momento de ejecutarlo, ir cargandolo en memoria de a partes. Si el proceso necesita ejecutar una instrucción que se encuentra en una página no cargada en memoria, el sistema operativo carga el page frame asociado a la página pedida. El descriptor de cada página posee un bit __Present/Absent__ que indica si la misma fue cargada en memoria o no.

* **Tabla de páginas y directorio de tablas**:
	> Tiene una entrada por cada página y su proposito es indicar el page frame al que se encuentra mapeada cada página.
	> Los bits de una dirección de memoria virtual se dividen en dos conjuntos:
		* Número de la página: Es usado como indce en la tabla de páginas para encontrar la entrada correspondiente a dicha página.
		* Offset: Posición de la página a la que se quiere acceder.

	> Los