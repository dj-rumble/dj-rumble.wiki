# Stack Tecnológico

+ [Elixir](https://elixir-lang.org/)
+ [Phoenix Framework](https://www.phoenixframework.org/)
+ [PostgreSql](https://www.postgresql.org/)
+ [Javascript](https://www.javascript.com/)
+ [TailwindCss](https://tailwindcss.com/)

## Elixir

[Elixir](https://hexdocs.pm/elixir/Kernel.html#content) es un lenguaje de programación funcional, basado en el modelo de actor de [Erlang](https://www.brianstorti.com/the-actor-model/), construído para facilitar el desarrollo de aplicaciones concurrentes. Una de las principales características radica en la facilidad para manejar de forma eficiente gran cantidad de tráfico en tiempo real.

Si bien éste caso de uso no presenta escenarios de ésta índole, [Elixir](https://hexdocs.pm/elixir/Kernel.html#content) frece una baja curva de aprendizaje en relación con los objetivos de éste trabajo. Se espera poder trabajar con procesos de forma sincrónica y asincrónica, iniciar y finalizar tareas independientes a los procesos principales e interactuar entre sesiones en tiempo real. El concepto de GenServer es la principal motivación en la implementación de éstos procesos capaces de enviar y recibir mensajes sincrónicos y/o asincrónicos.

## Phoenix Framework

Utilizando el framework [Phoenix](https://hexdocs.pm/phoenix/overview.html), las herramientas para enviar mensajes directos o broadcasting vienen dadas y pueden incorporarse con facilidad en los [`GenServer`](https://hexdocs.pm/elixir/1.12/GenServer.html) de [Elixir](https://hexdocs.pm/elixir/Kernel.html#content). De ésta manera, cualquier proceso podrá comunicarse con otros componentes del sistema a través de canales con publicaciones y subscripciones.

Mientras que otros lenguajes proponen tareas programadas, comunicación entre sockets e integración con un cliente web a través de librerías de terceros, el ecosistema de [Phoenix](https://hexdocs.pm/phoenix/overview.html) permite contar con ese stack tecnológico desde la creación del esqueleto del proyecto e incluso provee una [línea de comandos interactiva](https://hexdocs.pm/phoenix/up_and_running.html) para la creación y administración de módulos, esquemas relacionales de bases de datos, formateo y análisis de código, testing, entre otras características.

## PostgreSql

Junto con el stack tecnológico mencionado anteriormente, [Phoenix](https://hexdocs.pm/phoenix/overview.html) provee una interfaz con bases de datos relacionales de Postgres a través del módulo [Ecto](https://hexdocs.pm/ecto/Ecto.html). Desde la línea de comandos es posible crear modelos y repositorios con funciones que interactúan de forma atómica con las tablas.

## Javascript

El cliente web es una distribución de algunos pocos módulos de [Node](https://nodejs.org/es/). [Phoenix](https://hexdocs.pm/phoenix/overview.html) provee un esqueleto para conectar un cliente web y el servidor a través de websockets. La escalabilidad de componentes web se puede lograr mediante los [Hooks de Phoenix](https://hexdocs.pm/phoenix_live_view/js-interop.html). El concepto de hook se puede relacionar a los ya conocidos componentes de React o Vue donde existe la definición de ciclos de vida donde los componentes se montan en el DOM, se actualizan y se descartan.

Los hooks son la propuesta de [Phoenix](https://hexdocs.pm/phoenix/overview.html) para interoperar facilmente entre los procesos [LiveView](https://hexdocs.pm/phoenix_live_view/Phoenix.LiveView.html), desde los cuales es posible enviar y recibir mensajes sincrónicos o asincrónicos.

## TailwindCss

[Tailwind](https://tailwindcss.com/) es una librería de rápido prototipado que cuenta con una gran cantidad de clases predefinidas para estilizar componentes web, tanto del lado cliente como en estrategias de renderizado de servidor. Si bien cuenta con herramientas de animación y transformación, la verdad es que éstas son limitadas.

Esta librería colaborará para prototipar la disposición de elementos gráficos, tamaños y color de fuente.
