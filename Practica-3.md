#Sincronización entre procesos
Cuando uno o más procesos comparten una porción de memoria, se puede generar lo que se llama **race condition**. Esto se da cuando dos o más procesos intentan modificar la misma porción de memoria simultáneamente y los datos resultantes terminan siendo corruptos o dependendiendo como hayan sido ejecutadas las instrucciones que modifican dicha memoria. Para evitar este problema se debe encontrar alguna forma de sincronizar los procesos.

##Sección crítica
Una de las formas encontradas para resolver el problema de  _race condition_ es el uso de secciones de código crítica, en estas, el proceso que esta realizando modificaciones en variables compartidas bloquea el acceso a otros procesos hasta que termine con su trabajo. La implementación de una sección crítica debe asegurar las siguientes condiciones:

* **Mutual exclusion**: No hay dos procesos que puedan estar ejecutando su sección crítica al mismo tiempo
* **Progreso**: Si no hay ningún proceso ejecutando una sección crítica y un proceso pide permiso para ejecutar la suya, entonces se le debe garantizar el permiso.
* **Espera acotada**: Existe una cota o límite sobre el número de veces que otros procesos tienen permitido acceder a la sección crítica desde que el proceso haya hecho un request para entrar su propia sección crítica.

###Mutex
Una de las herramientas más básica para implementar una sección crítica es el **mutex**. Un mutex es una estructura que contiene una variable booleana `reg` que indica si el proceso que lo llama tiene permiso o no para acceder a su porción de código crítico y dos funciones `lock()` y `unlock()` que sirven para bloquear y desbloquear el acceso a otros procesos a sus respectivas secciones críticas.

Cuando un proceso necesita entrar en su sección crítica, llama a `lock()`. Está función checkea si el mutex esta habilitado (`reg == 1`). Si es así, el mutex se deshabilita (`reg = 0`) y el proceso procede a ejecutar su sección crítica. Si el mutex estaba deshabilitado, entonces el proceso permanece en busy waiting hasta que el mutex es habilitado.

Cuando el proceso que deshabilitó el mutex, termina de ejecutar su sección crítica, llama a `unlock()` para habilitar el mutex y dejar el camino libre a otros procesos.

Hay que tener en cuenta que las operaciones realizadas por el mutex deben ser atómicas, es decir, no deben poder ser interrumpidas por ningún otro proceso. Para lograr esto, en los computadores actuales, son implementados mediante hardware.

A continuación se muestra un pseudocógido de su implementación:

```cpp
bool b;

void lock(){
   while(!b) {};
   b = false;
}

void unlock(){
   b = true;
}
```

Cuando un proceso desea entrar a su sección crítica:

```cpp
// Código código código
mutex.lock();
// Sección crítica
mutex.unlock();
// Código código código
```

### Semáforos
Un semáforo es una estructura con una variable entera y una lista de procesos que es accedida a través de operaciones atómicas: `wait()` y `signal()`.

Por lo general, se utilizan los semáforos cuando existen varias instancias de un mismo tipo de recurso, por lo que varios procesos podrían acceder al mismo simultáneamente. Para esto, se suele inicializar, el semáforo, con la cantidad de instancias disponibles. 

Cuando un proceso llama a `wait()` y la variable es positiva, se le permite el acceso al recurso. En cambio, si la variable es cero o es negativa, el proceso se agrega a la lista de espera y se bloquea (pasa a estado _blocked_). El control es pasado al scheduler, que selecciona un nuevo proceso a ejecutar.

El proceso bloqueado permanece en este estado hasta que uno de los procesos que haya estado usando el recurso llame a `signal()` indicando que libera dicho recurso. En este momento, el proceso que mas haya estado en espera pasa a estado _ready_ y, cuando el scheduler lo seleccione, se volverá a ejecutar.
