# Pipes (Ordinary Pipes)
Un **pipe** es un canal unidireccional de comunicación entre dos procesos, es decir, permiten la comunicación en un solo sentido, uno de los procesos solo puede escribir y el otro solo puede leer lo escrito por el otro. Si ambos procesos deben ser capaces de mandar y recibir datos, se deben usar dos pipes, uno en cada dirección.

Es UNIX, los pipes son creados usando la función ```pipe(int fd[])``` que inicializa y hace posible el acceso al mismo a través de dos files descriptors: ```fd[0]``` es el lado por el que se escribe y ```fd[1]``` el lado por el  que se lee. Al ser tratados como una especie de archivos, los pipes, pueden ser accedidos usando las syscalls ```read()``` y ```write()``` provistas por el sistema.

Por lo general, en UNIX, un proceso padre crea un pipe y luego realiza una llamada a ```fork()``` creando un proceso hijo. Después de esto, dependiendo como es el flujo de datos, el hijo y el padre cierran el extremo del pipe que no van a usar para asegurar que el proceso lector pueda detectar el end-of-file cuando el escritor haya cerrado su extremo del pipe.

# Enunciado
Se pide implementar parte de la funcionalidad de un de shell minimal. El mismo solo soporta comandos
de dos formas: 

1. el nombre de programa (más argumentos), por ejemplo, _ls -al_; o 
2. más de un programa comunicados por |, por ejemplo, _ls -al | wc -l | awk ’{ print $2 }’_.

* Implemetar la función encargada de ejecutar, como un subproceso, cada uno de los programas que forman
el comando. La misma retorna 0 en caso de éxito y -1 en caso de error, y tiene la siguiente aridad:

  * int run(char *program name[], char **program argv[], unsigned int count)
  * program name: Es un arreglo con los nombres de los programas del comando ingresado.
  * program argv: Es un arreglo de punteros a los argumentos de cada programa invocado dentro del
comando.
  * count: Es la cantidad de programas invocados en el comando.

* Tener en cuenta que los subprocesos tienen que poder comunicarse entre sı́ de modo de que el comando _ls
-al | wc -l | awk ’{ print $2 }’_ se comporte de la misma manera que lo harı́a en cualquier otro
shell.

# Solución
La función ```run()``` se debe encargar de inicializar los pipes, crear los procesos hijos que ejecutarán los comandos pasados por parámetro y hacer que estos procesos ejecuten dichos comandos, además de hacer cada uno cierre los pipes que no va a usar. El código completo de la solución está en el archivo [mini_shell.c](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-shell/mini-shell.c).

## Aclaraciones
* Cuando en el código se pone ```FORN(i,n)``` es una forma corta de poner ```for(int i = 0; i < n; i++)```
* Cuando en el código se pone ```CHCK_FOR_ERROR(cosaRara, string)``` es una forma corta de poner:
  
  ```c
   if(cosaRara < 0){
      perror(string);
      exit(1);
   }
```

## Código
### Inicialización de pipes
```c
int run(char *program_name[], char **program_argv[], unsigned int count) {

	int pipes[count][2];
	int pid;

	FORN(i, count) {
		CHCK_FOR_ERROR(pipe(pipes[i]), "creando pipes")
	}
```
Comenzamos declarando e inicializando todos los pipes, creamos un pipe por cada programa pasado por parámetro. ```pipes``` es el array que guarda los file despcriptor de cada uno.

### Creación de los procesos hijos
```c
	FORN(i, count) {
		CHCK_FOR_ERROR((pid = fork()), "creando hijos")
		
		if(pid == 0) {
			FORN(j, count){
				// Solo voy a leer de mi pipe
				if(j != i) CHCK_FOR_ERROR(close(pipes[j][0]), "closing reading pipes")
				// SOlo voy a escribir en el pipe del siguiente proceso
				if(j != i + 1) CHCK_FOR_ERROR(close(pipes[j][1]), "closin writing pipes")
			}

			if(i == 0){
				// Soy el primer hijo, no leo nisiquiera de mi pipe
				CHCK_FOR_ERROR(close(pipes[i][0]), "closing my read-end pipe")
				dup2(pipes[i+1][1], 1); //redirigo mi stdout
			} else if(i == count - 1) {
				// Soy el último hijo, no mando mis resultados a nadie
				dup2(pipes[i][0], 0); //redirigo mi stdin
			} else {
				dup2(pipes[i][0], 0); // redirigo mi stdin
				dup2(pipes[i+1][1], 1); //redirigo mi stdout
			}

			execvp(program_name[i], program_argv[i]);
		}
	}
```

Se realizan ```count``` iteraciónes en las que se crean los hijos y se especifica su comportamiento dependiendo que hijo sea el creado. Veamos por pasos lo que hace cada iteración:
* Se realiza una llamada a ```fork()``` para crear un hijo.
* En ambos proceso se checkea cual es el proceso hijo, si es el padre, sigue su ejecución con el for, si es el hijo:
      * Cierra todos los pipes salvo su pipe de lectura y el pipe de escritura del siguiente proceso con la funcion ```close(int fd)```.
      * Si es el primer hijo, cierra su propio pipe de lectura y redirige su salidad standar al pipe de escritura del siguiente proceso con la función ```dup2(int newfd, int oldfd)```.
      * Si es el último hijo, su pipe de escritura ya está cerrado y solo redirige su canal de entrada hacia su pipe de lectura (esto hace que los parametros que tome, los tome leyendo de este pipe)
      * Si es cualquier otro hijo, se redirige el stdout al pipe del siguiente proceso y el stdin a su pipe de lectura
      * Cada hijo ejecuta el comando que le corresponde con ```execvp```, esperando a que el hijo anterior termine para leer su salida y usarlo como parámetro. Recordar que ```execvp``` no retorna nada, una vez  ejecutada la función el proceso termina automaticamente.

### Terminación de la función
```c
	// Soy el padre, cierro todos los pipes, yo no los voy a usar
	if(pid != 0) {
		FORN(i, count){
			CHCK_FOR_ERROR(close(pipes[i][0]), "closing pipes")
			CHCK_FOR_ERROR(close(pipes[i][1]), "closing pipes")
		}
	}

	return 0;
}
```
Por último, el padre, sale del for, cierra todos los pipes (no necesita comunicarse con ninguno de sus hijos) y sale de la función.