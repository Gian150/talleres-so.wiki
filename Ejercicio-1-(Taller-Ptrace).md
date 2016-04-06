# Enunciado
Como parte de un proyecto de ingenierıa reversa, se cuenta con un archivo ejecutable (hai, en la pagina
de la materia) y se desea saber que interacción tiene con el sistema operativo. Para ello se debe analizar el
comportamiento mediante la herramienta strace (no es legal decompilar el programa) y escribir un programa
en C que presente el mismo comportamiento.

# Resolución
##Strace
Para ver el comportamiento del ejecutable se usó el comando strace que muestra en pantalla las llamadas a funciones del sistema que realiza el proceso con los parámetros indicados (en este caso, probamos el comportamiento de `hai` cuando se le pasa `ls` como parámetro:
```shell
strace -f ./hai ls
```
La opción `-f` muestra el pid del proceso que hizo la syscall (cuando hay mas de un proceso que se originaron de la ejecución de `hai`.

No voy a mostrar el trace aca, es muy largo XD, pero creanme que lo que pasa es:

1. El padre crea un hijo.
2. El padre mapea la señal `SIGINT` a una función que lo hace entrar en un wait activo.
3. El hijo mapea la señal `SIGURG` a una función que le hace escribir "ya va!".
4. El padre bloquea la señal `SIGCHLD` (hace que el hijo no pueda mandar esta señal).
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

##Código
Veamos el código por partes:
###Variables globales
```c
int counter = 0;
int status;
pid_t child;
```
`counter`, `status` y `child` son 3 variables globales que pueden usar cualquier función. Estas variables no son compartidas al proceso hijo. Cuando el hijo se crea, se copian estas variables al nuevo proceso, cualquier modificación que hagamos en las variables del padre no se verá reflejada en las variables del hijo.

* `counter` va a ser usada para controlar la cantidad de veces que se hace el loop de los pasos 4 a 9.
* `status` es un entero en el que se va a guardar el estado del proceso hijo cada vez que este se modifique.
* `child` es donde se va a guardar el process id del proceso hijo.

### Funciones de mapeo de señales
Como indica se indica en los pasos 2 y 3 del strace, se modifica el comportamiento de las señales `SIGINT` y `SIGURG` para el padre y el hijo, respectivamente. Para lograr esto, una vez creado el hijo, se llama a la funcion `signal(int signum, sighandler_t handler)` que mapea la interruipción de una señal a una función de tipo void que toma un entero como parámetro.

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
}
```
   Vemos que `waitChild` usa las siguiente funciónes provistas por linux:
   * `pid_t wait4(pid_t pid, int *status, int options,struct rusage *rusage)`: 
      Esta función hace que el padre de un proceso espere a que el hijo con process id `pid` cambie de estado (mande una señal de cualquier tipo, este por entrar a un syscall, termine, etc) y guarda el nuevo estado en la dirección de memoria `status`. Los parámetros `options` y `rusage` los seteamos en 0 porque no los usamos.

      Esta función devuelve el process id del hijo si la función se ejecutó bien, o -1 si hubo algun error.

      Vemos que en este caso le pasamos `-1` como pid, esto significa que espera a que cualquier proceso hijo cambie de estado.

   * `WIFEXITED(status)` y `WEXITSTATUS(status)` son dos funciones que checkean el valor `status`. La primera checkea que `status` sea un estado de salida, es decir, si el hijo terminó o no terminó. Si terminó, `WEXITSTATUS` checkea con que valor terminó el hijo. En la función `waitChild`, comparamos este valor con cero par checkear el hijo haya terminado correctamente.

   En resumen, la función `waitChild` entra en un loop infinito que se rompe cuando el proceso hijo termina de manera correcta.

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
Se llama a la función `fork()` que crea un proceso nuevo (el proceso hijo), asigna, a la variable `child` del padre, el id del proceso creado y, a la variable `child` del nuevo proceso un cero si el proceso es creado correctamente.

Si hubo un error `fork()` devuelve `-1`

```c
	if (child == -1) { perror("ERROR fork"); return 1; }
	if (child == 0) { //Comportamiento del hijo
		/* Comportamiento del hijo */
	} else {
		/* Comportamiento del padre */
	}

	return 0;
}
```
Luego, se checkea que el hijo haya sido creado correctamente. Si pasa esto, entonces tenemos dos procesos uno en el que `child` tiene un valor distinto de cero y otro en el que esa variable es cero. Si esa variable es cero, entonces lo identificamos como al proceso hijo y al entrar en el condicional se hace verdadera la condición `child == 0` por lo que se ejecuta la primer rama del `if`. Si el proceso es el padre entonces se ejecuta la segunda rama del `if`.

### Comportamiento del padre
Veammos el código dentro del bloque del `else` que especifica lo que debe hacer el proceso padre una vez creado el proceso hijo:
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

* `tiempo` y `resto` son estructuras que sirven para especificar intervalos de tiempo. `tv_sec` son los segundos que dura el intervalo y `tv_nsec` los microsegundos que dura el intervalo. El intervalo dura en total `tv_sec*1000 + tv_nsec` microsegundos.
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
	}
```
Y por último un `while` que realiza 5 ciclos. Paso por paso, se realizan llamadas a las siguientes funciones:
* `int sigprocmask(int how, const sigset_t *set, sigset_t *oldset)` esta función toma dos conjuntos de señales

### Archivo de resolución
* [hai2.c](https://github.com/Gian150/talleres-so/blob/master/taller-ptrace/hai2.c).

### Compilación
```shell
g++ hai2.c -o hai2
```