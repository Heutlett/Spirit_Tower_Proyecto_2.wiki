Variables gráficas nulas.
-
En algunos casos era necesario inicializar las variables string utilizadas en la interfaz antes de poder realizar acciones sobre ellas. Hubo mucha pérdida de tiempo encontrando un error de porqué el programa aveces funcionaba y aveces no. Como se enviaba undefined no mostraba nada, pero aun así aparecía que existían, razón por la cual no se actualizaba la información.  

Orden de comparación en if.
-
Se generaban un mal funcionamiento del programa, debido a que algunas condicionales de ***if*** que verificaban si una variable era nula o una lista vacía, la verificación se encontraba después de hacer una acción _"inválida"_ sobre la variable o lista.  

Sincronización del movimiento de las entidades con el Unity
-
Las entidades nos realizaban bien el movimiento debido a la velocidad a la que se recibían los datos era mucho menor a la velocidad del update de posición en el Unity por los fps.
