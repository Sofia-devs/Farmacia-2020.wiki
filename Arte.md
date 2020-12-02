# Inicio

## UI

 Los tres botones de esta pantalla serán rectangulares con los bordes redondeados. 

- El botón de "Play" (ART_03_Inicio_Botón_01) será más grande para situarse en el centro. 
- El botón de "Settings"(ART_03_Inicio_Botón_02) contendrá un dibujo de un engranaje en su interior.
- El botón de "Close"(ART_03_Inicio_Botón_03) contendrá un dibujo de una cruz en su interior.

- El fondo del menú (ART_02_Ambiental_Inicio_Background) no deberá resaltar demasiado, para poder distinguir correctamente los botones del mismo. 
- El fondo de los ajustes (ART_02_Ambiental_Settings_Background)

- El botón de "Audio Bar" (ART_03_Settings_Botón_01) será una barra con un círculo que se desplazará de izquierda a derecha dentro de los límites de la misma, que permitirán aumentar o disminuir el volumen. 
- El botón de "Close Settings" (ART_03_Settings_Botón_02) será un botón circular con una cruz inscrita, que al pulsarla cerrará los ajustes.

# Tutorial

## Personajes

### Avatar

- Animación [Avatar_Estado_01](https://github.com/Sofia-devs/Farmacia-2020/wiki/Mec%C3%A1nicas#presi%C3%B3n-del-sistema) (ART_01_Avatar_Feliz_Frame_01, ART_01_Avatar_Feliz_Frame_02) una sencilla animación de escasos frames, que ayudará a proporcionar feedback al jugador cuando complete una misión.  
![Expavataramarillo](https://user-images.githubusercontent.com/61906083/100810322-88a10900-3438-11eb-9167-68c79626b545.PNG)

### Productor Renina

- Animación ProductorRenina_Estado_01 (ART_01_PersonajeProdRenina_Trabajando_Frame_01, ART_01_PersonajeProdRenina_Trabajando_Frame_02) una animación para dotar de vida al personaje, en la que se le muestre trabajando, ayudando al jugador a concebir el concepto de aumentar la producción de la Renina cuando los frames de esta animación se sucedan más rápido. Consultar [Valle Riñones](https://github.com/Sofia-devs/Farmacia-2020/wiki/Descripci%C3%B3n-Personajes-y-Zonas#valle-ri%C3%B1ones)

## Escenográfico

### Assets

- Barco de Transporte para la Renina (ART_02_Assets_Riñones_BarcoTransporteRenina) Se tratará de un práctico barco que transportará los recursos de una zona a otra. Propulsado a vapor, viajará por los ríos del mapa.

### Ambiental

- Mapa 
- Ciudad Riñón (ART_02_Ambiental_Riñones_Background) Proporcionará una vista general de la ciudad en la que mínimo, se distinguirán los elementos principales, el refugio del productor de renina.  Consultar [Valle Riñones](https://github.com/Sofia-devs/Farmacia-2020/wiki/Descripci%C3%B3n-Personajes-y-Zonas). 
- Animación Río Fluyendo (ART_02_Ambiental_Ríos_Fluir_Frame_01, ART_02_Ambiental_Ríos_Fluir_Frame_02) es una sencilla animación que dotará de vida a los ríos, simulando que el agua fluye por ellos. 

## UI

- Barra de Presión (ART_03_EnJuego_BarraPresión_Contenedor, ART_03_EnJuego_BarraPresión_Contenido) Se trata del indicador de la presión de todo el mundo. 
 
El contenedor hace referencia al marco que envolverá a la barra que proporciona la información al jugador. Deberá tener implementadas dos marcas, que delimiten cuál es el punto óptimo de presión del sistema. Estas dos marcas coincidirán con la posición y la longitud del segmento verde de la barra en su interior.  
El contenido hace referencia a la barra que rellenará el marco contenedor. Será un único asset que contendrá los 3 colores indicadores del estado del sistema (Rojo en los extremos, Amarillo en la zona intermedia de la barra, Verde en el centro de la barra).
- Fondo de Cuadro de Producción (ART_02_EnJuego_CuadroProducción_Background) contendrá los botones relacionados con la producción de la Renina.
  - Botón "Renin Storage" (ART_03_EnJuego_Botón_01) permitirá al jugador observar una información más detallada de la cantidad de Renina almacenada.
  - Botón "Send To" (ART_03_EnJuego_Botón_02) permitirá al jugador enviar la Renina al siguiente emplazamiento.
  - Botón "Increase Production" (ART_03_EnJuego_Botón_03) permitirá al jugador incrementar la producción de Renina en caso de que sea estable.
  - Botón "Stabilize Production" (ART_03_EnJuego_Botón_04) permitirá al jugador estabilizar la producción de Renina en caso de que haya aumentado.

- Botón "Play" (ART_03_EnJuego_Botón_05) permitirá al jugador reanudar la partida en caso de que haya sido pausada.
- Botón "Pause" (ART_03_EnJuego_Botón_06) permitirá al jugador pausar la partida en caso de que así lo desee.

Concepto de Interfaz para el Tutorial:
[UI Concept](https://app.diagrams.net/#G1I9FwTUjwNvejYzbiq8vuRl6CqYoXqKIG)


# Sistema de Ayuda

## Personajes

### Avatar

- Animación Avatar [Estado_04](https://github.com/Sofia-devs/Farmacia-2020/wiki/Mec%C3%A1nicas#presi%C3%B3n-del-sistema) (ART_01_Avatar_Aburrido_Frame_01, ART_01_Avatar_Aburrido_Frame_02) proporcionará feedback al jugador en caso de inactividad, a modo de recordatorio.  
![Expavatarverde](https://user-images.githubusercontent.com/61906083/100810328-8b9bf980-3438-11eb-8afc-e3f1e2f04051.PNG)

## UI

- Fondo Cuadro de Diálogo (ART_03_Interfaz_SistemaAyuda_CuadroDiálogo_Background) será el fondo del cuadro de diálogo en el que se reproducirá el texto correspondiente.

# Renina

## Personajes

### Avatar

- Avatar Preocupado [Estado_02](https://github.com/Sofia-devs/Farmacia-2020/wiki/Mec%C3%A1nicas#presi%C3%B3n-del-sistema) (ART_01_Avatar_Preocupado_Frame_01, ART_01_Avatar_Preocupado_Frame_02) el avatar se mostrará preocupado cuando se produzca una crisis hipertensiva, para ofrecer feedback al jugador de que existe un problema.  
![Expavatrojo](https://user-images.githubusercontent.com/61906083/100810331-8ccd2680-3438-11eb-8788-cca966642377.PNG)

### Productor Renina

- Personaje Productor de Renina Agobiado (ART_01_SeñorProdRenina_Agobiado_Frame_01, ART_01_SeñorProdRenina_Agobiado_Frame_02) otra forma más de ofrecer feedback al jugador de que existe un problema. El trabajador estará angustiado mientras trabaja, y lo hará más rápido de lo normal.

## Escenográfico

### Ambiental

Filtro de Alerta de los Riñones (ART_02_Ambiental_Riñones_Background_FiltroAlerta_01) se trata de una forma de ofrecer feedback al jugador de que existe un problema. Consiste en un filtro de color rojo que se aplicará al color base de Valle Riñones, alertándole de un problema.



# Minijuego Angiotensina I

## Personajes

### Pescador

- Animación Idle Pescador (ART_01_Hígado_Pescador_Idle_Frame_01,ART_01_Hígado_Pescador_Idle_Frame_02) sencilla animación para dotar de vida al personaje mientras no reciba ninguna instrucción por parte del jugador. 
- Animación Pescar Pescador (ART_01_Hígado_Pescador_Pescar_Frame_01, ART_01_Hígado_Pescador_Pescar_Frame_01) animación que representará cómo el pescador recoge la caña con fuerza, y pasando por encima de su cabeza, deja caer el recurso obtenido en una cesta.
- Animación Aturdido Pescador (ART_01_Hígado_Pescador_Aturdido_Frame_01, ART_01_Hígado_Pescador_Aturdido_Frame_02) animación que representará cómo el pescador ha recogido un recurso erróneo. Agitará los brazos brevemente con frustración y volverá a su posición.

## Escenográfico

### Assets

- Renina (ART_02_Assets_Renina) será la representación del recurso que el jugador ha producido en Valle Riñones.  
![IMG_3359](https://user-images.githubusercontent.com/61906083/100813126-eb959e80-343e-11eb-89dd-730374a43c66.JPG)
- Angiotensinógeno (ART_02_Assets_Angiotensinógeno) será la representación del recurso que el jugador debe intentar obtener. Su forma estará basada en las referencias anatómicas proporcionadas.  
![Angiotensin-gene](https://user-images.githubusercontent.com/61906083/100813047-be48f080-343e-11eb-9f75-cf6e563c5792.JPG)
- Angiotensina I (ART_02_Assets_Hígado_Angiotensina I) será la representación del recurso resultante de combinar la Renina y el Angiotensinógeno.  
![IMG_3358](https://user-images.githubusercontent.com/61906083/100813066-c7d25880-343e-11eb-920c-ddbe5d1d1b75.JPG)
- Otro Recurso 1 (ART_02_Assets_Hígado_OtroRecurso_01) representará uno de los recursos que el jugador debe evitar recoger durante el minijuego.
- Otro Recurso 2 (ART_02_Assets_Hígado_OtroRecurso_02) representará otro de los recursos que el jugador debe evitar recoger durante el minijuego.

### Ambiental 

- Ciudad del Hígado (ART_02_Ambiental_Hígado_Background) será la representación de la ciudad del hígado donde tiene lugar la unión 

## UI

- Contador de Recursos (ART_03_Minijuego_01_CuadroTxt_01) indicará cuántos recursos ha obtenido el jugador durante el minijuego.
- Felicitación completar minijuego (ART_03_Minijuego_01_CuadroTxt_02) avisará al jugador de que ha completado el minijuego exitosamente.
- Botón "Pescar" (ART_03_Minijuego_01_Botón_01) será utilizado por el jugador para interactuar en el minijuego y recoger los recursos.
- Botón "Play" (ART_03_EnJuego_Botón_05) permitirá al jugador reanudar la partida en caso de que haya sido pausada.
- Botón "Pause" (ART_03_EnJuego_Botón_06) permitirá al jugador pausar la partida en caso de que así lo desee.















