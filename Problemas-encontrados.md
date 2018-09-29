# Problemas encontrados.

* Malloc con 0 bytes.

Un malloc de 0 bytes no deberia de existir ya que no puede guaradar nada en él, pero al invertigar sobre malloc me encontre que un malloc con 0 bytes si existe y funcion de ya que el metodo para crear el malloc solo retorna un puntero a la base del malloc a crear, ya que un puntero puede referencia a NULL, en este caso 0 bytes, es posible crear un malloc con esta cantidad de bytes, pero no se podra guardar informacion en él.

https://www.programiz.com/cpp-programming/library-function/cstdlib/malloc

* Sockets con include win32.

Al inicio de la investigacion de los sockets en C++, se encontro que se incluia en win32, lo cual no se podia usar ya que la plataforma que se estaba usando en Linux. Con un poco mas de investigacion se comenzaron a encontrar codigos que no usaban este include, pero usaban otro los cuales no los podia leer el Clion. Al final se encontro unos ejemplo que usando diferentes tipos de include se lograba tabajar el Socket de forma natural.

http://tldp.org/LDP/LG/issue74/tougher.html#4

* Creacion de archivos JSON.

Al inicio se creyó que con un include se podia traer una librería de JSON que tuviera el Clion, pero esto no fue así ya que Json es un tipo de librería que mucha gente a trabajado creando diferente tipos de logica en el Json, el provedor de la librería que se uso es nlohmann, el cual se tuvo que adaptar y arreglar parte de su logica ya que sus include estaban mal posicionados.

https://github.com/nlohmann/json

* Pérdida de referencias al realizar swap:

Al momento de desarrollar el algoritmo BubbleSort, se opta inicialmente por realizar un intercambio de referencias entre los nodos para ejecutar el Swap, sin embargo, al correr las pruebas pertinentes se encuentra que los intercambios no se dan de forma correcta, se duplican valores, o se pierden del todo. Por lo cual, se decide investigar una solución alternativa, y se obtiene el intercambio de información mediante las direcciones de memoria, lo cual, lleva a la solución aplicada.

* Nodo temporal cae en un valor de NULL:
Durante el desarrollo del algoritmo InsertionSort, se establece un ciclo en donde el nodo temporal, cuando se mueve hacia atrás en la lista, en determinado momento, se iguala a NULL, generando así un problema al intentar referenciar un valor siguiente a este. Con respecto a esto, se decide establecer un condicional al acabar el ciclo, el cual evalua si el nodo temporal es nulo, de ser así captura el error y ejecuta una solución alternativa utilizando como referencia la cabeza de la lista.
