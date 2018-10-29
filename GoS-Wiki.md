## Proyecto II GoS



#### Historias de Usuario

1. Yo como jugador quiero que el juego sea Side Scroller. (US#1)
2. Yo como jugador quiero moverme hacia todas direcciones. (US#2)
3. Yo como jugador quiero que el grifo escupa fuego para atacar a los enemigos. (US#3)
4. Yo como jugador quiero que los dragones lancen fuego hacia la izquierda. (US#4)
5. Yo como jugador quiero que los dragones tengan diferentes características. (US#5)
6. Yo como jugador quiero que los enemigos aparezcan por oleadas. (US#6)
7. Yo como jugador quiero que cuando derribe a un dragón, la oleada cambie de alineación y que se muestre gráficamente. (US#7)
8. Yo como jugador quiero que conforme el nivel avanza, se incluyan más dragones por oleada. (US#8)
9. Yo como jugador quiero que al darle click a un dragón pueda ver sus características. (US#9)
10. Yo como jugador quiero que si más de 3 dragones logran esquivar al caballero, finalice la partida.  (US#10)
11. Yo como jugador quiero tener un log de eventos para visualizar todo lo que está ocurriendo. (US#11)
12. Yo como jugador quiero utilizar un control para manejar al caballero. (US#12)

------

#### Features

1. Juego Side Scroller. (US#1)
2. Avance de la pantalla de juego. (US#1)
3. Movimiento del caballero y el grifo (US#2)
4. Ataque del Grifo (US#3)
5. Ataque de los dragones (US#4)
6. Avance de los dragones (US#4) 
7. Generar nombre de cada dragón (US#5)
8. Establecer velocidad de recarga del fuego (US#5)
9. Asignar edad a cada dragón (US#5)
10. Asignar resistencia a cada dragón (US#5)
11. Asignar rango a cada dragón (US#5)
12. Asignar un padre a cada dragón (US#5)
13. Implementar servidor (US#6)
14. Generar las oleadas por medio del servidor (US#6)
15. Ordenar las oleadas por medio del servidor (US#6)
16. Cambio en alineación de los dragones (US#7)
17. Aumentar cantidad de dragones en la oleada por cada nivel (US#8)
18. Ver características de un dragón (US#9)
19. Analizar cuando el jugador pierde la partida (US#10)
20. Log de eventos (US#11)
21. Control en Hardware (US#12)

------

#### Distribución de historias de usuario por criticalidad y secuencia

------

#### Descomposición en tareas

US#1

- Escoger una imagen que se adapte a la la pantalla de juego y a la temática
- Hacer un algoritmo para que cuando la imagen llegue a su límite se vuelva a cargar
- Limitar que el juego solo avance hacia la derecha

US#2

- Al presionar los botones de izquierda y derecha, el grifo debe moverse en la dirección correspondiente.
- Al presionar los botones de arriba y abajo, el grifo debe moverse en la dirección correspondiente.

US#3

- Al presionar un botón, el dragón debe lanzar una bola de fuego.
- Mostrar el ataque de forma animada.
- Detectar cuando la bola de fuego colisiona con el jugador.

US#4

- Mostrar el avance de los dragones hacia la izquierda.
- Al presionar un botón, el grifo debe lanzar una bola de fuego.
- Mostrar el ataque de forma animada.
- Detectar cuando la bola de fuego colisiona con el dragón.

US#5

- Generar aleatoriamente los nombres de los dragones según las oleadas.
- Asignar una velocidad de recarga de fuego a cada dragón, en un intervalo de 1-100
- Asignar una edad a cada dragón de 1 - 1000 años, sin que se repitan valores.
- Asignar la cantidad de disparos que soportan antes de morir (resistencia), de 1 - 3. 
- Definir un rango para cada dragón. Los rangos pueden ser comandante (solo 1 por oleada), capitanes (tienen grupos de dragones y capitanes bajo su control) e infantería. 
- Asignar aleatoriamente un padre a cada dragón cuando es creado, menos al primero.
- Establecer que un dragón no pueda ser el padre de más de dos dragones.

US#6

- Crear un servidor que proveea un REST API que se ejecute en WebSphere Application Server Liberty.
- Asignar un temporizador para que controle la aparición de las oleadas.
- Recibir en el API la cantidad de dragones y retornar un XML con la oleada.
- Recibir en el servidor un XML que indique los dragones sobrevivientes y el tipo de ordenamiento y retornar la oleada ordenada.

US#7

- Al inicio los dragones aparecen en desorden.
- Ordenar oleada por medio de Selection sort según la edad, aleatoriamente de menor a mayor o viceversa.
- Ordenar oleada por medio de Insertion sort por la velocidad, aleatoriamente de menor a mayor o viceversa.
- Ordenar oleada por medio de Quick Sort por la edad, aleatoriamente de menor a mayor o viceversa.
- Ordenar oleada por medio de un árbol binario por familias. Visualmente se debe ver la alineación de los dragones como un árbol. Si el padre de uno o más dragones mueren, se les busca un reemplazo.
- Ordenar oleada por medio de un Árbol AVL por edades.
- Después de la última alineación, se reinicia la alineación por Selection Sort.
- Mostrar gráficamente el proceso de ordenamiento y acomodo en pantalla.

US#8

- La oleada inicial es de 100 dragones.
- Aumentar la cantidad de dragones por oleada en un 20%, conforme el nivel avanza.

US#9

- Crear un espacio en la ventana de juego para mostrar las características del dragón al darle click.
- Implementar mouseListener() para cada dragón.

US#10

- Detectar cuando un dragón esté detrás del jugador de acuerdo a la posición en pixeles.
- Contar la cantidad de dragones que esquivan al jugador. Cuando llega a 3, el jugador pierde la partida.
- Dar la opción de salir o empezar un juego nuevo.

US#11

- Utilizar un logger como Logback para registrar y mostrar todos los eventos en la pantalla de juego.
- Mostrar en el log de la pantalla de juego, el algoritmo de ordenamiento que se está usando para acomodar los dragones.
- Incluir un log de eventos en la consola del servidor, para mostrar todos los ordenamientos y actividad de este.
- Imprimir en la consola la lista o arreglo ordenado según la característica que define el ordenamiento.

US#12

- Construir un control en hardware con el que se pueda controlar el movimiento del caballero.
- El control debe permitirle al caballero disparar a los dragones.

------

#### Diagrama de clases
![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/GoS(class%20diagram).JPG)
**Figura 1. Diagrama de Clases**

------

#### Diagrama de componentes

![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/Componentes.PNG)
**Figura 2. Diagrama de Componentes**

------

#### Diagramas de secuencia
![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/DS7.PNG)

**Figura 3. Diagrama de Secuencia US#7**

![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/DS8.PNG)

**Figura 4. Diagrama de Secuencia US#8**

![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/DS9.PNG)

**Figura 5. Diagrama de Secuencia US#9**

![](https://github.com/aleloria/Proyecto2_GoS_Datos1_2S_2018/blob/master/Images(Wiki)/DS10.PNG)

**Figura 6. Diagrama de Secuencia US#10**

------

#### Descripción de las estructuras de datos desarrolladas

------
**Matriz de listas enlazadas:**
Se utlizó una matriz compuesta de una lista de listas enlazadas, con el fin de agregar a esta matriz los objetos dragones que se van a dibujar en la ventana del juego, una de las razones por las cuales se utlizó la matriz es que esta se encuentra dividida en filas y columnas, lo cual nos permite calcular la posición en pixeles inicial de los dragones mediante una fórmula, teniendo así el layout que van a seguir los dragones antes de empezar a moverse, y mediante un doble for, uno para filas y otro para columnas, puedo ir recorriendo la matriz y si encuentro un objeto de la clase dragon puedo obtengo su posición en X y en Y, para poder dibujarla en el JFrame. De igual como la acción de dibujar dragones está ligada a encontrar en la matriz un objeto dragón, cuando se de una colisión, se pone en el espacio que ocupaba el dragon en 0 y de esta forma cuando se recorra no encontrará un objeto Dragon y no lo dibujará.  

**ArrayList:**
Utilizamos estas estructuras de datos ya que nos permite busqueda rápida, entonces básicamente las utlizamos para almacenar los datos que necesitan ser ordenados y también los que ya están ordenados, es decir, que en cada algoritmo de ordenamiento se pasa como parámetro una lista de las edades de los dragones generadas aleatoriamente y después ese retorna esa lista ordenada, y después lo comparamos con otro array que almacena los objetos dragones que esto me sirve para que mediante un for ir recorriendo la lista de los objetos dragones e ir consultando la edad y comparando con la lista de edades ya ordenadas, cuando conciden hace swap entre la posición donde coincidió con la posición actual que tiene en el array ordenado y de esta manera se puede insertar en la matriz según el layout. También se utlizó para meter los objetos de las balas disparadas y aplicando el mismo procedimiento se 

**Árbol AVL:**
Esta estructura de datos sigue un procedimiento muy parecido al que se siguió con los arraylist pero en esta vez se tiene insertar el array, elemento por elemento, gracias a la programación implementada en esta estrucutra de datos se irá haciendo las rotaciones pertinentes hasta que el árbol esté completamente balanceado. Después recorrer el árbol en orden para poder sacar los valores en orden.

**Árbol B:**
Esta estructura de datos se utlizó para mostrar gráficamente en el JFrame cómo se organiza en un árbol B según la familia, ya quede ser comandante,capitán o infantería, siendo así el comandante, la raíz del árbol, el capitán sería los hijos de la raíz, y por último la infantería, los hijos del capitán.

#### Descripción de los algoritmos desarrollados

**move()**

Su funcionamiento radica en los métodos set y get de la posición en x y la posición en y, ya que estos definen la posición de las imágenes, y este método está dentro un ciclo while que se ejecuta cada 10 microsegundos entonces esto ocasiona cada vez que hay un cambio en la posición de la imagen se muestre, en el caso del caballero, cada vez que se presiona una fecha de dirección o lee desde la consola un mensaje indicando la dirección,se asigna un valor a una variable que se le suma o resta a la posción actual y eso será su nueva ubicación

**scrolling()**

Este es el método encargado de que le juego sea una Side Scroller, que básicamente utliza la misma lógica para el movimiento que el move(), nada más que este método mueve tres imágenes pegadas,y que cada vez que una haya cruzado por toda la pantalla, o sea que haya avanzado el largo de la imagen aproximadamente desde el cero en pixeles, pasa a estar al lado de la última y así sucesivamente.

**ataque()**

Este método se encarga del movimiento de la bola de fuego expulsada por el caballero, este se acciona cada vez que se presiona la tecla espacio o se manda el mensaje de de "SHOOT" desde el Arduino, se inicia una variable que dice que tome la posición de jugador sume cierta cantidad en X y en Y y que inmediatamente se resetea la variable.

**movimientoDisparo()**

Este método es complemento del método ataque, ya que la variable que modificamos en el método anterior, nada más que este en la condición del if dice que si la bola de fuego está entre 0 y 850 y no ha colisionado que eso eso otro método entonces súmele a la posición en x de la bola de fuego 12 hasta que se no se cumpla las condiciones, además se asigna la posición en x y en y de cada bola a un rectángulo que nos va a servir para detectar colisiones.

**collide()**

Este método se encarga de detectar las colisiones entre dragones y bola de fuego, y esto se da mediante una función que tiene los rectángulos que se llama intersects(), básicamente la lógica a grandes rasgos de esta función es que recorre la matriz consultando las posiciones de los dragones y asignándoles a ellos un rectángulo y si en algún momento los rectángulos de los dragones intersecan a el de la bola de fuego, hace el proceso de borrado, o sea pone un cero en la matriz.

**collidePlayer()**

Este método se encarga de detectar las colisiones entre dragones y el grifo o las bolas de fuego y el grifo,  aplicando el mismo y ya que esto se les asigna un rectángulo a cada bola,dragón y grifo, vuelve a repetir el procedimiento de recorrer la matriz consultando las posiciones de los dragones y asignándoles a ellos un rectángulo y si en algún momento los rectángulos de los dragones intersecan la del caballero o las bolas de fuego con las del caballero, hace el proceso de borrado, o sea pone un cero en la matriz.

**collidePointer()**

Este método se encarga de detectar las colisiones entre los dragones y el puntero del mouse, usando el mismo procedimiento de recorrer la matriz, pero en este caso se tiene un rectángulo también en el puntero, y eso se da gracias que el JFrame tiene la opción de MouseLister, lo que nos permite también obtener la pos en X y Y de donde se hizo click.

**dragonMaker()**

Este es el método encargado de todo lo que tiene que ver con las características de los objetos dragones ya que como dice el nombre, se instancian los objetos Dragones y sus características, así como definir que tipo de alineación tomarán los dragones, también se lee la matriz para asignar en la matriz objetos instanciados de Dragones según el layout.


**sorting()**
Este método es el que se encarga de ordenar los dragones, para esto también se utilizó la matriz para poder leer las edades, agregarlos en un arrayList y los objetos dragones, así como agregarlos en la matriz. Después se llama al método de ordenamiento con una lista de edades y por último se llama al método sorter.

**sorter()**
Este método es el que se encarga de que con la lista de dragones desordenados por edad, se pueda obtener una lista ordenada y después poder dibujar los dragones en orden, entonces primero se recorre la lista de edades de dragones desordenados y se compara con el elemento primero de lista ordenada cuando se encuentra ese dato hace swaps de posiciones, ubicando la primera edad ordenada, pero es importante saber que la lista desordenada está compuesta de objetos dragon entonces al hacer swap se está ubicando el objeto donde debería ir y después elimina de la lista de valores ordenados para ahora ubicar la otra edad. Cuando ya se ordenó por completo esa lista, se agrega a la matriz para ser graficados, mediante una serie de movimientos


**reset()**
Este último es el encargado de recargar el juego cada vez que el jugador pierde sus tres vidas, resetenado así todo la lista de edades y volviendo a llamar a dragonMaker().


------

#### Bitácora

| Actividad                                                    |   Fecha    |
| :----------------------------------------------------------- | :--------: |
| Readme GitHub                                                | 04/10/2018 |
| Historias de usuario y diagrama de clases                    | 04/10/2018 |
| Features y descomposición en tareas                          | 06/10/2018 |
| Descomposición en tareas                                     | 09/10/2018 |
| Tutoría                                                      | 11/10/2018 |
| Cambios al diagrama de clases                                | 13/10/2018 |
| Creación de issues y wiki (GitHub)                           | 18/10/2018 |
| Plan de iteraciones (Project GitHub)                         | 18/10/2018 |
| SideScrolling del juego                                      | 18/10/2018 |
| Movimiento del caballero                                     | 18/10/2018 |
| Cambios al Project                                           | 19/10/2018 |
| Cambios al Project                                           | 20/10/2018 |
| Juego integrado (dragones, movimiento, grifo, disparos)      | 20/10/2018 |
| Características de los dragones                              | 20/10/2018 |
| Colisiones                                                   | 21/10/2018 |
| Mejoramiento de colisiones                                   | 22/10/2018 |
| Control con arduino                                          | 22/10/2018 |
| Algoritmos de ordenamiento                                   | 25/10/2018 |
| Versión final del control con arduino                        | 25/10/2018 |
| Cambios a características de los dragones e implementación de árbol B | 26/10/2018 |
| Árbol AVL y árbol binario                                    | 27/10/2018 |
| Ordenamiento de dragones                                     | 28/10/2018 |
| Cambios a la wiki                                            | 28/10/2018 |



