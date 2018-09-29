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

