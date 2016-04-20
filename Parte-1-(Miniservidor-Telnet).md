#Comunicación en sistemas cliente-servidor
##Sockets
Un **socket** está definido como uno de los extremos de la comunicación entre un par de procesos. Cada socket es identificado por una dirección de IP concatenada al número de un puerto. 

El servidor está constantmente escuchando un puerto especifico (que depende del servicio que se haya implementado: telnet, ftp, http) a la espera de request por parte de cualquier proceso cliente.

Cuando un proceso cliente inicia un request al server, la computadora en la que esta corriendo, asigna un puerto atraves del cuál se comunicará con el servidor. Como todas las conexión deben ser únicas, a cada proceso cliente se le asigna un puerto distinto.

