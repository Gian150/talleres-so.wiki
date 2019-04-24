# Enunciado
Se tiene el servidor de mini-telnet provisto por la cátedra con las siguientes caracterı́sticas:
* Recibe mensajes UDP. Puerto 5555. Longitud máxima 1024.
* Ejecuta el comando recibido.
* El output de dicho comando no se envı́a de vuelta al cliente.

Implementar el cliente de mini-telnet de forma tal que:
* Debe recibir como parámetro la IP del servidor.
* Envı́a mensajes hasta que alguno es “chau” y termina

# Solución
```cpp
int main(int argc, char* argv[]) {
    int                 socket_fd;
    struct sockaddr_in  remote;
    char                buf[MAX_MSG_LENGTH];
```
La solución es bastante básica, vayamos por partes: el cliente es una función main en la que se declaran las variables ```socket_fd``` (un descriptor de sockets), ```remote``` (que va indicar el tipo de socket al que debe conectarse el cliente) y ```buf``` (un string que va a se usado para almacenar temporalmente la informacion que se recibe/envia)

```cpp
    if ((socket_fd = socket(AF_INET, SOCK_DGRAM, 0)) == -1) {
        perror("creando socket");
        exit(1);
    }
```
Se usa la función ```socket(int domain, int type, int protocol);``` para crear un socket de tipo ```AF_INET``` y mensajes de tipo ```SOCK_DGRAM``` (Lo que esto significa esta explicado en [Implementación básica de un servidor](https://github.com/Gian150/talleres-so/wiki/Parte-1-(Miniservidor-Telnet)#implementaci%C3%B3n-b%C3%A1sica-de-un-servidor))

```cpp
    remote.sin_family = AF_INET;
    remote.sin_addr.s_addr = INADDR_ANY;
    remote.sin_port = htons(PORT);

    if (connect(socket_fd, (struct sockaddr *)&remote, sizeof(remote)) == -1) {
        perror("conectandose");
        exit(1);
    }

```
Se establece el tipo de socket al que debe conectarse el cliente. En este caso, el socket del servidor [mt_server.c](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-1/mt_server.c) es del tipo ```AF_INET``` y ```INADDR_ANY``` es tomado como la dirección de IP local. Además, se especifica que el cliente va a usar el puerto ```PORT``` para comunicarse con el serivor (esta variable está definida en [mt.h](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-1/mt.h)).Por último, se pide una conexión al servidor usando la funcion ```connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen)``` que pide el socket que va a ser usado por el cliente para comunicarse (```socketfd```), el tipo y dirección del socket al que va a conectare (```addr```) y el tamaño de la estructura usada para especificar el segundo parámetro (```addrlen```). El último parámetro tiene real importancia cuando se usa una estructura ad-hoc para la implementación del server/cliente, aquí no tiene mucho sentido porque se usan las estructuras básicas predefinidas por linux.

```cpp
    while(printf("> "), fgets(buf, MAX_MSG_LENGTH, stdin), !feof(stdin)) {
        if (send(socket_fd, buf, strlen(buf), 0) == -1) {
            perror("enviando");
            exit(1);
        }

        if(!strcmp(buf, END_STRING)) break;
    }
```
Una vez realizada la conexión con el servidor, el cliente entra en un loop a la espera de un comando para ejecutar. Una vez recibido el comando, este es enviado al servidor y el cliente vuelve a esperar por otro comando. Esta iteración se repite hasta que el comando recibido es "chau\n", en cuyo caso el servidor termina. Recordad que el cliente no ejecuta el comando, solo lo envia al servidor para que este lo ejecute y el servidor no devuelve ningun tipo de repuesta.

```cpp
 close(socket_fd);
 return 0;
}
```
Por último se cierra el socket que fue usado y se sale de la función.

