#Scheduling
El objetivo de la multi-programación es tener procesos ejecutandose constantemente para maximizar el uso de la CPU. Varios procesos son mantenidos en memoria al mismo tiempo, cuando un proceso tiene que esperar, el sistema operativo le otorga el cpu a otro proceso.

La ejecución de procesos consiste en un ciclo de ejecución de CPU y espera de I/O. Los procesos alternan entre estos dos estados. El proceso comienza con una ráfaga de CPU (CPU-burst) que es seguida por una ráfaga de I/O (I/O-burst). Esta es seguida por una ráfaga de CPU que es seguida por una ráfaga de I/O, así. Eventualmente se llega a la última ráfaga de CPU que termina con un pedido al sistema para terminar la ejecución.

##Políticas clásicas de scheduling
Los algoritmos de scheduling pueden ser divididos en dos grandes categorias dependiendo como maneja las interrupciones del clock:
 * Un scheduler **NonPreemptive** elige ejecutar un proceso y lo deja correr hasta que es bloqueado o voluntariamente libera el cpu. No se toma ninguna decisión de schedudling durante la interrupción del clock, salvo que haya en espera un proceso de más prioridad.
 * Un scheduler **Preemptive** deja correr un proceso por una cantidad fija de tiempo, si este no terminó al final del intervalo asignado, el proceso es suspendido y el scheduler elige otro proceso para ejecutar.

###Objetivos de los algoritmos de scheduling
Se busca optimizar:
* **Fairness** o Justicia: Todos los procesos tienen una cantidad justa de tiempo de uso del CPU.
* **Balance** o Eficencia: Tratar que la CPU este ocupada todo el tiempo.
* **Throughput** o Rendimiento: Número de procesos que son completados por unidad de tiempo.
* **Turnaround Time** o Tiempo de ejecución: El intervalo que ocurre desde que un proceso es cargardo hasta que este finaliza.
* **Waiting time** o Tiempo de espera: Suma de los períodos que un proceso gasta en la cola de espera.
* **Response time** o Latencia: Tiempo requerido para que un proceso comience a dar resultados (Se ponga en ejecución por primera vez)

### Algóritmos de Scheduling
#### Fist-Come, First-Served (FCFS) o First-In, First-Out (FIFO)
Este es el algoritmo más simple de scheduling nonpreemptive. En este, los procesos son asignados a la CPU en el orden en que fueron cargados, hay una única cola de procesos listos. Cuando el primer proceso llega, este se comienza a ejecutar inmediatamente y corre hasta que termine o es bloqueado. A medida que van llegando otros procesos estos se van agregando al final de la cola a la espera de que el anterior proceso termine o se bloquee. Cuando el proceso bloqueado vuelve al estado ready, el mismo se encola al final de la cola.

La gran desventaja de este algoritmo es que el tiempo promedio de espera (waiting time) es muy alto.
#### Shortest Job First (SJF)
Suponiendo que se conoce el tiempo de ejecución de un proceso, SJF da prioridad a los procesos con menor tiempo de ejecución. Este algoritmo es nonpreemptive. Dado un conjunto de procesos (estos procesos llegan al mismo tiempo) se logra conseguir el minimo tiempo promedio de espera. Sin embargo, este tipo de scheduler no es implementable a nivel personal computer ya que no hay manera de saber durante cuanto tiempo van a ser ejecutados los distintos procesos.

#### Shortest Remaining Time Next (SRTN)
Es la versión preemptive del SFJ, elige el proceso que le quede menos tiempo de ejecución.

#### Round Robin (RR)
En este algoritmo, cada proceso es asignado un intervalo de tiempo (quantum) durante el cual es ejecutado. Cuando dicho intervalo termina o el proceso se bloquea o termina, el CPU desaloja el proceso y pasa a ejecutar otro. La eficencia del algoritmo de RR depende del tamaño del quantum. Por un lado si el quantum es demasiado largo, la política de RR terminaría siendo muy parecida a la del FCFS y por otro, si el quantum es demasiado pequeño, la cantidad de context switch que se deben relizar puede llegar a ser excesiva en comparación con el tiempo en el que el proceso, efectivamente, se esta ejecutando. El tiempo durante el que se realiza el context switch es considerado tiempo perdido. Por este motivo se debe encontrar un tamaño de quantum adecuado para optimizar el tiempo de ejecucion (turnaround) y el uso del cpu.

#### Priority Queue
En este tipo de scheduler, a cada proceso se le asigna un valor de prioridad y al momento de decidir que proceso es el siguiente, se elige al de mayor prioridad. Para preevenir que estos procesos corrarn indefinidamente, el scheduler asigna un quantum durante el cual proceso se ejecuta y luego se le baja la prioridad. 

Por lo general, los procesos son agrupados en clases de prioridad y se usa la prioridad de ejecución entre las clases pero dentro de cada clase hay un round robin para que los procesos de dicha clase se ejecuten lo mas justamente posible.

