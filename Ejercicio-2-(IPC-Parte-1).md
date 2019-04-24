# Enunciado
Modificar el servidor de la parte 1 para que tenga las siguientes caracterı́sticas:
* Recibe mensajes TCP. Puerto 5555. Longitud máxima 1024.
* Ejecuta el comando recibido.
* El output de dicho comando se envı́a de vuelta al cliente. Tanto stdout como stderr.

Modificar el cliente de la parte 1 para que se conecte al nuevo servidor y tenga las siguientes caracterı́sticas:
* Debe recibir como parámetro la IP del servidor.
* Debe mostrar el output de cada comando ejecutado en el servidor.
* Envı́a mensajes hasta que alguno es “chau” y termina.

# Solución
Tanto como para el servidor, como para el cliente solo se muestran las diferencias que tienen con respecto a su versión con mensajes UDP. Para el codigo completo ver los archivos [mt_server2.c](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-2/mt_server2.c) y [mt_client2.c](https://github.com/Gian150/talleres-so/blob/master/taller-ipc/ejercicios/mini-telnet-2/mt_client2.c)

Lo primero que se debe entender es la diferencia entre los protocolos UDP y TCP.

Un conexión TCP garantiza que el destinatario reciba de manera correcta los paquetes datos. Si, durante el envio, se perdieron o corrompieron datos, los paquetes son reenviados para asegurar que el destinatario reciba los paquetes completos y en el mismo orden en que fueron enviados.

En ciertas aplicaciones la correctitud o completitud de los datos no es tan importante y los checkeos realizados por la conexión TCP no son necesarios, entonces se usa el protocolo UDP, en este protocolo los paquetes de datos son mandados al destinatario pero no se asegura que el destinatario los reciba. Si al recibirlos (si es que los recibe), faltan datos o estan corrompidos, no hay forma de recuperar dicha información. Además, el orden en el que los paquetes son recividos, no necesariamente son el mismo orden en el que fueron enviados.

En esta [página](http://www.cyberciti.biz/faq/key-differences-between-tcp-and-udp-protocols/) hay una tabla muy buena que explica con mas detalles las diferencias entre ambos protocolos. 

## Modificaciones al servidor
```c
int main(int argc, char* argv[]) {
	int                 sock, remote_sock, remote_sock_size;
	struct sockaddr_in  local, remote;
	char                buf[MAX_MSG_LENGTH];
```
Empecemos por el servidor, la primer diferencia entre ambos servidores, es que el servidor TCP necesita saber el file descriptor y las caracteristicas del socket del cliente, por lo que se agregan dos nuevas variables ```remote_socket``` y ```remote``` para representar a cada una estos atributos, además del ```remote_socket_size``` que, una vez mas, solo tiene sentido cuando la estructura usada para describir los sockets no son las predefinidas.

```c
 sock = socket(AF_INET, SOCK_STREAM, 0);
```
El socket del servidor se crea exactamente igual salvo que en este la funcion ```socket``` es llamada con el parámetro ```SOCK_STREAM``` en ves ```SOCK_DGRAM```

La inicialización de la estructura ```sockaddr_in``` para el socket del servidor es exactamente igual que en el servidor UDP. Una vez inicializada la estructura se deben limitar las conexiones simultaneas que puede llegar a tener el mismo, para esto llamamos a la función ```listen(int sockfd, int backlog)``` que limita a ```backlog``` dicha cantidad.
```c
	...
	inicialización de sockaddr_in
	...

	if(listen(sock, 5) == -1){
		perror("escuchando");
		exit(1);
	}
```

Una vez que el socket local esta completo, se debe realizar una conexión con algún cliente, para esto se llama a la función ```accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen)``` que bloquea el servidor hasta que llegue el primer request de conexión. Esta función, además, guarda en ```addr``` la información sobre el socket que pidió la conexión.
```c
	remote_sock_size = sizeof(remote);
	if ((remote_sock = accept(sock, (struct sockaddr*) &remote, (socklen_t*) &remote_sock_size)) == -1) {
		perror("aceptando la conexión entrante");
		exit(1);
	}
```


La conexión servidor-cliente ya está establecida, solo queda por especificar la lógica del servidor. Dicha lógica es la misma que la del servidor anterior con la diferencia de que el stdout y stderr del mismo tienen que ser enviados al cliente. Para lograr esto, linux nos provee de la función ```dup2(int newfd, oldfd)``` que indica al sistema que todos los cambios que se hagan en ```oldfd``` deben ser reflejados en ```newfd```. En linux, además, el stdout se representa con el numero 1 y el stderr con el numero 2.

```c

	dup2(remote_sock, 1); //Redirigiendo stdout
	dup2(remote_sock, 2); //Redirigiendo stderr

	...
	Lógica del server
	...

```

Después de esto, se realiza la lógica que se hacia antes sin ninguna otra modificación. Y por último, cuando el servidor desea terminar la conexión se debe ocupar de cerrar tanto su socket como el del cliente.
```c

	close(remote_sock);
	close(sock);

	return 0;
}
```

## Modificaciones al cliente

En el cliente, la creación de su file descriptor permanece igual, sin embargo, la conexión se realiza a traves de una ip que es pasada por parametro. Veamos como se resuelve esto:

```c 
	if(argc != 2) {
		printf("\n Usage: %s 127.0.0.1\n",argv[0]);
		exit(1);
	} 

	char* the_ip = argv[1];

	...
	Creacion un socket de tipo UNIX con SOCK_STREAM
	...

	remote.sin_family = AF_INET;
	remote.sin_port = htons(PORT);

	if(inet_aton(the_ip, &remote.sin_addr) < 0){
		perror("inet aton error");
		exit(1);
	}

	if (connect(socket_fd, (struct sockaddr *)&remote, sizeof(remote)) == -1) {
		perror("conectandose");
		exit(1);
	}
```
Los attributos ```sin_family``` y ```sin_port``` permanecen igual, pero como recibimos el número de ip por parametro en un string, debemos tranformar dicho parametro a algo que sea entendible por el servidor, para eso usamos la función ```inet_aton(const char *cp, struct in_addr* inp)``` que transfomra y guarda la dirección ip en la estructura que se pasa por parametro. Luego, la conexión se realiza con ```connect``` de la mimsa manera que antes.

```c

	/* Establecer la dirección a la cual conectarse para escuchar. */
	while(printf("> "), fgets(buf, MAX_MSG_LENGTH, stdin), !feof(stdin)) {
		if (send(socket_fd, buf, strlen(buf), 0) == -1) {
			perror("enviando");
			exit(1);
		}

		if(!strncmp(buf, END_STRING, MAX_MSG_LENGTH)) {
			break;
		} else {
			memset(buf, 0, MAX_MSG_LENGTH);
			read(socket_fd, buf, MAX_MSG_LENGTH);
			printf("Recibido: %s\n", buf);
		}
	}

```
En la lógica del cliente, se debe agregar la parte en la que se imprime la salida de los comandos que se reciben desde el servidor, para esto limpiamos el buffer ```buf``` con memset y esperamos el mensaje con la función ```read```. Luego imprimos el mensaje. El ciclo mostrado arriba se repite hasta que el cliente reciba el comando "chau\n" y luego se cierra el socket usado para que el cliente termine correctamente.