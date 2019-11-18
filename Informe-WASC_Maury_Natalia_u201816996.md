# Informe individual

## Introducción
Durante el ciclo se han visto diversos algoritmos para realizar programas eficientes y de complejidad baja en su peor caso. Para ello se utilizan estrategias como fuerza bruta, backtracking, programación dinámica, uso de grafos, etc. Por este motivo para resolver el problema de empaquetamiento propuesto en el trabajo final se utilizarán los algoritmos aprendidos durante el ciclo académico para que sea lo más eficiente posible. Cada integrante del grupo deberá presentar una solución diferente al mismo problema.

## Marco teórico
Para poder resolver el problema del trabajo final se han aplicado algunos de los conceptos aprendidos en el curso que se definirán a continuación:

### Fuerza bruta: 
Esta es una de las técnicas aplicadas para resolver problemas en espacios de búsqueda. Fuerza Bruta prueba todas las opciones posibles para resolver el problema y aquí se mide la fuerza de la computadora. Se recomienda utilizar en problemas de menor escala porque se basa en probar todas las posibles opciones para resolver el problema. Por ello, si se aplica en un problema de una escala mayor, como probará todas las opciones para resolver el problema su complejidad en su peor caso aumentará.

### Backtracking:
Es una técnica utilizada para resolver problemas que requieren un espacio de búsqueda. Esta técnica utiliza los legales para verificar si el estado es posible, y en caso sea continúa recursivamente para ver si por ese estado se puede llegar al estado objetivo. En caso se llegue a un estado en el que no se llegará a la solución, regresa al estado anterior para probar siguiente estado. Se recomienda utilizar mayormente en problemas de mayor escala porque se basa en la recursividad para resolver el problema. Por ello, si se aplica en un problema de una escala menor o muy pequeña, por la recursividad hará que la complejidad del problema en su peor caso aumente. Para calcular la complejidad se debe de utilizar el teorema maestro para el caso de la recursividad.

### Divide y vencerás:
Si un problema al dividirlo, los sub-problemas son iguales al problema inicial; entonces el problema inicial puede resolverse al resolver los sub-problemas. Para poder realizar esto, los sub-problemas deben ser resueltos de forma recursiva y luego combinarlos para poder resolver el problema inicial planteado.

### Programación Dinámica:
Esta estrategia utiliza el concepto de divide y vencerás que es dividir el problema en subproblemas para hallar la solución al problema principal. No obstante, a diferencia de divide y vencerás, no combina los subproblemas para encontrar la solución al problema principal. Programación dinámica resuelve cada subproblema una vez y guarda la solución en una tabla, por ello, es que cuando se encuentra un subproblema que comparte una solución que ya ha encontrado antes, no la computa de nuevo porque ya la tiene en una tabla por lo que evita realizar cálculos u operaciones de más. La programación dinámica se aplica principalmente a problemas de optimización. Cuando se desarrolla un algoritmo que utiliza programación dinámica sigue una secuencia de 4 pasos. El primer paso es definir la estructura de la solución más óptima. El segundo paso es recursivamente definir la solución óptima. El tercer paso es computar del valor de una solución óptima. El último paso es construir la solución óptima con la información ya computada.

## Objetivo
Todos los integrantes del grupo estudian ciencias de la computación, por lo que el objetivo del estudiante es reconocer las responsabilidades profesionales y tomar decisiones informadas sobre prácticas de computación basadas en principios legales y éticos.

## Interpretación
Para resolver el problema del trabajo final se utilizó la estrategia de programación dinámica. El problema es uno de tipo optimización y es uno de los casos donde utilizar programación dinámica funciona mejor. Por ello se utilizó esta técnica para intentar resolver el problema de empaquetamiento o problema de la mochila. Al resolver este problema se puede aplicar en un contexto real. Un caso sería las importaciones que utilizan contenedores para transportar el material, producto, etc. Al maximizar la cantidad de productos que pueden llevar y hacer la menor cantidad de viajes, tiene un impacto económico para la empresa debido a que tendrá que pagar menos en transporte, costo de gasolina, contenedor para transportar los elementos, etc. y uno ambiental porque se desechan menos desechos al realizar una menor cantidad de viajes.

## Representación
Para representar los datos se utilizaron diversas estructuras de datos que se explicaran a continuación:
* Paralelepípedo = clase que representa las cajas que se ponen en el contenedor, donde sus atributos son el ancho, el largo, el alto, la orientación, el tipo de caja, y el identificador de la caja.

* MyRec = vector que representa a todas las cajas a evaluar para poner en el contenedor. El tipo de dato que utiliza es la clase paralelepípedo y el su tamaño es el número de cajas (n) ingresado mediante archivos o input por teclado.

* cc = vector que contiene las cajas que se han puesto en un contenedor

* cn = vector que contiene las cajas que no entraron en el contenedor y serán reevaluadas
 
