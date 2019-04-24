# Enunciado
Se pide un programa justiciero en C que ejecute el comando pasado por parámetro, no permitiéndole
a este enviar una signal a otro proceso mediante kill. En caso que el comando especificado intente enviar la
signal, se debe abortar su ejecución y mostrar el mensaje: _“Se ha hecho justicia!”_. Por ejemplo:
```bash
$ ./justiciero kill -9 28988
Se ha hecho justicia!
```
# Solución
El ejercicio esta pensado para que entendamos como funciona `ptrace`, una función provista por linux que permite a un proceso observar y controlar la ejecución de otro. El prototipo de la función es el siguiente: 
```c
     long ptrace(enum __ptrace_request request, pid_t pid,
                   void *addr, void *data);
```
Para entenderlo bien , lean el `man 2` porque dependiendo del `request` (que puede ser algun valor de la lista interminable de constantes descriptas en el `man`) varia el comportamiento de la función. Aca solamente voy a explicar como funciona cuando se le pasa los request que usamos en el programa.

## Código
### Función main
```c
int main(int argc, char* argv[]) {
	int status;
	pid_t child;

	if (argc <= 1) {
		fprintf(stderr, "Uso: %s commando [argumentos ...]\n", argv[0]);
		exit(1);
	}

	/* Fork en dos procesos */
	child = fork();
	if (child == -1) { perror("ERROR fork"); return 1; }
	if (child == 0) {
		/* Comportamiento del hijo */
	} else {
		/* Comportamiento del padre */
	}
	return 0;
}
```
La estructura básica del main, es exactamente la misma que la explicada en el [Ejercicio 1](https://github.com/Gian150/talleres-so/wiki/Ejercicio-1-(Taller-Ptrace)#funci%C3%B3n-main)

### Comportamiento del hijo
```c
	if (child == 0) {
		/* S'olo se ejecuta en el Hijo */
		int trace = ptrace(PTRACE_TRACEME, 0, 0, 0);
		execvp(argv[1], argv+1);
	
	} else {

```
El proceso hijo solo hace dos cosas: Primero, llama a `ptrace` con el request `PTRACE_TRACEME` que indica que esta dispuesto a que lo sigan a todos lados (hasta al baño si es necesario). Los demás parámetros no son tomados en cuenta cuando se usa este request. Después se llama a `execvp`, su funcionamiento esta explicado en el [Ejercicio 1](https://github.com/Gian150/talleres-so/wiki/Ejercicio-1-(Taller-Ptrace)#comportamiento-del-hijo)

### Comportamiento del padre
```c
} else {
		/* S'olo se ejecuta en el Padre */
		while(1) {
			if (waitpid(child, &status, 0) < 0) { perror("waitpid"); break; }
			if (WIFEXITED(status)) break; /* Proceso terminado */
			
```
* `pid_t waitpid(pid_t pid, int *status, int options)` toma como parametro el process id del proceso al que hay que esperar, `status` es una variable donde se va a guardar el estado de ese proceso y `options` no nos interesa. La diferencia con la función `wait` usada en el primer ejercicio, es que esta función espera a cualquier cambio de estado del hijo, mientras `wait` espera a que el hijo termine.
```c
			int sys_no = ptrace(PTRACE_PEEKUSER, child, 8*ORIG_RAX, 0);
```
Se llama a `ptrace` con el request `PTRACE_PEEKUSER`. En este caso, la función usa los parametros `pid` y `addr` para leer el valor de un registro en el proceso con el pid especificado.

Nos interesa identificar el número de las syscall a la que llama el proceso hijo para poder actuar en consecuencia. Cuando un proceso hace una syscall, se ejecutan las siguientes instrucciones:

```nasm
mov	eax, sys_call	; system call number a eax.
int	0x80		; call kernel
```
Entonces, para identificar la syscall solo nos hace falta leer el registro `eax` o `rax` (estamos en 64 bits) de ahi el parámetro que pasamos a la función.

```c

			if(sys_no == SYS_kill) {
				printf("Se ha hecho justicia\n");
				sigkill(PTRACE_KILL, child,0,0);
				break;
			} else{
				int syscall_enter = ptrace(PTRACE_SYSCALL, child, 0, 0);
			}	
```
Si `sys_no` devuelve el número de la syscall `kill` (esta constante esta definida en alguna libreria) imprimimos "Se ha hecho justicia", antes de que se haya hecho justicia, y despues hacemos justicia usando la función `ptrace` con el request `PTRACE_KILL` que mata el proceso. En el man se aclara que usar esta función de esta manera está deprecado y que directamente se puede usar `kill(SIGKILL, child)`.
Si el syscall no es un `kill` entonces damos el ok al proceso hijo para que continue su ejecución con la llamada a `ptrace` con la request `PTRACE_SYSCALL`

```c
		}

		ptrace(PTRACE_DETACH, child, 0,0);
	}
```
Y por último esto que supuestamente devuelve a la ejecución al proceso hijo, pero no se si es necesario, esta por las dudas.

## Archivo de resolución
[justiciero.c](https://github.com/Gian150/talleres-so/blob/master/taller-ptrace/justiciero.c)

### Compilación
```shell
$ g++ justiciero.c -o justiciero
```