El algoritmo es el siguiente: Mientras allá procesos en la cola de prioridad mas alta, hacer round robin entre esos procesos. Cuando la cola quede vacia, hacer round robin con los procesos de la siguiente cola de prioridad hasta que esta quede vacía, luego hacer lo mismo con la tercer cola de prioridad y asi hasta haber recorrido todas las colas de prioridad.


### Diagrama de Gantt

Un diagrama de Gantt es un gráfico de barras cuyo objetivo es mostrar el estado de cada uno de los procesos existentes en un sistema durante un período de tiempo determinado.

#### Básico

![Diagrama de Gantt](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/gant_diagrams/p2_ejercicio7.png)

![Diagrama de Gantt 2](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/gant_diagrams/p2_ejercicio7RR.png)

Arriba se muestran los diagramas de gantt pedidos en el ejercicio 7 de la práctica 2 con un scheduler FCFS y un scheduler tipo Round Robin con quantum de 1 ciclo.

En ambos,se puede ver que cuando comienza la línea temporal, el proceso 0 ya está listo para correr, por lo que se ocupa un ciclo de reloj para hacer un context switch hacia el mismo. Una vez realizado el context switch, el proceso es ejecutado hasta que termina, en el caso del FSFC, o se acaba su cuantum, en el caso del Round Robin.

En el mismo momento 0, se cargan el resto de los procesos en el orden especificado en el ejercicio.
Notar que cuando el proceso termina y se inicia otro, en el FSFC, o cuando a un proceso se le termina el quantum asignado, se debe tomar en cuenta el tiempo que tarda en realizarse el context switch entre proceso antes de empezar a marcar el intervalo de ejecución del mismo. El proceso desalojado, si terminó, pasa a _unloaded_, si no, pasa a _ready_.

#### Bloqueos

![Diagrama de Gantt bloqueo sin desalojo](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/gant_diagrams/bloqueo_sin_desalojo.png)

En este nuevo diagrama, vemos, como representar el bloqueo de un proceso cuando se usa un algoritmo de scheduling que no reacciona a los bloqueos de los procesos. Cuando un proceso es bloqueado, el procesador permanece en un "busy waiting" hasta que el proceso deja de estarlo. Esto es representado superponiendo el estado _blocked_ con el estado _running_

![Diagrama de Gantt bloqueo con desalojo](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/gant_diagrams/bloqueo_con_desalojo.png)

Cuando el scheduler decide desalojar el proceso cuando es bloqueado, el mismo pasa de _running_ a _blocked_, se realiza un context switch y se pasa a ejecutar el siguiente proceso de la cola. Mientras tanto, el proceso desalojado permanece en estado _blocked_ hasta que está listo. En ese momento pasa a estado _ready_ y debe esperar a que sea de nuevo su turno para volver a ser ejecutado.

#### 2 o más núcleos y la tarea Iddle

![Diagrama de Gantt varios nucleos](https://github.com/Gian150/talleres-so/blob/master/wiki_documents/gant_diagrams/varios_nucleos.png)

##### 2 o más núcleos

Hasta ahora, todos los ejemplos mostrados eran ejecuciones de procesos y algoritmos de scheduling en procesadores de un solo núcleo. Cuando se desea representar una ejecución de procesos y schedulers en más de un nucleo, se identifica el núcleo en el que esta siendo ejecutado cada proceso escribiendo el número correspondiente al núcleo al que pertenece en cada barra de _running_.



Se muestra el diagrama de Gantt de un scheduler tipo Round Robin que permite, no solo un cambio de contexto, sino tambien un intercambio de procesos entre los núcleos (migración de procesos) de un procesador de 2 núcleos. Cuando un proceso se está ejecutando en el núcleo 0, se puede ver un 0 en la barra _running_, cuando se está ejecutando en el núcleo 1, se ve un 1.

Cuando ocurre una migración de proceso, el [PCB](https://github.com/Gian150/talleres-so/wiki/Practica-1#el-process-control-block-pcb) debe ser copiado de un núcleo al otro y, luego, se debe realizar el context switch. En este caso, tanto el context switch como el costo de migración son de 1 tick de reloj, por lo que cuando se realiza la migración entre procesos, se tomará 1 tick para realizar la migración, 1 tick para el context switch y luego se comenzará a ejecutar el proceso.


##### La tarea Iddle
Muchas veces, a pesar de todos nuestros esfuerzos, el procesador (o alguno de sus núcleos) se quedá sin procesos que ejecutar. En estas ocasiones, se dice que el procesador está desocupado o en estado **iddle**.

Este estado, es representado en el diagrama de Gantt como otro proceso que esta en estado _ready_ mientras el procesador está trabajando y en estado _running_ cuando el procesador está en iddle. En la última imágen se ve como al final de la ejecución, uno de los núcleos se quedó sin procesos que ejecutar y activa su estado iddle mientras el otro sigue trabajando con el único proceso activo que quedaba en la cola de ejecución.