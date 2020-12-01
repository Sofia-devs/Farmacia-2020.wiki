# Inicio 

El jugador iniciará la aplicación y tendrá la opción de acceder a diferentes botones: Ajustes - Jugar - Cerrar.

"Play" ([ART_03_Inicio_Botón_01](https://github.com/Sofia-devs/Farmacia-2020/wiki/Arte#inicio)): Iniciará la aplicación y comenzará a jugar.  
"Settings" ([ART_03_Inicio_Botón_02](https://github.com/Sofia-devs/Farmacia-2020/wiki/Arte#inicio)): Abrirá una nueva pantalla que permitirá ajustar el volumen del juego.  
"Close" ([ART_03_Inicio_Botón_03](https://github.com/Sofia-devs/Farmacia-2020/wiki/Arte#inicio)): Cerrará la aplicación y el juego se detendrá.

Diagrama de flujo: [DIS_02_Diagrama_01](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)

Interfaz: [UI_Inicio](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG), [UI_Ajustes](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)


# Jugar

El sistema detectará si se ha terminado de jugar el tutorial. En caso de que no se haya terminado, se iniciará el tutorial; si por el contrario, el tutorial ya se ha terminado en una partida previa, se iniciará la partida siguiendo el Game Loop Principal.

Diagrama:
[DIS_02_Diagrama_02](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)

# Tutorial

Se iniciará una introducción en la que se le presentará al jugador toda la UI del juego, así como la primera zona en la que se iniciará el proceso del guión proporcionado. 

Para esto se presentará en primer lugar al Avatar, que será el encargado de proporcionarle ayuda y recordatorios al jugador, así como de notificarle las recompensas al completar misiones. 

A continuación se presentará la barra de equilibrio del mundo, y su funcionamiento. 
Tras esto, se presentará la ciudad en la que todo comienza, los Riñones, y qué recursos y acciones hay en ella. 
Se da lugar así a la presentación de los botones de información acerca de los recursos, y de las acciones que se pueden realizar con ellos. 
Por último, se le mostrará al jugador la opción de pausar y reanudar el juego. 

Diagrama:  
[DIS_02_Diagrama_03](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG): Para acceder al diseño Macro del Tutorial  
[DIS_02_Diagrama_04](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG): Para acceder al diseño Micro del Tutorial

Scripts:
(PRO_01_Tutorial_MecánicaEstabilizarProd, PRO_01_Tutorial_CuadroProducción, PRO_01_Tutorial_SistemaAyuda)

Interfaz:
[UI_Tutorial](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG) 


# Game Loop Principal

Cuando un evento surja en el mundo (ya sea exceso o ausencia de un recurso, o incluso factores externos implementados en un futuro) el jugador siempre tendrá que responder de dos formas posibles. 
La primera de ellas es la redistribución de los recursos que ya tenga almacenados en un punto.
La segunda es la obtención de más recursos porque en ese momento no los posee. Para la obtención de dichos recursos, en función del punto del guión en el que se encuentre, tendrá que, o bien aumentar la producción o completar un minijuego. 

Tras estas dos posibles acciones, el sistema tendrá en cuenta si se ha excedido en la obtención de dichos recursos. Si se ha excedido, esto provocará una crisis del sistema que deberá solucionar volviendo a realizar el game loop principal desde el punto correspondiente para resolverla. 

Diagrama:
[DIS_02_Diagrama_05](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)


# Sistema de Ayuda

Cuando el sistema no detecte ninguna interacción del jugador con el propio videojuego, el avatar, pasará al modo sistema de ayuda, en el cual a través tanto de un cuadro de diálogo como un cambio de expresión, recordará al jugador qué está ocurriendo en el mapa, qué misión estaba llevando a cabo o qué problemas están teniendo lugar.

Diagrama: [DIS_02_Diagrama_06](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)

# Aumento de Renina
Mecánica mostrada en el tutorial, en la que se basa el flujo del guión propuesto para el proyecto. 

El jugador podrá decidir aumentar o estabilizar la producción de renina, en función de lo que esté ocurriendo en el mapa, y de lo que el jugador considere necesario para avanzar. 

En el caso óptimo el jugador aumentará la producción de la renina hasta que su indicador se halle entre los márgenes indicados, y podrá enviarla a su siguiente destino. 
En un segundo caso, conseguirá la cantidad necesaria de renina, y excederse, lo cual provocará una crisis hipertensiva en el sistema que deberá solucionar. 

En cualquiera de esos casos, deberá enviar la cantidad correcta de renina a la siguiente ubicación, pulsando en el botón de "Send To", y elegirá el destino al que enviarlo. 

Diagrama:
[DIS_02_Diagrama_07](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)

Scripts:
(PRO_01_Renina_ContadorReninaProducida, PRO_01_CrisisHipertensiva_AumentoVelocidadRíos)

# Minijuego Angiotensina I

Para obtener la Angiotensina I, el jugador deberá superar un breve minijuego, que representará la búsqueda del Angiotensinógeno, y su captura, para unirlo a la renina y así obtener Angiotensina I. 

En este minijuego, una serie de materiales pasarán de un lado a otro de la pantalla de forma unidireccional y lineal. Entre estos materiales se encontrará el Angiotensinógeno. El jugador encarnará a un pescador, que tratará de atrapar dicho material, evitando el resto de materiales.
Si en vez de obtener Angiotensinógeno, recoge otro material, se le penalizará.  

Cuando obtenga la cantidad de Angiotensinógeno necesaria, habrá ganado el minijuego y podrá pasar a la siguiente fase del flujo del guión.

Diagrama: [Diagrama_08](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)

Scripts:   
(PRO_01_Minijuego_01_ApariciónRecursos, PRO_01_Minijuego_01_ContadorRecursos, PRO_01_Minijuego_01_RecogerRecursos, PRO_01_Minijuego_01_RecursoErróneo)

Interfaz:
[UI_Minijuego](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)














