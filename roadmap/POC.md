# Arquitectura

DjRumble es un proyecto pensado para correr en navegadores web. El cliente de javascript envía y recibe eventos y respuestas con la a través de la librería Phoenix Framework y ésta, a su vez, interactúa con sockets del servidor para recibir o devolver información.

El servidor de Elixir está configurado para persistir información a través de una base de datos de Postgres.

<p style="text-align: center">
  <img height="400px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/diagram.png" alt="Diagrama de arquitectura" />
</p>

# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="150px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/poc-use-cases.png" alt="Diagrama de casos de uso" />
</p>

## `CU-00`

> *Como usuarix quiero entrar a una sala para poder ver un video.*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` ingresa a una sala mediante una url.

### Secuencia de interacciones

1. `ACT-00` ingresa una url mediante el navegador web.
2. El servidor comprueba que la url corresponda a una sala válida e inicia la conexión con el cliente web.
3. El cliente web recibe la respuesta del servidor, renderiza el contenido y reproduce el video correspondiente.

### Flujos secundarios

1. Si la sala ingresada mediante url no es válida, el cliente web es redireccionado a una página de error.

## `CU-01`

> *Como usuario quiero un listado en la pantalla para poder ver lxs usuarixs conectadxs.*

### Actores

+ Usuarix anónimx `ACT-00`
+ Usuarix anónimx `ACT-01`

### Descripción del escenario

`ACT-00` ingresa a una sala mediante una url. Luego, `ACT-01` ingresa a la misma sala, utilizando la misma url. Ambxs observan un listado de usuarixs que muestra que ambxs están conectadxs en la misma sala.

### Secuencia de interacciones

1. `ACT-00` ingresa una url válida mediante el navegador web y observa un listado vacío de usaurixs conectados.
2. `ACT-01` ingresa la misma url mediante el navegador web y observa un listado con dos usuarixs conectados.
3. `ACT-00`, que ya se encontraba conectadx, observa un listado con dos usuarixs conectados.