Para representar el espacio del contenedor, se dividió el espacio en matrices de los planos coordenado. Hay una matriz que representa el plano XY, otra matriz que representa el plano XZ, y otra matriz que representa el plano YZ del contenedor:
* PlanoXY = matriz que representa el plano xy del contenedor donde se considera su ancho (eje x) y el largo (eje y) del contenedor. La matriz está inicializada en 0 porque el contenedor está vacío. Cuando se utiliza un espacio de la matriz se cambia el valor a 1.

* PlanoXZ = matriz que representa el plano xz del contenedor donde se considera su ancho (eje x) y el largo (eje y) del contenedor. La matriz está inicializada en 0 porque el contenedor está vacío. Cuando se utiliza un espacio de la matriz se cambia el valor a 1.

* PlanoYZ = matriz que representa el plano yz del contenedor donde se considera su ancho (eje x) y el largo (eje y) del contenedor. La matriz está inicializada en 0 porque el contenedor está vacío. Cuando se utiliza un espacio de la matriz se cambia el valor a 1.

Otras variables utilizadas para elaborar la solución son:
* vc = variable que contiene el volumen de la caja a evaluar

* vd = variable que contiene el volumen disponible del contenedor

* vo = variable que contiene el volumen ocupado del contenedor

* v = variable que contiene el volumen total del contenedor (antes de colocar alguna caja).

* c = variable que contiene cuántos contenedores se utilizaron para resolver el problema


Para poder visualizar el resultado donde se muestra el resultado de todas las cajas que hay en el contenedor, se ha utilizado unos planos coordenados que muestran objetos en el espacio. Es decir, se ha utilizado un plano con 3 dimensiones: eje x, eje y, eje z.

## Cálculo
Para medir cuantitativamente el rendimiento de la solución del trabajo final se tomarán en cuenta los recursos utilizados que son la memoria y el tiempo de ejecución. En el caso de la memoria, se hará una tabla donde se compararán los recursos usados y cuánta memoria utiliza cada uno. Para el tiempo se considerará su complejidad en el peor caso, es decir en su notación Big OLa complejidad del algoritmo es: O(n*(m*(Alto* Ancho + Alto* Largo + Ancho * Largo))) donde n es la cantidad de cajas totales y m las cajas a reevaluar que no entraron incialmente

Para visualizar la tabla que contiene los datos de memoria:

## Análisis
El tiempo brindado para resolver el trabajo final afecta el desarrollo y la calidad de la solución presentada. El problema es uno cuya dificultad es muy alta porque pertenece a la lista de los problemas de Karp, debido a ello la lógica para plantear la solución del algoritmo fue difícil de obtener y tardó tiempo encontrarla. Por este motivo, el tiempo para realizar el trabajo no permitirá hacer las pruebas con números grandes porque el tiempo de ejecución sería de horas, días o semanas. El algoritmo presenta una complejidad bastante alta por lo que no se pudieron realizar este tipo de pruebas. El objetivo trazado no se cumplió en su totalidad porque algunos elementos de los hitos presentados no estaban completos, por ello el principio de ética no se cumple en su totalidad. Para poder finalizar el trabajo completamente por el desafío que presenta se habría necesitado un par de semanas más y así se habrían podido realizar pruebas más exhaustivas para comprobar si la solución se podría optimizar y mejorar para ese tipo de casos.

Para resolver el problema planteado creo que existen métodos que dan una solución más óptima que la presentada pero debido a la complejidad, la solución que más óptima hasta el momento utiliza optimización y programación dinámica. La técnica utilizada para intentar resolver el problema fue con programación dinámica, pero se utilizaron muchos recursos de memoria.

## Conclusiones
Debido a que el problema presentado forma parte de los 21 problemas NP completos de Richard Karp, aún no tiene una solución óptima. El algoritmo Natalia combina fuerza bruta y programación dinámica, donde el elemento de la fuerza bruta es que prueba todas las cajas para verificar que pueden entrar en el contenedor y que el algoritmo no es recursivo. No obstante, no se utiliza fuerza bruta al 100% porque es muy costoso y probar todas las posiciones posibles daría una complejidad muy alta, por ello, su presencia en el algoritmo se encuentra en probar todas las cajas a evaluar (vector MyRec) y las cajas a reevaluar (vector cn). La programación dinámica se encuentra en las matrices para colocar las cajas donde se almacenan las posiciones de las cajas puestas en el contenedor. Por ello, en el algoritmo se intentó resolver el problema de la manera más eficiente posible intentando reducir su complejidad lo mayor que se puede. La desventaja de utilizar el algoritmo es que utiliza gran cantidad de recursos de memoria para su solución al implementar matrices para representar los planos y que sólo funciona para calcular la mayor cantidad de cajas en un contenedor. La ventaja del algoritmo Natalia es que al utilizar matrices que represente a cada uno de los planos se puede tener una forma bastante acertada sobre el uso del contenedor y cuánto espacio disponible tiene, aunque de forma costosa con la memoria. 
