# Comunicación en sistemas cliente-servidor
## Sockets
Un **socket** está definido como uno de los extremos de la comunicación entre un par de procesos. Cada socket es identificado por una dirección de IP concatenada al número de un puerto. 

El servidor está constantmente escuchando un puerto especifico (que depende del servicio que se haya implementado: telnet, ftp, http) a la espera de request por parte de cualquier proceso cliente.

Cuando un proceso cliente inicia un request al server, la computadora en la que esta corriendo, asigna un puerto atraves del cuál se comunicará con el servidor. Como todas las conexión deben ser únicas, a cada proceso cliente se le asigna un puerto distinto.

## Implementación básica de un servidor
Acá explico el código del servidor proporicionado por la catedra para realizar la primer parte del taller. El archivo usado es [mt_server.c](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-1/mt_server.c)

```cpp
#include "mt.h"

int main(int argc, char* argv[]) {
    int                 sock;
    struct sockaddr_in  name;
    char                buf[MAX_MSG_LENGTH];
```
Las declaraciones de las variables por el momento no nos interesan demasiado, el uso de cada una de ellas lo iré explicando a medida que las vaya usando el servidor. La unica que se destaca es `name` que es del tipo `sockaddr_in`.

`sockaddr_in` es una estructura que contiene las propiedades del socket que va a usar el servidor.

```cpp
    sock = socket(AF_INET, SOCK_DGRAM, 0);
    if (sock < 0) {
        perror("abriendo socket");
        exit(1);
    }
```
La función `socket(int domain, int type, int protocol)` crea el extremo de comuncación del server y devuelve un descriptor. El primer parámetro, `domain`, indica el dominio de la comunicación (Si es local, por ipv4, ipv6, etc). `type` indica la forma en que deben ser recibidos y enviados los mensajes y el último parámetro es el protocolo que va a ser usado por el socket.

En este caso creamos un socket que va a servir para la comunicación a través del protocolo de internet IPv4 (`AF_INET`) y los mensajes van a ser de tipo `SOCK_DGRAM` (datagram socket) lo que permite el envio y la recepción de mensajes sin ser necesario ningún intercambio de información extra, como por ejemplo, el estado del servidor/cliente al recibir/enviar el mensaje, si el mensaje llego a destino, etc. Y, por último, se setea el protocolo en cero (se usa el protocolo por default que linux tiene asignado a este tipo de sockets (UDP)).

```cpp

    name.sin_family = AF_INET;
    name.sin_addr.s_addr = INADDR_ANY;
    name.sin_port = htons(PORT);

```
Una vez creado el socket, se inicializan los valores del descriptor de tal manera que sea consistente con el socket creado. Se setea el `name.sin_family` en `AF_INET`. `addr.s_addr` se setea en `INADDR_ANY`, esto indica que cualquier dirección ip puede mandar mensajes al servidor. `sin_port` se setea a `htons(PORT)`, `PORT` es una constante definida en [mt.h](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-1/mt.h) y `htons(int)` es una función que dado un entero guardado en memoria (little o big-endian dependiendo el sistema/arquitectura, etc) del host lo guarda  (little o big-endian) de tal manera que sea compatible con la forma en la que se representan los números en el servidor. (Esta parte es mas o menos lo que dice acá: [Network Byte Order](http://www.tutorialspoint.com/unix_sockets/network_byte_orders.htm))

```cpp
    if (bind(sock, (void*) &name, sizeof(name))) {
        perror("binding datagram socket");
        exit(1);
    }
```
Ahora que tenemos el file descriptor del socket creado y su descripción inicializada, necesitamos linkearlos para que el socket entre en efectivo funcionamiento. Para lograr esto se llama a la función `bind` a la que le pasamos como parámetros el file descriptor del socket, la estructura name y el tamaño de dicha estructura.

```cpp
    for (;;) {
        memset(buf, 0, MAX_MSG_LENGTH);
        read(sock, buf, MAX_MSG_LENGTH);
        if (strncmp(buf, END_STRING, MAX_MSG_LENGTH) == 0)
            break;
        printf("Comando: %s", buf);
        system(buf);
    }
```

Y por último ponemos en funcionamiento el server indicando su comportamiento cada vez que reciba un mensaje.
Vemos que lo primero que se hace es setear en `0` todos los caracteres del array de caracteres `buf` con la función `memset()`. Luego se llama a la función `read(int fd, void* buf, size_t count)` para leer `count` bytes de los mensajes enviados a `fd` y guardarlos en el buffer de memoria `buf`.

Una vez recibido el mensaje, el servidor lo compara con el string `END_STRING` definido en [mt.h](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-1/mt.h) y sale del ciclo infinito si son iguales, sino imprime en pantalla el mensaje recibido (que se espera que sea un comando de la shell de linux), lo ejecuta y vuelve a comenzar el ciclo.

```cpp
    close(sock);

    return 0;
}
```
Una vez que el ciclo fue terminado, el server se encarga de cerrar el socket y termina.	

## Enunciado

* [Ejercicio 1](https://github.com/Gian150/talleres-so/wiki/Ejercicio-1-(IPC-Parte-1))
* [Ejercicio 2](https://github.com/Gian150/talleres-so/wiki/Ejercicio-2-(IPC-Parte-1))