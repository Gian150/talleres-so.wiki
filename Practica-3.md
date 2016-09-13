#Sincronización entre procesos
Cuando uno o más procesos comparten una porción de memoria, se puede generar lo que se llama **race condition**. Esto se da cuando dos o más procesos intentan modificar la misma porción de memoria simultáneamente y los datos resultantes terminan siendo corruptos o dependendiendo como hayan sido ejecutadas las instrucciones que modifican dicha memoria. Para evitar este problema se debe encontrar alguna forma de sincronizar los procesos.

##Sección crítica
Una de las formas encontradas para resolver el problema de  _race condition_ es el uso de secciones de código crítica, en estas, el proceso que está realizando modificaciones en variables compartidas bloquea el acceso a otros procesos hasta que termine con su trabajo. La implementación de una sección crítica debe asegurar las siguientes condiciones:

* **Mutual exclusion**: No hay dos procesos que puedan estar ejecutando su sección crítica al mismo tiempo
* **Progreso**: Si no hay ningún proceso ejecutando una sección crítica y un proceso pide permiso para ejecutar la suya, entonces se le debe garantizar el permiso.
* **Espera acotada**: Existe una cota o límite sobre el número de veces que otros procesos tienen permitido acceder a la sección crítica desde que el proceso haya hecho un request para entrar su propia sección crítica.

###Mutex
Una de las herramientas más básica para implementar una sección crítica es el **mutex**. Un mutex es una estructura que contiene una variable booleana `reg` que indica si el proceso que lo llama tiene permiso o no para acceder a su porción de código crítico y dos funciones `lock()` y `unlock()` que sirven para bloquear y desbloquear el acceso a otros procesos a sus respectivas secciones críticas.

Cuando un proceso necesita entrar en su sección crítica, llama a `lock()`. Esta función chequea si el mutex está habilitado (`reg == 1`). Si es así, el mutex se deshabilita (`reg = 0`) y el proceso procede a ejecutar su sección crítica. Si el mutex estaba deshabilitado, entonces el proceso permanece en busy waiting hasta que el mutex es habilitado.

Cuando el proceso que deshabilitó el mutex, termina de ejecutar su sección crítica, llama a `unlock()` para habilitar el mutex y dejar el camino libre a otros procesos.

Hay que tener en cuenta que las operaciones realizadas por el mutex deben ser atómicas, es decir, no deben poder ser interrumpidas por ningún otro proceso. Para lograr esto, en los computadores actuales, son implementados mediante hardware.

A continuación se muestra un pseudocódigo de su implementación:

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

El proceso bloqueado permanece en este estado hasta que uno de los procesos que haya estado usando el recurso llame a `signal()` indicando que libera dicho recurso. En este momento, el proceso que más haya estado en espera pasa a estado _ready_ y, cuando el scheduler lo seleccione, se volverá a ejecutar.


###Ejercicio de ejemplo

El ejercicio es el cuarto del recuperatorio del primer cuatrimestre del 2016:

####Consigna
AlmuerSo es un nuevo sistema de simulación de feedlots. Un feedlot es un lugar de alimentación intensivo de animales. El sistema estará compuesto por los procesos **Vaca**() (que hay múltiples), un proceso **Feedlot**(_int capacidad_) y un proceso **Reloj**() que maneja tiempos de alimentación.

Las vacas van llegando al feedlot y esperan a que se abra la puerta, ejecutando el feedlot la función ``abretePorfa()``. Al abrirse, y luego de ejecutar la operación ``tragarSaliva()``, irán ingresando de a una y en orden de llegada. Tener en cuenta no pasar de la capacidad del feedlot. Las vacas que quedan afuera, quedarán en el limbo de las vacas salvajes. Luego las vacas ejecutan la operación ``int greenMile()`` que les devuelve (automágicamente) un número de _0_ a _N-1_, que indica a qué lugar del comedero les corresponde ir.

Una vez que todas las vacas lleguen a su puesto correspondiente (cada una puede tardar un tiempo arbitrario), el reloj ejecutará la función ``aComerrr()``, luego de la cual el feedlot comenzará a alimentar las vacas.

En una ronda de alimentación, el feedlot le irá dando a cada vaca comida, según el número _0_ a _N-1_ asignado. Cada una luego comerá mediante la función bloqueante ``engorde()``. Al terminar de comer, el feedlot le pasará comida a la vaca siguiente.

