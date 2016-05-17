#Enunciado
Se tiene el servidor de mini-telnet provisto por la cátedra con las siguientes caracterı́sticas:
* Recibe mensajes UDP. Puerto 5555. Longitud máxima 1024.
* Ejecuta el comando recibido.
* El output de dicho comando no se envı́a de vuelta al cliente.

Implementar el cliente de mini-telnet de forma tal que:
* Debe recibir como parámetro la IP del servidor.
* Envı́a mensajes hasta que alguno es “chau” y termina

#Solución
Como el enunciado es una mierda (como todo lo que tcatch hace, si, sin mayúsculas y mal escrito, se lo merece) voy a presentar una solución en la que en cada ciclo, el proceso pide, por consola, un comando a ejecutar, el proceso envia al servidor el comando y luego pide por otro comando. Cuando el comando ingresado es "chau" el proceso lo envia al servidor y termina.