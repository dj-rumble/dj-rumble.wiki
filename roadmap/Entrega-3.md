# Arquitectura

<!-- <p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-3-architecture-diagram.png" alt="Diagrama de arquitectura" />
</p> -->

Esta entrega contiene funcionalidades nuevas y mejoras sobre funcionalidades anteriores. Las funcionalidades nuevas están representadas en los casos de uso que se detallan a continuación. Por otro lado, las mejoras presentan cambios en la forma en que algunos componentes se visualizan. También se agregan mejoras que involucran cambios en los permisos de cuentas de usuarix.

La primer mejora visual se observa en el listado de usaurixs conectados. En lugar de utilizar un listado vertical se decide aprovechar el espacio para enumerar los nombres de usaurix, uno al lado del otro. Se conserva la distinción de ***mi usaurix*** utilizando un color distintivo del resto.

Entre las funcionalidades nuevas podemos encontrar el nombre de cuenta de usuarix en el detalle de la ronda actual. Además del nombre del video podemos distinguir la cuenta que agregó esa ronda.

# Casos de Uso

<!-- <p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="500px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-3-use-cases.png" alt="Diagrama de arquitectura" />
</p> -->

## `CU-05`

> *Como usuarix quiero saber qué usuarix creó la ronda actual*

### Actores

+ Usuarix anónimx `ACT-00`

### Descripción del escenario

`ACT-00` ingresa a una sala y un video se está reproduciendo. `ACT-00` observa el nombre de usuarix de la cuenta que agregó el video en la ronda actual.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala donde un video se está reproduciendo.
2. `ACT-00` observa que la ronda actual informa el nombre de usuarix de la cuenta que agregó la ronda actual.

### Flujos secundarios

+ Usuarix registrado `ACT-00`

1. `ACT-00` ingresa a una sala sin rondas.
2. `ACT-00` busca un video `VID-00` y lo agrega a la lista.
3. La ronda comienza con `VID-00` y en un cuadro se refleja el nombre del video y el nombre de usuarix de `ACT-00`.
