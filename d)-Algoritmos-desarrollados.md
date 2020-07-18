### Singleton
+ Es un patrón de diseño de software que restringe la instanciación de una clase a una instancia "única". Esto es útil cuando se necesita exactamente un objeto para coordinar acciones en todo el sistema. En el proyecto actual se utilizó para crear una única instancia de la clase GameManager, implementándose de esta forma, todos los punteros creados apuntarían a una misma instancia.  

### A*
+ El algoritmo A* es un algoritmo de búsqueda que puede ser empleado para el cálculo de caminos mínimos en una matriz. 
Es un algoritmo heurístico, ya que una de sus principales características es que hará uso de una función de evaluación heurística, mediante la cual etiquetará los diferentes nodos de la matriz y que servirá para determinar la probabilidad de que dichos nodos correspondan al camino más corto.
En este proyecto, si el jugador pasa por el rango de visión de un espectro, este va a lanzar una señal a los demás espectros los cuales van a dirigirse hacia el jugador utilizando este algoritmo, calculando la ruta más corta para llegar hasta la posición del jugador.

### Breadcrumbing
+ El algoritmo de breadcrumbing, como su nombre lo indica, funciona con "migajas de pan" o rastros que va dejando un objeto en el camino. De esta manera, esos rastros se convierten en la ruta que va a seguir el objeto que persigue. En este proyecto este algoritmo se implementará de esa forma, cuando el jugador atraviesa el rango de visión de un espectro, el jugador va a empezar a dejar breadcrumbs invisibles que el espectro seguirá mientras esté en persecución.

### Bracktracking
+ El algortimo de backtracking es una técnica para hacer búsqueda sistemática a travás de todas las configuraciones posibles dentro de un
espacio de búsqueda. En este proyecto, se utilizará cuando el jugador entra a una zona segura donde los enemigos no pueden entrar. Cuando esto sucede, terminan su persecución, y buscan el camino de regreso a su ruta de patrullaje por medio de backtracking.

### Breadth First Search 
+ Es un algoritmo para atravesar o buscar estructuras de datos de grafo. Comienza en algún nodo arbitrario y explora todos los nodos vecinos en la profundidad actual antes de pasar a los nodos en el siguiente nivel de profundidad. Este algoritmo fue utilizado por el ojo espectral para buscar al jugador, ya que funciona de forma de radar fue muy acertado su uso para esta aplicación.

### Genetic Algorithm
* Un algorítmo genético es utilizado muchas veces para modelado de progreso basado en ciertos parametros definidos (función Fitness). De modo que se pueda apreciar un avance y eventualmente llegar al caso óptimo planteado o al menos uno muy cercano. Este algorítmo es muy configurable, pues el comportamiento del algorítmo depende de la función definida, misma que puede ser editada a conveniencia.
* En este proyecto un algorítmo genético fue utilizado para el modelado de progresión en el nivel de dificultad de los espectros a lo largo de los cuatro niveles a superar por el jugador. 

Con el fin de demostrar un progreso en las habilidades de los espectros se utilizaron las siguientes características:

> Rango de visión: Rango en el que un espectro puede detectar al jugador 

> Velocidad de persecución: Velocidad con la que un espectro se mueve en modo "persecución"

> Velocidad de búsqueda: Velocidad con la que un espectro se mueve en modo "búsqueda"

Estas tres características son tratadas como valores del `0` al `7`, pues el algorítmo trabaja con bits y el valor máximo que puede ser representado con `3` bits es el `7`.

Para la creación de la primera generación el algoritmo crea enemigos con características aleatorias no mayores a `2`

Como en el juego siempre existirán exactamente `3` espectros para cada nivel, entonces se crean `3` listas de espectros que funcionarán como poblaciones, estas poblaciones nunca interaccionan entre sí (Los individuos que se reproducen pertenecen siempre a la misma población).

Todo este algorítmo es manejado mediante una clase llamada **GeneticManage**, a su vez evalúa y selecciona al mejor de una población. La clase encargada meramente de la reproduce de la población se llama **CrossBreed**.

De este modo podemos decir que a grandes rasgos el algorítmo funciona en `8` pasos:

1. Tras haber realizado un ciclo de juego se cruza la población de modo que se duplica.
2. Al momento del cruce se toman los números que representan las `3` características y se transforman a bits para formar los genes de los padres.
3. Se toma la primera y segunda mitad de ambos padres y se recombinan para formar dos individuos.
4. Luego de esto se evalua una probabilidad del `5%` de que ocurra una mutación (Se cambia un bit en los genes), así como una probabilidad del `3%` de que ocurra una inversión (se cambia una cadena de tres bits en los genes). 
5. Se evalua la població según el la funci+on Fitness definida (Suma de las tres características principales)
6. La mitad menos óptima es descartada, para que así el tamaño de la población permanezca constante.
7. El mejor individuo es enviado al templo.
8. El ciclo se repite.

*Nota: Al ser tres espectros por nivel el algoritmo es ejecutado tres veces en cada ciclo.*

 