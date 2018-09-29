# Descripción detallada de los algoritmos desarrollados.
## BubbleSort:
Se implementa una clase BubbleSort la cual se encarga de ordenar los MPointer presentes en la lista doblemente enlazada, esto lo hace comparando cada Mpointer dentro la lista con cada uno de sus predecesores, en cada comparación evalúa si el Mpointer evaluado es mayor al siguiente, en caso de serlo realiza el swap respectivo. Esto se ejecuta alrededor de toda la lista hasta que no haya ningún swap, lo que indica que ya está ordenada. 

## InsertionSort:
Se desarrolla el ordenamiento por inserción como un método alternativo para el ordenamiento de los MPointer dentro de la lista doblemente enlazada. Por su parte, este ordenamiento se realiza insertando los elementos menores a la izquierda del elemento que se esta comparando, tomando cada elemento que sea menor y llevándolo hacia la izquierda hasta encontrar su posición correcta, de esta forma los elementos mayores van siendo insertados del lado derecho de la lista.

## QuickSort:
Como tercer alternativa para ordenar la lista doblemente enlazada de MPointers, se desarrolla el algoritmo de ordenamiento QuickSort. En este algoritmo, se escoge un elemento dentro de la lista, y a partir de este se comienzan a ordenar los elementos, colocando a la izquierda de este los que sean menores a él y a la derecha aquellos que resulten mayores, luego se aplica el mismo proceso a ambos lados del pivot recursivamente hasta lograr conseguir que la lista quede ordenada.

## Patrón de Diseño Singleton:
Se desarrolló la clase MPointerGC utilizando el patrón de diseño Singleton, esto con el fin de controlar que esta clase respectiva se instancie una única vez dentro del programa, para ello se establece su constructor como privado, de manera que solo se puede acceder a él desde un método específico, el cual, además de instanciar la clase, se encarga de verificar que no esta no se encuentre instanciada en el momento determinado. Esto se realiza mediante un trade que se mantiene ejecutándose cada n segundos, mientras que el trade esté activo no se permitirá que se instancie de nuevo la clase; en caso de que no se encuentre activo, el método llamará al constructor privado para hacer la instanciación válida.

