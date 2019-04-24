# Enunciado
Como parte de un proyecto de ingenierıa reversa, se cuenta con un archivo ejecutable (hai, en la pagina
de la materia) y se desea saber que interacción tiene con el sistema operativo. Para ello se debe analizar el
comportamiento mediante la herramienta strace (no es legal decompilar el programa) y escribir un programa
en C que presente el mismo comportamiento.

# Resolución
## Strace
Para ver el comportamiento del ejecutable se usó el comando strace que muestra en pantalla las llamadas a funciones del sistema que realiza el proceso con los parámetros indicados (en este caso, probamos el comportamiento de `hai` cuando se le pasa `ls` como parámetro):
```bash
$ strace -f ./hai ls
```
La opción `-f` muestra el pid del proceso que hizo la syscall (cuando hay mas de un proceso que se originaron de la ejecución de `hai`).

No voy a mostrar el trace aca, es muy largo :grin:, pero creanme que lo que pasa es:

1. El padre crea un hijo.
2. El padre mapea la señal `SIGINT` a una función que lo hace entrar en un wait.
3. El hijo mapea la señal `SIGURG` a una función que le hace escribir "ya va!".
4. El padre bloquea la señal `SIGCHLD` (Mas adelante explico que significa bloquear una señal).
5. El padre mapea la señal `SIGCHLD` a la dirección 0.
6. El padre desbloquea la señal `SIGCHLD`.
7. El padre imprime en pantalla `sup!`.
8. El padre manda la señal `SIGURG` al hijo.
9. El padre espera 1 segundo.
10. El hijo escribe `ya va!`.
11. Se repiten paso 4 a 9, 4 veces más.
12. El hijo manda la señal `SIGINT` al padre.
13. El padre espera a que muera el hijo.
14. El hijo ejecuta el programa pasado como párametro a `hai`.
15. El hijo muere.
16. El padre deja de esperar y muere.

***NOTA***: Los pasos 4,5,6 son acciones que se desencadenan de realizar el paso 3, esto significa que al momento de implementar el programa que simule dichos pasos no es necesario implementarlos. A pesar de esto, la solución aquí mostrada si los implementa.

## Código
Veamos el código por partes:
### Variables globales
```c
int counter = 0;
int status;
bool tengoQueParar = false;
pid_t child;
```
`counter`, `status`, `tengoQueParar` y `child` son 4 variables globales que pueden usar cualquier función. Estas variables no son compartidas al proceso hijo. Cuando el hijo se crea, se copian estas variables al nuevo proceso, cualquier modificación que hagamos en las variables del padre no se verá reflejada en las variables del hijo.

* `counter` va a ser usada para controlar la cantidad de veces que se hace el loop de los pasos 4 a 9.
* `status` es un entero en el que se va a guardar el estado del proceso hijo cada vez que este se modifique.
* `tengoQueParar` es un booleano que va a usar el proceso padre para saber cuando debe terminar
* `child` es donde se va a guardar el process id del proceso hijo.

### Funciones de mapeo de señales
Como se indica en los pasos 2 y 3 del strace, se modifica el comportamiento de las señales `SIGINT` y `SIGURG` para el padre y el hijo, respectivamente. Para lograr esto, una vez creado el hijo, se llama a la funcion `signal(int signum, sighandler_t handler)` que mapea la señal `signum` a `handler`, una función de tipo void que toma un entero como parámetro. Esto quiere decir, que cada vez que el proceso reciba la señal `signum`, el comportamiento de la interrupción es modificado para que se ejecute la función pasada como parametro en vez de realizar la acción que fue especifacada por el kernel.

Entonces declaramos las siguientes dos funciones: 
* `void increaseCounter(int signum)` que va a ser asignada a `SIGURG` en el proceso hijo
   ```c
   void increaseCounter(int signum){
	counter++;
	fprintf(stdout, "ya va!\n");
   }
   ```
* `void waitChild(int signum)` que va a ser asignada a `SIGINT` en el proceso padre

   ```c
    void waitChild(int signum){
		while(1) {
			if (wait4(-1, &status,0,0) < 0) { perror("waitpid"); break; }
			if (WIFEXITED(status) && WEXITSTATUS(status) == 0) break; /* Proceso terminado */
		}

		tengoQueParar = true;
    }
   ```
   Vemos que `waitChild` usa las siguiente funciónes provistas por linux:
   * `pid_t wait4(pid_t pid, int *status, int options,struct rusage *rusage)`: 
      Esta función hace que el padre de un proceso espere a que el hijo con process id `pid` cambie de estado (mande una señal de cualquier tipo, este por entrar a un syscall, termine, etc) y guarda el nuevo estado en la dirección de memoria `status`. Los parámetros `options` y `rusage` los seteamos en 0 porque no los usamos.

      Esta función devuelve el process id del hijo si la función se ejecutó bien, o -1 si hubo algun error.

      En este caso le pasamos `-1` como `pid`, esto significa que espera a que cualquier proceso hijo cambie de estado.
   * `WIFEXITED(status)` y `WEXITSTATUS(status)` son dos funciones que checkean el valor `status`. La primera checkea que `status` sea un estado de salida, es decir, si el hijo terminó o no terminó. Si terminó, `WEXITSTATUS` checkea con que valor terminó el hijo. En la función `waitChild`, comparamos este valor con cero para asegurarnos que el hijo haya terminado correctamente.

   En resumen, la función `waitChild` entra en un loop infinito que se rompe cuando el proceso hijo termina de manera correcta. Luego, la variable `tengoQueParar` se setea a `true`.

