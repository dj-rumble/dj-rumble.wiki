# Arquitectura

<p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-1-architecture-dragram.png" alt="Diagrama de arquitectura" />
</p>

Esta entrega integra vistas estáticas correspondientes a la gestión de cuentas de usuarix, los controladores de éstas vistas y nuevos modelos que representan cuentas de usuarix y tokens de acceso.

En éste diagrama se observa la colaboración entre cliente y servidor mediante dos estrategias distintas: websockets y pedidos a través del protocolo HTTP. Las vistas de autenticación, registro, recupero de contraseña son estáticas. Toda interacción entre cliente y servidor se ve intervenida por controladores de registro, autenticación, recupero de contraseña y edición de información de usuario. Los controladores validan los argumentos de cada pedido, interactúa con los modelos mediante repositorios y finalmente se persiste en las tablas correspondientes de la base de datos.

Por otro lado, las vistas dinámicas siguen interactuando de la misma forma que antes, mediante subscripciones y mensajes de sockets entre cliente y servidor. Cada Live View se puede comprender como un proceso dedicado para cada cliente que estableció una conexión por socket. Estos procesos permiten la transmisión y entrega de directa de información entre ambas partes: listado de salas, listado de videos dentro de una sala, búsquedas dinámicas a través de formularios, eventos de click.

En esta entrega las vistas dinámicas o Live Views interactúan directamente con los repositorios de salas, videos y la relación entre éstos. En próximas entregas, los procesos dedicados de cada vista dinámica deberán interactuar con otros procesos específicos que tendrán acceso a módulos específicos del dominio. De ésta manera se logra un primer acercamiento a la misión de minimizar la carga de responsabilidad de las vistas dinámicas y poder así elaborar módulos específicos con tareas puntuales y minimizar interacciones con múltiples repositorios.

# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="300px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-1-use-cases.png" alt="Diagrama de arquitectura" />
</p>

## `CU-02`

> *Como usuario quiero poder agregar videos en una sala*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` realiza una búsqueda por palabras, obtiene una lista de resultados y elige uno de los elementos para agregarlo a la lista.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala desde la pantalla principal.
2. Luego, ingresa el nombre de una canción en el formulario de búsqueda y presiona `Enter`.
3. `ACT-00` observa un listado de videos y hace click en uno de ellos.
4. El video se agrega a la lista de videos de la sala.

## `CU-03`

> *Como usuarix quiero registrarme en la plataforma*

### Actores

+ Usuarix anónimo `ACT-00`

### Descripción del escenario

`ACT-00` ingresa un nombre de usuarix, su e-mail y una contraseña en un formulario. Luego, hace click en el botón registrar y automáticamente accede al sistema con su cuenta.

### Secuencia de interacciones

1. `ACT-00` ingresa a la pantalla principal y hace click en el hipervínculo `Sign up`.
2. Ingresa un nombre de usuarix que no existe en el sistema.
3. Ingresa su email.
4. Ingresa una contraseña de mas de 6 caracteres.
5. Hace click en el botón `Register`.
6. `ACT-00` es redirigido a la pantalla principal y observa una notificación que indica que la cuenta se ha creado satisfactoriamente.

### Flujos secundarios

1. Si el nombre de usuarix ingresado ya existe, al realizar click en `Register` el formulario indicará que el nombre de usuarix no se encuentra disponible.
2. Si el email ingresado ya existe, al realizar click en `Register` el formulario indicará que el email no se encuentra disponible.
3. Si la contraseña ingresada es demasiado corta, al realizar click en `Register` el formulario le indicará las características de una contraseña válida.