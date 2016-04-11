#Procesos y API del Sistema Operativo (SO)
##Estados y operaciones sobre procesos
En este modelo, todo software que puede ser ejecutado (incluso el mismo SO) es organizado en procesos. Los procesos son instancias de un programa en ejecución, incluyen program counter (PC), registros, variables, archivos abiertos por el proceso y cualquier dato necesario para que el SO pueda ejecutarlo.

Cuando el CPU tiene un solo núcleo y se necesitan ejecutar varios procesos al mismo tiempo, se simula el multitasking haciendo correr de manera consecutiva cada proceso por un intervalo corto de tiempo. Esto es, dado un intervalo de tiempo (quantum), un proceso es ejecutaddo durante 1 quantum, luego se realiza un cambio de de contexto y se pasa al siguiente proceso.
###Pasos para el cambio de contexto (contex switch)
   1. Se guarda el program counter (PC), registros, stack pointer (SP), recursos en uso y estado del proceso [etc] actual en la tabla de procesos.
   2. Se carga el program counter del vector de interrupciones que fue asigando al scheduler.
   3. Se carga los datos del scheduler (los mismo que en el primer paso).
   4. El scheduler decide a que proceso le toca y devuelve el process id de este.
   5. Se cargan los datos del proximo proceso a ejecutar.

###El Process Control Block (PCB)
Para implementar el modelo de procesos, el sistema operativo mantiene una tabla de processos (PT) con una entrada por proceso, cada una de estas entradas es un PCB y contiene información sobre el estado del proceso, el PC, el SP, el estado de los archivos que tiene abiertos, la información de scheduling y cualquier otra información que sea considerada necesaria por el SO para que, si el proceso es interrumpido, cuando vuelva a ser su turno pueda seguir corriendo como si nada hubiese pasado.
###System calls (syscalls)
La forma más frecuente, para un proceso, de comunicarse con el SO son las sycalls. Los syscalls son rutinas escritas en lenguajes de bajo nivel que permiten hacer uso de los servicios habilitados por el sistema. Por lo general, para hacer un syscall, se pasa el número correspiendente a la syscall que se desea hacer al registro indicado por el sistema operativo (en Linux el registro `rax`). Después se ejecuta una interrupción del tipo **TRAP** que cambia de modo usuario a modo kernel y luego se ejecuta el handler correspondiente. Por último, se vuelve a modo usuario y, si es posible, se retorna el control al proceso con el PC aumentado en uno.

Las syscalls se diferencian de las llamadas a funciones de libreria, en que ejecutan código provisto por el kernel en modo kernel cuando las otras se ejecutan con los privilegios del proceso que la llamó .

Las syscalls pueden ser agrupadas en seis grandes categorias:
* **De control de procesos**
   
   Crean, borran o modifican el estado y/o los atributos de un proceso.
* **De administración de archivos**
	
   Crean, borran, abren, cierran, leen o modifican archivos.
* **De administración de dispositivos**
  
   Permiten, a los procesos, usar los recursos del sistema (los recursos pueden ser pensados como dispositivos físicos o virtuales)
* **De mantenimiento de información**

   Permiten acceder a informacion del sistema (fecha, hora, nombre del SO, archivos y otros atributos)
* **De Comunicaciones**
	
	Permiten que dos o mas procesos y/o dispositivos intercambien información (pasandose mensajes o a través de memoria compartida).

###Estados de un proceso
* **New**

   Cuando el proceso es recien creado. En Linux, la única syscall que permite crear un nuevo proceso es `fork`. Esta, crea un clon exacto del proceso que llamó a la syscall.
* **Terminated**

   Cuando el proceso termino de ejecutarse. Esto se puede deber a varios movitos:
   * Porque terminó lo que debía hacer.
   * Porque hubo algún error durante la ejecución.
   * Otro proceso lo obligó a terminar.
* **Ready**

   Cuando el proceso esta listo para ser ejecutado pero no hay recursos disponibles para que esto ocurra.
* **Running**

   Cuando el proceso esta siendo ejecutado
* **Waiting/Bloqued**

   El proceso no se puede ejecutar porque esta esperando algún evento externo a este ocurra. (Por ejemplo esperando una operacion de I/O).

### Trancisiones entre estados
![State_Graph](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/state_graph.png)

### Jerarquía de procesos
En algunos sistemas, cuando un proceso crea otro proceso, el proceso padre y el proceso hijo son asociados de alguna forma. El proceso hijo puede, a su vez, crear mas procesos. En Linux, un proceso, todos sus hijos y cualquier proceso que desciendan de estos forman grupo de procesos.

Cuando el sistema empieza (en Linux), se lanza un proceso `init` que lee en un archivo cuantas terminales debe haber y luego se "_forkea_" en un nuevo proceso por cada terminal. Estos procesos esperan a que algun usuario se loguee, si el login es exitoso, la terminal ejecuta una shell para aceptar comandos. Y estos comandos podrian generar más procesos. Así, todos los procesos del sistema pertenecen al mismo árbol con raíz `init`.

##Comunicación entre procesos
##Ejercicio 7
##Ejercicio 8
##Ejercicio 9
##Ejercicio 10
##Ejercicio 11
##Ejercicio 12
##Ejercicio 13
##Ejercicio 14
##Ejercicio 14
##Ejercicio 15
##Ejercicio 16
##Ejercicio 17
##Ejercicio 18
##Ejercicio 19