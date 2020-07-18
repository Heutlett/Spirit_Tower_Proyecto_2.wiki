### Singleton
Es un patrón de diseño de software que restringe la instanciación de una clase a una instancia "única". Esto es útil cuando se necesita exactamente un objeto para coordinar acciones en todo el sistema. En el proyecto actual se utilizó para crear una única instancia de la clase GameManager, implementándose de esta forma, todos los punteros creados apuntarían a una misma instancia.  

### A*

El algoritmo A* es un algoritmo de búsqueda que puede ser empleado para el cálculo de caminos mínimos en una matriz. 
Es un algoritmo heurístico, ya que una de sus principales características es que hará uso de una función de evaluación heurística, mediante la cual etiquetará los diferentes nodos de la matriz y que servirá para determinar la probabilidad de que dichos nodos correspondan al camino más corto.
En este proyecto, si el jugador pasa por el rango de visión de un espectro, este va a lanzar una señal a los demás espectros los cuales van a dirigirse hacia el jugador utilizando este algoritmo, calculando la ruta más corta para llegar hasta la posición del jugador.

### Breadcrumbing

El algoritmo de breadcrumbing, como su nombre lo indica, funciona con "migajas de pan" o rastros que va dejando un objeto en el camino. De esta manera, esos rastros se convierten en la ruta que va a seguir el objeto que persigue. En este proyecto este algoritmo se implementará de esa forma, cuando el jugador atraviesa el rango de visión de un espectro, el jugador va a empezar a dejar breadcrumbs invisibles que el espectro seguirá mientras esté en persecución.

### Bracktracking

El algortimo de backtracking es una técnica para hacer búsqueda sistemática a travás de todas las configuraciones posibles dentro de un
espacio de búsqueda. En este proyecto, se utilizará cuando el jugador entra a una zona segura donde los enemigos no pueden entrar. Cuando esto sucede, terminan su persecución, y buscan el camino de regreso a su ruta de patrullaje por medio de backtracking.

### Breadth First Search 
Es un algoritmo para atravesar o buscar estructuras de datos de grafo. Comienza en algún nodo arbitrario y explora todos los nodos vecinos en la profundidad actual antes de pasar a los nodos en el siguiente nivel de profundidad. Este algoritmo fue utilizado por el ojo espectral para buscar al jugador, ya que funciona de forma de radar fue muy acertado su uso para esta aplicación.

### Genetic Algorithm
 