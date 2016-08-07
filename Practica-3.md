#Sincronización entre procesos
Cuando uno o más procesos comparten una porción de memoria, se puede generar lo que se llama **race condition**. Esto se da cuando dos o mas procesos intentan modificar la misma porción de memoria simultaneamente y los datos resultantes dependen del orden en que se hayan ejecutado las instrucciones que modifican dicha memoria. Para evitar este problema se debe encontrar alguna forma de sincronizar los procesos.

##Sección crítica
Una de las formas encontradas para resolver el problema de  _race condition_ es el uso de secciones de código crítica, en estas, el proceso que esta relizando modificaciones en variables compartidas bloquea el acceso a otros procesos hasta que termine con su trabajo. La implementación de una sección crítica debe asegurar las siguientes condiciones:

* **Mutual exclusion**: No hay dos procesos que puedan estar ejecutando su sección crítica al mismo tiempo
* **Progreso**: Si no hay ningún proceso ejecutando una sección crítica y un proceso pide permiso para ejecutar la suya, entonces se le debe garantizar el permiso.
* **