El reloj llamará a una función ``soyDios()`` que si devuelve _false_, le indicará que debe generar una nueva ronda de alimentación (ejecutará nuevamente ``aComerrr()``), pero si se devuelve _true_, liberará la famosa agua fatal mediante la función ``tomateEsta()``.

Las vacas beberán dicha agua (mediante la función de ``beber()``) en cualquier orden, incluso hacerlo todas al mismo tiempo. Cuando terminan de beber quedarán listas para el asado.

Al quedar todas listas, el feedlot llamará al equipo de limpieza mediante la función ``limpieza()`` y en unos meses las tendremos en nuestro asado.

###Solución
La idea es crear un proceso Vaca, un proceso Feedlot y un proceso Reloj de tal manera que, cuando sean ejecutados, se cumpla la secuencia de pasos indicada por el enunciado. 

Es común, en estos ejercicios, declarar varias variables globales a las que tendrán acceso todos los procesos en ejecución y además exagerar en la cantidad de mutexes y semáforos usados debido a la cantidad desmesurada de condiciones que ponen en las consignas.

#### Variables globales
Las variables globales son los mutexes, semáforos y contadores, variables booleanas, etc. necesarios para la correcta sincronización de los procesos. 

Para cada variable que no sea un mutex ni un semáforo, debemos asegurar que su lectura/escritura se realiza sin problemas. Por esto, entre los mutexes vamos a encontrar algunos que están dedicados pura y exclusivamente a que solo un proceso pueda realizar alguna de estas dos acciones. Estos mutex tendrán nombres de la forma *nombreDeVariable_mutex*

Las variables globales usadas son:

* ``Cola<Mutex> vacas_esperando`` y ``Mutex vacas_esperando_mutex = Mutex(1)``:
   
    > Esta cola se va usar para guardar cuales son los proceso vacas que van llegando al feedlot cuando las puertas todavía no fueron abiertas. La idea es que cada mutex va a ser pusheado por una vaca que, luego de realizar esta operación, realiza un ``wait()`` sobre el mismo. Cuando el feedlot abra sus puertas, tendrá que popear cada mutex, mientras tenga capacidad, y hacerles un ``signal()`` para despertar a las vacas que están esperando. El mutex ``vacas_esperando_mutex`` es inicializado en uno para permitir el acceso a la primer vaca que llegue.

* ``Mutex la_vaca_entro = Mutex(0)``

    > Este mutex servirá para controlar que las vacas entres al feedlot de a una.

* ``Mutex entraron_todas = Mutex(0)``

    > Este mutex se usará para controlar que el reloj espere a que entren todas las vacas para comenzar a funcionar.

* ``int cantidad_vacas = 0`` y ``Mutex cantidad_vacas_mutex = Mutex(1)``:

    > Indica la cantidad de vacas dentro del feedlot, el mutex comienza en 1 para permitir el ingreso al primer proceso que quiera modificarla.

* ``Semaphore estoy_lista = Semaphore(0)``:

    > Este semáforo será usado por las vacas para indicar que están listas para ser alimentadas. 

* ``Mutex vacas_adentro[]`` y ``Semaphore esta_definido = Semaphore(0)``:
    
    > Es un arrays de mutex, uno por cada vaca que haya entrado al feedlot, el mutex está inicializado en cero para que nadie pueda modificar el array. Los únicos procesos que va a usar este array son Vaca y Feedlot, el mutex los vamos a usar sobre la variable booleana para indicar que el array está definido y puede ser usado sin problemas.


* ``bool hay_comida = true`` y ``Mutex hay_comida_mutex = Mutex(0)``:

    > Para indicar a las vacas si deben comer o tomar. La primera vez siempre hay comida

* ``Mutex estoy_llena = Mutex(0)``:

    > Mutex usado para que una vaca indique al feedlock cuando está llena.

* ``Mutex estan_todas_listas = Mutex(0)``:

    > Para hacer esperar al feedlock hasta que todas las vacas estan listas para comer.

* ``Mutex termino_ronda = Mutex(0)``:

    > Para hacer que el reloj espera a que todas las vacas terminen de comer para decidir que hacer en la siguiente ronda.

* ``Semaphore ya_mori = Semaphore(0)``:

    > Una vaca va a mandar un signal a este semaforo antes de morir.

