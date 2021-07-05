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

# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="500px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-4-use-cases.png" alt="Diagrama de casos de uso" />
</p>

