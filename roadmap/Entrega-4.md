# Roadmap - Entrega 4

# Arquitectura

<p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-4-architecture-diagram.png" alt="Diagrama de arquitectura" />
</p>

Esta entrega contiene actualizaciones de toda índole: mejoras de interfaz de usuarix, refactors de servicios y nuevas funcionalidades.

Para poder describir las nuevas funcionalidades es conveniente repasar el refactor del servicio de mensajería.

## Servicio de mensajería

Hasta el momento, los mensajes del chat se enviaban y recibían entre los procesos designados a los socket de cada cliente conectado al proceso central de la aplicación. Lejos de ser un servicio se trataba de recibo y broadcast de mensajes para actualizar la lista de mensajes de cada socket. Esta solución *rústica* impide que el servicio de mensajería escale y permita que otros procesos envíen mensajes sin adentrarse en un caos de publicaciones y subscripciones a canales. Por ello se llevó a cabo la implementación de un proceso que sea capaz de crear, obtener y eliminar procesos de mensajería por sala. En este sentido, al momento de su creación, cada sala cuenta con un servicio de mensajería exclusivo.

Este servicio implementa una interfaz para crear mensajes de usuario, mensajes con noticias sobre un video y mensajes con noticias o leyendas sobre la votación de usuarixs. El servicio está compuesto por:

+ Proceso supervisor de procesos de mensajería, `ChatSupervisor`, encargado de crear, obtener y finalizar procesos de tipo `ChatServer`.
+ Servidores de mensajería específicos por sala, `ChatServer`, encargado de recibir pedidos, crear las estructuras de dominio y realizar el broadcast a los canales correspondientes.
+ Modelo de dominio `Message`, encargado de crear tipos específicos de estructuras de mensaje y crear la narración de los mensajes.

## Mensajes de video y puntaje

La implementación del servicio de mensajería permite facilmente agregar y testear nuevos tipos de mensaje, tan solo implementado una nueva interfaz de cliente y nuevos tipos de mensaje `Message`. En éste caso se implementaron las estructuras:

+ `%Chat.Message.Video{}`, encargada de crear y narrar mensajes de video. Por ejemplo: *un video comienza*, *un video finaliza*, *un video es agregado por x usuarix*.
+ `%Chat.Message.Score{}`, define y narra mensajes que representan la votación de videos por parte de usuarixs. Por ejemplo: *usuarix vota positivamente un video y el resultado total es positivo (mayor a 0)*, *usuarix vota positivamente y el resultado total es negativo (menor o igual a 0)*, *usuarix vota negativamente y el resultado total es positivo (mayor a 0)*, *usuarix vota negativamente y el resultado total es negativo (menor o igual a 0)*.

## Mejoras de interfaz de usuarix

+ Lista de canciones: indicador de *siguiente video* en el primer video de la lista.
+ Lista de salas: reificación del listado de salas en tarjetas, con indicadores del estado de la sala: *no hay nadie en la sala*, *título del video actual en reproducción*.
+ Ecualizador animado en la barra inferior que representa el video actual en reproducción.
+ Tooltips en las acciones que representen la acción que se dispara al presionar un botón.
+ Las ventanas modales de búsqueda y registro ahora se visualizan cerca del botón que las dispara, de ésta forma la navegación del usuario dismuniye en comparación con la antigua disposición en el borde superior de la pantalla.

## Refactors generales

+ Los usuarios ahora pueden votar por única vez durante un video. Una vez que votan, el botón aparece deshabilitado y el servidor de rondas rechaza los pedidos de voto. Anteriormente los votos eran ilimitados.
+ Los mensajes de chat se envían a través de un servicio en lugar de utilizar los procesos exclusivos para cada sesión de cliente.

## Nuevas funcionalidades

+ Servicio de chat
+ Alerta de *conectando con servidor* ante pérdidas de conexión.
+ Creación de salas

# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="500px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-4-use-cases.png" alt="Diagrama de casos de uso" />
</p>

## `CU-07`

> *Como usuarix quiero saber si se perdió la conexión*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` ingresa al sitio web. Por alguna razón el navegador pierde la conexión con el servidor y `ACT-00` visualiza un mensaje de alerta.

### Secuencia de interacciones

1. `ACT-00` ingresa a la homepage del sitio.
2. El servidor deja de responder
3. `ACT-00` observa un mensaje de alerta que representa la carga del sitio en progreso.

## `CU-08` (actualización)

> *Como usuarix quiero poder votar el video actual*

### Actores

+ Usuarix anónimx `ACT-00`
+ Usuarix anónimx `ACT-01`
+ Usuarix anónimx `ACT-02`

### Descripción del escenario

`ACT-00`, `ACT-01` y `ACT-02` se encuentran en la misma sala. `ACT-00` presiona uno de los dos botones para votar el video y todos los actores, incluso `ACT-00`, observan que alguien realizó una acción de voto.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala.
2. `ACT-01` ingresa a la misma sala.
3. `ACT-02` ingresa a la misma sala.
4. `ACT-00` presiona el botón de voto positivo.
5. `ACT-00` observa una animación que refleja su voto positivo.
6. `ACT-01` y `ACT-02` observan la misma animación.
7. `ACT-00`, `ACT-01` y `ACT-02` observan un mensaje de chat que representa la acción realizada por `ACT-00`.
8. `ACT-00` observa que lso botones de votación ahora se encuentran deshabilitados.

## `CU-09`

> *Como usuarix quiero ver los videos que se reproducen en las salas*

### Actores

+ Usuarix anónimx `ACT-00`
+ Usuarix anónimx `ACT-01`

### Descripción del escenario

`ACT-01` ingresa a la homepage, observa que en una sala hay alguien conectadx y un video se está reproduciendo.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala con videos y uno de éstos comienza a reproducirse.
2. `ACT-01` ingresa a la homepage donde se encuentra el listado de salas.
3. `ACT-01` observa que en una de las salas hay 1 persona conectada y el título del video que se está reproduciendo en ella.

## `CU-10`

> *Como usuarix quiero crear una sala*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` ingresa a la homepage, presiona un botón para crear una sala, completa el formulario y es redirigidx a la nueva sala.

### Secuencia de interacciones

1. `ACT-00` ingresa a la homepage.
2. `ACT-00` presiona el botón para crear una sala.
3. `ACT-00` completa el formulario de creación con nombre e identificaor de dirección de url (slug) y presiona el botón crear.
4. `ACT-00` es redirigidx a la nueva sala.

## `CU-11`

> *Como usuarix quiero recibir notificaciones cuando un video comienza*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` ingresa a una sala, agrega una canción y cuando ésta comienza una notificacion aparece en su escritorio.

### Secuencia de interacciones

> Precondición: `ACT-00` tiene las notificaciones del navegador activadas

1. `ACT-00` ingresa a una sala.
2. `ACT-00` agrega una canción y espera unos segundos.
3. La canción comienza y `ACT-00` recibe una notificación con el nombre de la canción que está sonando.

---

Diapositivas de la presentación:

+ [Diapositivas](https://github.com/dj-rumble/dj-rumble-assets/blob/main/Entrega-4-Slides.pdf)
