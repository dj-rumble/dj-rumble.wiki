# Arquitectura

<p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-2-architecture-diagram.png" alt="Diagrama de arquitectura" />
</p>

Esta entrega contiene funcionalidades nuevas y mejoras sobre funcionalidades anteriores. Las funcionalidades nuevas están representadas en los casos de uso que se detallan a continuación. Por otro lado, las mejoras presentan cambios en la forma en que algunos componentes se visualizan. También se agregan mejoras que involucran restricciones de acciones para usuarix no registradxs.

Una de las funcionalidades nuevas es la determinación de resultado de uan ronda. Durante la reproducción de un video, las cuentas de usuarix registradas podrán votar positiva o negativamente. Este puntaje determinará el resultado de ronda para la cuenta que agregó ese video:

+ Si los puntos son mayores a cero `0`, entonces los videos que esa cuenta haya agregado en la sala pasaran al principio de la lista, pudiendo así reproducirse más canciones elegidas por éstx Dj.
+ Por el contrario, si los puntos son iguales o menores a cero `0`, entonces los videos que esa cuenta haya agregado en la sala pasarán al final de la lista, de manera que ahora los videos que otras cuentas agregaron pasen al frente de la lista.

La primer mejora visual se observa en el listado de usaurixs conectados. En lugar de utilizar un listado vertical se decide aprovechar el espacio para enumerar los nombres de usaurix, uno al lado del otro. Se conserva la distinción de ***mi usaurix*** utilizando un color distintivo del resto.

Por otro lado, se puede observar que los elementos visuales que representan la ronda actual y el puntaje fueron reubicados hacia la parte inferior de la pantalla. La idea es concentrar toda interacción en un mismo lugar y de forma que no obstruya la reproducción de videos. Los íconos de votación se reemplazaron por elementos `svg` y la familia de fuentes de **DjRumble** se asignó al puntaje.

El nombre de cuenta de usuarix se agregó en el detalle de la ronda actual. De la misma manera se observa el nombre de usuarix que agregó los videos que se encuentran en la cola de videos.

Se ajustaron estilos en el botón de búsqueda y, respetando la misma identidad se creó un botón nuevo para disparar animaciones entre lxs espectadorxs. Este nuevo botón representa una de las nuevas funcionalidades.

Al finalizar una ronda, si el puntaje es mayor a cero, la animación se activará para todxs lxs participantes de la sala. También es posible ejecutarla de forma manual, mediante el botón rosado, una vez cada 3 segundos.



# Casos de Uso

<p style="text-align: left; padding-bottom: 5px; padding-top: 5px">
  <img height="500px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/entrega-3-use-cases.png" alt="Diagrama de casos de uso" />
</p>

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

## `CU-06`

> *Como usuarix puedo accionar animaciones desde un botón*

### Actores

+ Usuarix anónimo `ACT-00`
+ Usuarix anónimo `ACT-01`

### Descripción del escenario

`ACT-00` ingresa a una sala, presiona un botón y una animación capta su atención y la de `ACT-01` en la pantalla.

### Secuencia de interacciones

1. `ACT-00` ingresa a una sala
2. `ACT-01` ingresa a una sala
3. `ACT-00` presiona un botón de color rosa
4. `ACT-00` y `ACT-01` observan que una animación en forma de lluvia de papelitos aparece, ocupando casi la totalidad de la pantalla.
