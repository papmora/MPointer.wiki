# Lista de features:

* Crear clase MPointer para generar MPointers:

-Utilizada por: Usuario.

-Frecuencia: Siempre usada.

-Criticalidad: Alta.

* Reservar memoria para MPointer y su dato:

-Utilizada por: Usuario.

-Frecuencia:Siempre usada.

-Criticalidad: Alta.

* Sobrecarga de operador para obtener dato del MPointer:

-Utilizada por: Usuario

-Frecuencia: Siempre usada.

-Criticalidad: Alta.

* Sobrecargar operador para almacenar dato:

-Utilizada por: Sistema.

-Frecuencia:Siempre usada.

-Criticalidad:Alta

* Sobrecarga de operador de igualdad:

-Utilizada por: Sistema.

-Frecuencia: Poco usada.

-Criticalidad: Media

* Crear MPointerGC para ejecutar en conjunto con MPointer:

-Utilizada por: Sistema.

-Frecuencia: Siempre

-Criticalidad:Media.

* Almacenar las direcciones de memoria de los MPointers:

-Utilizada por: Sistema.

-Frecuencia: Siempre.

-Criticalidad: Media.

* Crear algoritmos de ordenamiento para probar funcionalidad:

-Utilizada por: Usuario.

-Frecuencia: Poco usada.

-Criticalidad: Baja.

* Generar ID para cada MPointer:

-Utilizada por: Usuario.

-Frecuencia: Poco usada.

-Criticalidad: Baja.

* Reservar la cantidad de bytes del servidor:

-Utilizada por: Server.

-Frecuencia: Siempre.

-Criticalidad:Alta.

* Almacenar memoria en el servidor:

-Utilizada por: Server.

-Frecuencia:Siempre.

-Criticalidad: Alta.

***

# Lista de historias de usuario:

* Yo como programador quiero instanciar MPointers y asignarles un tipo de dato.
* Yo como programador quiero almacenar un dato del tipo especificado en el espacio previamente reservado.
* Yo como programador quiero obtener el valor guardado como dato en el MPointer.
* Yo como programador quiero tener operadores sobrecargados para manejar mis MPointers de mejor manera.
* Yo como programador quiero realizar diferentes igualdades con mis MPointers.
* Yo como usuario quiero tener un destructor que libere memoria del MPointer.
* Yo como programador quiero tener un conteo de referencias de cada instancia de MPointer.
* Yo como programador quiero guardar el puntero y el ID del MPointer dentro del MPointerGC.
* Yo como programador quiero guardar la dirección de memoria de mis MPointers en una lista de la clase MPointerGC.
* Yo como programador quiero que MPointerGC le asigne un ID autogenerado a MPointer.
* Yo como usuario quiero probar la funcionalidad de MPointer.
* Yo como programador quiero que el servidor utilice un mapa de memoria para encontrar un espacio en el heap.
* Yo como usuario quiero que el servidor pase la cantidad de bytes que debe reservar.


***
# Plan de iteraciones:
![](https://github.com/papmora/MPointer/blob/master/WhatsApp%20Image%202018-09-28%20at%2023.39.36.jpeg)




***

# Descomposición de cada user story en tareas.

* Como programador quiero instanciar MPointers y asignarles un tipo de dato.

Tareas:

Reservar memoria para el MPointer.

Reservar memoria para el tipo entero.

* Como programador quiero almacenar un dato en el Pointer creado.

Tareas:

Asignar el valor específico en el espacio de memoria según el tipo de dato.

* Como programador deseo obtener el valor guardado en mi dato en el MPointer.

Tareas:

Verificar el operador (&).

Obtener el tipo de dato almacenado en memoria.

* Como programador quiero realizar diferentes igualdades con mis MPointers.

Tareas:

Verificar el tipo de operando (=)

* Como programador, quiero almacenar el valor de un MPointer.

Tareas:

Reservar memoria.

Guardar valores tipo int.

* Como programador quiero tener operadores sobrecargados para manejar mis MPointers de mejor manera.

Tareas:

Sobrecargar operadores especificados

* Como programador quiero copiar el puntero y el id del MPointer dentro del MPointerCG.

Tareas:

Crear lista enlazada.

Copiar el puntero en la lista enlazada.

copiar el id dentro del MPointerGC.

* Como usuario quiero tener un destructor que libere memoria del MPointer guardado internamente.

Tareas:

Crear destructor.

Liberar memoria.

*  Como programador quiero guardar la dirección de memoria de la instancia de MPointer dentro de la clase MPointerGC.

Tareas:

Guardar la dirección de memoria dentro de MPointerGC.

* Como programador quiero que MPointerGC le asigne un id autogenerado a MPointer.

Tareas:

Asignar ID a los MPointers.

* Como usuario quiero probar la funcionalidad de Pointer.

Tareas:

Implementar QuickSort.

Implementar BubbleSort.

Implementar Insertion Sort.

* Como usuario quiero que el server pase la cantidad de bytes que debe reservar.

Tareas:

Crear el server.

Configurar el server en pasar un parámetro.

* Como programador quiero que el servidor utilice un mapa de memoria para encontrar un espacio en el heap.

Tareas:

Implementar mapa de memoria.

Buscar espacios en el heap.

Crear nuevas entradas en el mapa de memoria.

# Asignación de tareas a cada miembro del equipo.

* Reservar la memoria para el MPointer.

Encargado: Pablo 

* Reservar la memoria para el tipo entero.

Encargado: Pablo

* Asignar el valor específico en el espacio de memoria según el tipo de dato.

Encargado: Pablo

* Verificar el tipo de operando (=).

Encargado: Pablo

* Verificar el operador (&).

Encargado: Pablo

* Obtener el tipo de dato almacenado en memoria.

Encargado: Pablo

* Copiar el puntero y el ID dentro del GC.

Encargado: David

* Almacenar el valor en el segundo MPointer.

Encargado: Pablo


* Crear una lista enlazada.

Encargado: David

* Copiar el puntero en la lista enlazada.

Encargado: David

* Copiar el id dentro del MPointerGC.

Encargado: David

* Crear destructor.

Encargado:Pablo

* Liberar memoria.

Encargado: Pablo

* Guardar la dirección de memoria dentro de MPointerGC.

Encargado: David

* Asignar ID a los MPointers.

Encargado: David

* Destruir referencias con el destructor de MPointer.

Encargado: Samuel

* Implementar QuickSort.

Encargado: David

* Implementar BubbleSort.

Encargado: David

* Implementar Insertion Sort.

Encargado: David

* Crear el server.

Encargado: Samuel

* Configurar el server en pasar un parámetro.

Encargado: Samuel

* Implementar mapa de memoria.

Encargado: Samuel

* Buscar espacios en el heap.

Encargado: Samuel

* Crear nuevas entradas en el mapa de memoria.

Encargado:Samuel

* Crear la clase singleton MPointer.

Encargado: Pablo


