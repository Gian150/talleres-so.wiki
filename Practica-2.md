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
Suponiendo que se conoce el tiempo de ejecución de un proceso, SJF da prioridad a los procesos con menor tiempo de ejecución. Este algoritmo es nonpreemptive. Dado un conjunto de procesos (estos procesos llegan al mismo tiempo) se logra conseguir el minimo tiempo promedio de espera. Sin embargo, este tipo de scheduler no es implementable a nivel personal computer ya que en no hay manera de saber durante cuanto tiempo van a ser ejecutados los distintos procesos.

#### Shortest Remaining Time Next (SRTN)
Es la versión preemptive del SFJ, elige el proceso que le quede menos tiempo de ejecución.

#### Round Robin (RR)
En este algoritmo, cada proceso es asignado un intervalo de tiempo (quantum) durante el cual es ejecutado. Cuando dicho intervalo termina o el proceso se bloquea o termina, el CPU desaloja el proceso y pasa a ejecutar otro. La eficencia del algoritmo de RR depende del tamaño del quantum. Por un lado si el quantum es demasiado largo, la política de RR terminaría siendo muy parecida a la del FCFS y por otro, si el quantum es demasiado pequeño, la cantidad de context switch que se deben relizar puede llegar a ser excesiva en comparación con el tiempo en el que el proceso, efectivamente, se esta ejecutando. El tiempo durante el que se realiza el context switch es considerado tiempo perdido. Por este motivo se debe encontrar un tamaño de quantum adecuado para optimizar el tiempo de ejecucion (turnaround) y el uso del cpu.

#### Priority Queue
En este tipo de scheduler, a cada proceso se le asigna un valor de prioridad y al momento de decidir que proceso es el siguiente, se elige al de mayor prioridad. Para preevenir que estos procesos corrarn indefinidamente, el scheduler asigna un quantum durante el cual proceso se ejecuta y luego se le baja la prioridad. 

Por lo general, los procesos son agrupados en clases de prioridad y se usa la prioridad de ejecución entre las clases pero dentro de cada clase hay un round robin para que los procesos de dicha clase se ejecuten lo mas justamente posible.

El algoritmo es el siguiente: Mientras allá procesos en la cola de prioridad mas alta, hacer round robin entre esos procesos. Cuando la cola quede vacia, hacer round robin con los procesos de la siguiente cola de prioridad hasta que esta quede vacía, luego hacer lo mismo con la tercer cola de prioridad y asi hasta haber recorrido todas las colas de prioridad.
