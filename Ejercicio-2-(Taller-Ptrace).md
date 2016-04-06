#Enunciado
Se pide un programa justiciero en C que ejecute el comando pasado por parámetro, no permitiéndole
a este enviar una signal a otro proceso mediante kill. En caso que el comando especificado intente enviar la
signal, se debe abortar su ejecución y mostrar el mensaje: _“Se ha hecho justicia!”_. Por ejemplo:
```bash
$ ./justiciero kill -9 28988
Se ha hecho justicia!
```
#Solución
El ejercicio esta pensado para que entendamos como funcióna `ptrace`, una función provista por linux que permite a un proceso observar y controlar la ejecución de otro. El prototipo de la función es el siguiente: 
```c
     long ptrace(enum __ptrace_request request, pid_t pid,
                   void *addr, void *data);
```
Para entenderlo bien , lean el `man 2` porque dependiendo del `request` (que puede ser algun valor de la lista interminable de constantes descriptas en el `man`) varia el comportamiento de la función. Aca solamente voy a explicar como funciona cuando se le pasa los request que usamos en el programa.

##Código

A COMPLETAR

##Archivo de resolución
[justiciero.c](https://github.com/Gian150/talleres-so/blob/master/taller-ptrace/justiciero.c)

###Compilación
```shell
$ g++ justiciero.c -o justiciero
```