### Función main
```c
int main(int argc, char* argv[]) {
	if (argc <= 1) {
		fprintf(stderr, "Uso: %s commando [argumentos ...]\n", argv[0]);
		exit(1);
	}
```
El primer condicional solo checkea que se haya pasado un parámetro al programa.
```c
	/* Fork en dos procesos */
	child = fork();
```
Se llama a la función `fork()` que crea un proceso nuevo (el proceso hijo). Este nuevo proceso ejecuta el mismo código que el proceso padre a partir de este punto, es decir, que el comportamiendo del hijo depende de las líneas de código que se encuentran por debajo del `fork`. La forma de diferenciar ambos procesos que se asigna a la variable `child` del padre el id del proceso creado y, a la variable `child` del nuevo proceso, un cero si el proceso es creado correctamente.

Si hubo un error `fork()` devuelve `-1`

```c
	if (child == -1) { perror("ERROR fork"); return 1; }
	if (child == 0) {
		/* Comportamiento del hijo */
	} else {
		/* Comportamiento del padre */
	}

	return 0;
}
```
Luego, se checkea que el hijo haya sido creado correctamente. Si pasa esto, entonces tenemos dos procesos uno en el que `child` tiene un valor distinto de cero y otro en el que esa variable es cero. Si esa variable es cero, entonces lo identificamos como al proceso hijo y al entrar en el condicional se hace verdadera la condición `child == 0` por lo que se ejecuta la primer rama del `if`. Si el proceso es el padre entonces se ejecuta el `else`.

### Comportamiento del padre
Veamos el código dentro del bloque del `else` que especifica lo que debe hacer el proceso padre una vez creado el proceso hijo:
```c
	} else { // Comportamiento del padre
		signal(SIGINT, waitChild);
```
La primer función llamada es `signal` que es, como expliqué mas arriba, la función que mapea a la señal `SIGINT` la función `waitChild`.
```c
		sigset_t emptySet;
		sigemptyset(&emptySet);

		sigset_t toBlock;
		sigemptyset(&toBlock);
		sigaddset(&toBlock, SIGCHLD);

		timespec tiempo;
		tiempo.tv_sec = 1;
		tiempo.tv_nsec = 0;

		timespec resto;
```
Las lineas que le siguen, son declaraciones de variables que despues se van a usar con distintos objetivos:
* `emptySet` y `toBlock` son variables del tipo `sigset_t` que representan conjuntos de señales. Cuando se llama a la función `sigemptyset(sigset_t* set)` se inicializa estas variableas como conjuntos vacios y luego con `sigaddset(sigset_t* set, int signum)` le agregamos un elemento al conjunto pasado como parámetro. Para aclarar, tenemos que:
   * emptySet = {}
   * toBlock = {SIGCHLD}

   Estas variables son usadas más adelante por la función `sigprocmask`.
* `tiempo` y `resto` son estructuras que sirven para especificar intervalos de tiempo. `tv_sec` y `tv_nsec` son los únicos dos atributos de estas estructuras e indican que el intervalo definido dura en total `tv_sec*(1e+9) + tv_nsec` nanosegundos.
```c
		while(counter < 5){
			sigprocmask(SIG_BLOCK, &toBlock, 0);
			signal(SIGCHLD, 0);
			sigprocmask(SIG_SETMASK, &emptySet, 0);
			nanosleep(&tiempo, &resto);
			fprintf(stdout, "sup!\n");
			kill(child, SIGURG);
			counter ++;
		}
```
Luego hay un `while` que realiza 5 ciclos. Paso por paso, se realizan llamadas a las siguientes funciones:
* `int sigprocmask(int how, const sigset_t *set, sigset_t *oldset)` es una función que toma dos conjuntos de señales y se comporta distinto dependiendo que se le pase en `how`. Solamente voy a explicar lo que hace la función cuando se le pasan los parametros que usamos en el ejercicio pero hay mas variantes:
   * `SIG_BLOCK`: Agrega todas las señales del conjunto `set` al conjunto de señales bloqueadas
   * `SIG_SETMASK`: Setea a `set` el conjunto de señales bloqueadas (el conjunto anterior es "eliminado").
   
   El último parámetro de la función (`oldset`) solo sirve para guardar el conjunto vigente antes de que la función fuese llamada. Nosotros lo seteamos a `NULL` (cero) porque no nos interesa guardarlo.

   Aclaro, "bloquear una señal" significa que el proceso no hace nada cuando recibe dicha señal.
