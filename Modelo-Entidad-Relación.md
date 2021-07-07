# Modelo Entidad Relación

<p style="text-align: center">
  <img height="600px" src="https://github.com/dj-rumble/dj-rumble/wiki/roadmap/Entity_Relation_Diagram_no_bg.png" alt="Diagrama de arquitectura" />
</p>

*El presente diagrama representa el modelo de base de datos del sistema. El dominio consta de 7 tablas, de las cuales 3 colaboran a estructurar modelos de entidades, 3 representan relaciones con los modelos y 1 tabla mantiene el estado de las migraciones. A continuación una breve descripción de cada una de ellas.*

## Users

La tabla `users` representa el modelo de usuario. Consta de los campos `nombre de usuario`, `email` y `hashed_password` como cadenas de caracteres, campos `timestamps` de creación y actualización y un campo `id` autoincremental.

## Users Tokens

La tabla `users_tokens` representa un modelo que surge de la necesidad de mantener tokens de autorización para una entidad del modelo `users`. Consta de clave foránea `user_id`, un arreglo de bytes `token`, los campos `context` y `sent_to` como cadenas de caracteres que representan el estado de persistencia de `token` y timestamp de creación `inserted_at`.

El campo `context` representa la categoría del token mediante alguna de las opciones `reset_password`, `confirm` password, `session` (autenticación) y `change:<email>` para las actualizaciones de contraseña.

El campo `sent_to` representa el email donde se ha enviado un correo de confirmación.

La tabla `users_tokens` se relaciona de forma `one_to_one` con `users`, mediante el campo `user_id`.

## Rooms

La tabla `rooms` representa el modelo de sala. Consta de los campos `name` y `slug`, ambos cadenas de caracteres, donde `name` es simplemente un nombre de sala y `slug` la ruta a una sala, `id` un identificador unívoco autoincremental y `timestamps` de creación y actualización.

## Users Rooms

La tabla `users_rooms` representa la propiedad de una entidad `users` sobre una entidad `rooms`, mediante una relación `many_to_many`.

**Trabajo futuro:** a través de ésta relación podrían representarse permisos,acciones o propiedades particulares de una entidad `users` sobre una entidad `rooms`.

## Videos

La tabla `videos` representa el modelo de video. Consta de los campos `video_id`, `title`, `description`, `channel_title`, `img_url`, `img_height`, `img_width`, todos cadenas de caracteres, `timestamps` de creación y actualización y `id` un identificador unívoco y autoincremental.

+ `video_id` representa la identificación unívoca de un video en el ecosistema de YouTube.
+ `title` es el título del video, provisto por YouTube.
+ `description` es la descripción del video, provista por YouTube.
+ `channel_title` brinda información acerca del canal de YouTube, provisto también por la plataforma.
+ `img_url` es la ruta a una imagen tipo miniatura, provista por YouTube.
+ `img_height` e `img_width` representan el alto y ancho de la imagen miniatura, provistas por YouTube.

## Users Rooms Videos

La tabla `users_rooms_videos` consta de 3 claves foráneas `room_id`, `user_id`, `video_id` y `timestamps` de creación y actualización. Esta relación representa la propiedad de una entidad `users` sobre una entidad `video` para una entidad `rooms` en particular. Por ejemplo: `u` usuarix agrega `v` video en una sala `r`. De ésta manera conocemos la entidad responsable de que `v` video exista en el sistema.

**Trabajo futuro:** eventualmente éste sería un espacio adecuado para establecer los puntajes finales de `v` video en una sala `r` o bien diseñar un modelo ranking que permita realizar la persistencia de forma ordenada.

## Schema Migrations

Simplemente la tabla por defecto que mantiene el estado de las migraciones en un momento dado.