####Proceso Vaca

```c
Vaca(){

    // La vaca llega al feedlot y espera a que se abra la puerta.
    Mutex yo = Mutex(0);          // La vaca crea un mutex
    vaca_esperando_mutex.wait();  // Pide permiso para modificar la cola vacas_esperando
    vacas_esperando.push(yo);     // Pushea su mutex.
    vaca_esperando_mutex.signal(); // Avisa que terminó de usar la cola
    yo.wait()                     // Se suspende hasta que le digan que puede entrar en el feedlot   

    // La vaca traga saliva y entra al feedlot
    tragarSaliva();
    la_vaca_entro.signal();   // Aviso que la vaca terminó de entrar

    //Veo donde me toca ir y cuando llego aviso que estoy lista
    int i = greenMile();
    estoy_Lista.signal();

    esta_definido.wait();
    
    while(true){
      vacas_adentro[i].wait();   // Espero que sea mi turno para comer
      hay_comida_mutex.wait();
      bool b = hay_comida;
      hay_comida_mutex.signal(); 

      if(b) {   // Si hay comido engordo e indico que estoy llena
         engordar();
         estoy_llena.signal();
      } else {  // Si hay agua bebo y salgo del while, debo morir.
         beber();
         break; 
      }
    }
    
   ya_mori.signale();    
}
```

####Proceso Feedlot
```c
Feedlot(int capacidad){
    int cant = 0;
    abretePorfa();        // Una vez iniciado el feedlot, el mismo abre sus puertas

    // Ahora tenemos que setear capacidad vacas. Notar que bloqueo y desbloqueo el uso de la
    // cola en cada iteración. Esto es porque es posible que mientras yo esté dejando entrar una vaca, haya otras que
    // recién estén llegando.
    
    while(cant < capacidad){
        cant++;                      // Aumento el contador de vacas
        vacas_esperando_mutex.wait();         // Pido permiso para usar la cola
        if(vacas_esperando.empty()) break;    // No hay más vacas a las que dejar entrar por lo que sigo con el plan
        else {
            vacas_esperando.push().signal()   // Despierto a la primer vaca de la cola.
        }
        vacas_esperado_mutex.signal();        // Aviso que dejé de usar la cola
        la_vaca_entro.wait();                 // Espera a que la vaca entre para poder dejar entrar a otra vaca
    }
    entraron_todas.signal();                  // Le decimos al reloj que la variable cantidad_vacas ya está definida.
    cantidad_vacas_mutex.wait();    
    cantidad_vacas = cant;
    cantidad_vacas_mutex.signal();            // Habilito la variable cantidad_vacas para ser usada.
    vacas_adentro = cantidad_vacas*Mutex(0);       // Creo un array de cantidad_vacas mutexes inicializados en 0.
    estoy_definido.signal(cantidad_vacas);    // Esto es equivalente a mandar cantidad_vacas señales a un semáforo.

    estan_todas_listas.wait();   // Espero que todas las vacas estén listas.

    while(true){
        hay_comida_mutex.wait();
        bool b = hay_comida;
        hay_comida_mutex.signal();

        if(b) {  // Si hay comida, las alimento de a una. Y luego indico que terminé de alimentarlas a todas.
            for(int i = 0; i < cant; i++){
                vacas_adentro[i].signal();
                estoy_llena.wait();
            }
            termino_ronda.singal();
        } else {
            break;
        }
    }

    // Si no hay comida, entonces salgo del break y espero a que todas mueran para llamar a la limpieza.
    int vacas_muertas = 0;
    while(vacas_muertas < cant){
        ya_mori.wait();
        vacas_muertas++;
    }
    limpieza();
}
```
####Proceso Reloj
```c
Reloj(){
    entratron_todas.wait();  // Espero a que todas las vacas entren para que cantidad_vacas esté bien definida.

    int counter = 0;
    // Inicializo la variable limite usando el valor de cantidad_vacas
    cantidad_vacas_mutex.wait();
    int limite = cantidad_vacas;
    cantidad_vacas_mutex.signal();

    // Espero a que estén todas listas.
    while(counter < limite){
        estoy_lista.wait();
        counter++;
    }

    do{
        //Las mando a comer
        aComerrr();
        estan_todas_listas.signal();

    }
```