* `signal` fue explicada en la sección de **Funciones de mapeo de señales** (Aca no hay link, usen la ruedita del ratón, no sean vagos)
* `int nanosleep(const struct timespec *req, struct timespec *rem)` suspende la ejecución de un proceso durante un intervalo de tiempo cuya duración está especificada en `req`. En el caso de que el proceso sea interrumpido por alguna señal, se guarda en `rem` el tiempo que hubiese faltado para que la función terminase correctamente.
* `fprintf` no creo que haya que explicarlo a esta altura de la carrera (?)
* ` int kill(pid_t pid, int sig)` manda la señal `sig` a uno o varios procesos indicados en `pid`. En este caso, como usamos el process id del proceso hijo (que es mayor a cero), solo se manda la señal a este.

Entonces, en castellano,el ciclo hace lo siguiente:

1. Agrega a las señales bloqueadas la señal `SIGCHLD` (`sigprocmask`)
2. Mapea `SIGCHLD` a la dirección de memoria nula  (`signal`)
3. Deja vacio el conjunto de señales bloqueadas (`sigprocmask`)
4. Se suspende durante 1 segundo o hasta que le manden una interrupcion (`nanosleep`)
5. Imprime `sup!` (`fprintf`)
6. Manda la señal `SIGURG` al proceso hijo (`kill`)

```c

		while(!tengoQueParar){

		}
}
```
Y por último entra un ciclo que no para hasta que la variable `tengoQueParar` sea verdadera. Tengamos en cuenta que esperamos que el hijo mande una señal `SIGINT` al padre, lo que desencadenaría en una interrupción que ejecuta la función `waitChild` que definimos en [Funciones de mapeo de señales](https://github.com/Gian150/talleres-so/wiki/Ejercicio-1-(Taller-Ptrace)#funciones-de-mapeo-de-se%C3%B1ales) (Acá sí hay link :wink:) y esta función modifica `tengoQueParar`.

### Comportamiento del hijo
Ahora vemos, el código que ejecuta el hijo:
```c
	if (child == 0) { //Comportamiento del hijo
		
		signal(SIGURG, increaseCounter);

		while(counter < 5){

		}

		kill(getppid(), SIGINT);
		execvp(argv[1], argv+1);
		/* Si vuelve de exec() hubo un error */

	} else
```
Este es mucho mas simple y la mayoria de lo que hace tendría que haber quedado claro con todo lo que escribí arriba, asi que voy a hacer un resumen rápido:

1. Mapea la señal `SIGURG` a la función `increaseCounter` definida en **Funciones de mapeo de señales** (sin link otra vez :stuck_out_tongue_winking_eye:)
2. Entra en un `while` que se loopea mientras `counter` sea menor a 5.

   Recuerden, la variable `counter` se modifica en `increaseCounter`, es decir cada vez que se mande la señal `SIGURG` al proceso hijo. Y por como definimos el comportamiento del padre, esto ocurre 5 veces.
3. Manda la señal `SIGINT` al proceso padre.

   Aca usamos `pid_t getppid()` que devuelve el process id del padre del proceso ejecutandose actualmente.
   
   Esto va hacer que el padre ejecute la función `waitchild`.
4. Lo único nuevo:

   `int execvp(const char *file, char *const argv[])` ejecuta el binario `filename` con los argumentos que se le pasan en `argv`. La particularidad de esta función es que sobrescribe el stack, los registros y los datos usados por el proceso que hizo la llamada a esta función. Podemos decir que `execvp` transforma el proceso actual en uno nuevo y cuando la ejecución de este nuevo proceso termina, la función no devuelve el control al proceso que la llamo porque este proceso no existe más.
  
### Archivo de resolución
* [hai2.c](https://github.com/Gian150/talleres-so/blob/master/taller-ptrace/hai2.c).

### Compilación
```bash
$ g++ hai2.c -o hai2
```

### Aclaraciones sobre páginas del man
* Todas las funciones, salvo `execvp`, tienen una página en el `man 2` de linux.
* `wait4` es una función deprecada que solamente use por ser que el ejercicio pedia hacer ingenieria inversa. La página del `man 2` de esta función dice que veamos `waitpid`.
* `signal` no es recomendada porque su funcionamiento depende mucho de la versión de linux que se esta ejecutando. Una buena alternativa es `sigaction` que es más dificil de usar y más dificil de entender pero es más estable en cuanto comportamiento.
* `execvp` pertenece a la familia de funciones `exec` y en realidad es una especie de _front-end_ (horrible y sin dibujos, no como en html) para la función `execve` que si aparece en el `man 2`.