# Arquitectura

<p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-2-architecture-diagram.png" alt="Diagrama de arquitectura" />
</p>

Esta entrega contiene funcionalidades nuevas y mejoras sobre funcionalidades anteriores. Las funcionalidades están representadas en los casos de uso que se detallan a continuación. Por otro lado, las mejoras presentan un cambio de arquitectura que permitirá trabajar con mejor fluidez en las tareas de las próximas entregas. Estas mejoras influyen en la interacción de componentes, envio y recibo de mensajes entre módulos de backend y frontend.

Anteriormente, los módulos encargados de conectarse con la vista (`LiveViews`) llevaban a cabo tareas de comunicación con procesos de otras sesiones del navegador. Es decir, las `LiveViews` de cada sesión en cada navegador se comunicaban directamente mediante mensajes directos o de broadcasting. La propuesta de refactor que éstas mejoras presentan incluye modularizar el comportamiento de comunicación directa o broadcasting entre LiveViews hacia procesos específicos que colaboren con un diseño de modelos mas robusto, simple y escalable.

En ésta entrega se comienza a pensar en representar el escenario de ver un video como una ronda. A través del modelo `Round` se puede comprender una ronda como una estructura de datos que representa el tiempo total de una ronda, el tiempo actual en momento dado, el puntaje que en ésta se obtuvo y el resultado final. Mientras dure una ronda, lxs jugadorxs podran votar positivamente o negativamente, basadxs en su gusto por el video. En éste sentido, lxs jugadorxs no están simplemente mirando un video, sino que están participando de una ronda.

La primer mejora se basa en construir un `GenServer`, denominado `RoomServer`, encargado de recibir pedidos de clientes, a través de `LiveViews`, y delegar éstos pedidos a otros procesos específicos. Entre éstos pedidos podemos mencionar aquellos que solicitan: *unirse a una sala*, *agregar un video*, *solicitar el video actual*, *solicitar los videos en cola*, *enviar un voto*.

El segundo `GenServer` que interviene es `Matchmaking`. La motivación se desprende de la necesidad de contar con un proceso capaz de mantener un estado de las rondas y gestionar pedidos específicos provenientes de `RoomServer`, tales como: *encolar una ronda*, *obtener la ronda actual*, *obtener las rondas encoladas*, *delegar pedidos de puntaje de video*, *iniciar las rondas* y *monitorear y procesar las rondas finalizadas*.

El tercer `GenServer` es el encargado de gestionar la ronda propiamente dicha, `RoundServer`. Estos procesos son más volátiles en comparación con los anteriores, dado que no son responsables de comunicarse directamente con otros procesos, sino que son iniciados, reciben acciones durante un tiempo determinado (la duración del video), las procesan y finalizan. Entre éstas acciones se pueden denominar: *recibir una señal de inicio*, *recibir y procesar solicitudes de votos*, *finalizar*. Los `RoundServer` mantienen el estado de un modelo `Round` y pueden estar inactivos (estado de `:hibernate`) hasta que reciben un mensaje de inicio. A través del modelo `Round`, conocen la duración del video. Cuando reciben una señal de inicio, se encargan de procesar mensajes de votos y mantener el estado interno de la ronda, hasta que se cumple el tiempo total de duración. Es decir, una ronda que tiene como duración total `180`, finalizará a los 3 minutos de ser iniciada. Al cumplir la duración total, el proceso es finalizado y `Matchmaking` se encarga de gestionar la siguiente ronda.

Estas estrategias de servicios se utilizarán durante las próximas entregas para modelar el concepto de Chat, envío y acuse de recibo de mensajes de chat.

# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="500px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-2-use-cases.png" alt="Diagrama de arquitectura" />
</p>

## `CU-04`

> *Como usuarix quiero enviar y recibir mensajes de otras personas en la sala*

### Actores

+ Usuarix anónimx `ACT-00`
+ Usuarix anónimx `ACT-01`

### Descripción del escenario

`ACT-00` ingresa a una sala. `ACT-01` ingresa a la misma sala. Luego, escribe un mensaje en el chat y, al presionar Enter, `ACT-00` y `ACT-01` visualizan el mismo mensaje.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala desde la pantalla principal.
2. `ACT-01` ingresa a la misma sala desde la pantalla principal.
3. Luego, `ACT-00` escribe un mensaje en el campo de texto y presiona `Enter`.
4. `ACT-00` observa su mensaje en el cuadro de mensajes.
5. `ACT-01` observa un nuevo mensaje en el cuadro de mensajes.

### Flujos secundarios

1. `ACT-00` ingresa a una sala desde la pantalla principal.
2. Luego, `ACT-00` escribe un mensaje en el campo de texto y presiona `Enter`.
3. `ACT-00` observa su mensaje en el cuadro de mensajes.
4. `ACT-01` ingresa a la misma sala desde la pantalla principal.
5. `ACT-01` observa un mensaje en el cuadro de mensajes.

## `CU-05`

> *Como usuarix quiero poder votar el video actual*

### Actores

+ Usuarix anónimo `ACT-00`
+ Usuarix anónimo `ACT-01`
+ Usuarix anónimo `ACT-02`

### Descripción del escenario

`ACT-00`, `ACT-01` y `ACT-02` se encuentran en la misma sala. `ACT-00` presiona uno de los dos botones para votar el video y todos los actores, incluso `ACT-00`, observan que alguien realizó una acción de voto.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala.
2. `ACT-01` ingresa a la misma sala.
3. `ACT-02` ingresa a la misma sala.
4. `ACT-00` presiona el botón de voto positivo.
5. `ACT-00` observa una animación que refleja su voto positivo.
6. `ACT-01` y `ACT-02` observan la misma animación.

### Flujos secundarios

1. `ACT-00` ingresa a una sala.
2. `ACT-01` ingresa a la misma sala.
3. `ACT-02` ingresa a la misma sala.
4. `ACT-00` presiona el botón de voto negativo.
5. `ACT-00` observa una animación que refleja su voto negativo.
6. `ACT-01` y `ACT-02` observan la misma animación.
