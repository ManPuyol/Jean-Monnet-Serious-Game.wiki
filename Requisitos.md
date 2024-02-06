El propósito de la aplicación es ofrecer una herramienta educativa y lúdica para los estudiantes de la  [Cátedra Jean Monnet de Política, Comunicaciones y Sociedad de la Información](https://www.uneatlantico.es/escuela-politecnica-superior/catedra-jean-monnet-politica-comunicaciones-y-sociedad-informacion#group-plan-de-estudios) . La aplicación pretende facilitar el aprendizaje y la evaluación de los contenidos de la cátedra mediante cuestionarios interactivos a los alumnos de instituto. La aplicación ofrecera hacer preguntas de opción múltiple y preguntas de verdadero o falso. 

La aplicación abarca los módulos de la cátedra, algunos de estos son: 
- Las Telecomunicaciones
- La Dimensión Histórica de la Unión Europea en su correspondencia con la articulación de la política de telecomunicaciones (1957-2020)
- El Marco Jurídico de la Unión Europea y su traslación de la trayectoria de la Política de Telecomunicaciones.
## Requisitos funcionales

- El usuario debe poder registrarse e iniciar sesión con su correo electrónico y contraseña, o con su cuenta de Google o Facebook.
- El usuario debe poder ver los módulos y temas disponibles, y seleccionar el que quiera estudiar.
- El usuario debe poder tomar cuestionarios con preguntas y respuestas relacionadas con el tema seleccionado. El número y el tipo de preguntas deben variar según el nivel de dificultad del tema y el rendimiento previo del usuario.
- El usuario debe poder responder a las preguntas del quiz, seleccionando una de las opciones posibles, marcando verdadero o falso.
- El sistema debe validar las respuestas del usuario, y mostrarle si ha acertado o no, y por qué. El sistema debe asignar una puntuación al usuario según el número de aciertos, el tiempo empleado, y el nivel de dificultad.
- El usuario debe poder ver su progreso y nivel en cada módulo y tema, y compararlo con el de otros usuarios.
- El sistema debe otorgar insignias y recompensas al usuario según su rendimiento y participación en la aplicación.

## Requisitos no funcionales

- El sistema debe ser compatible con los principales sistemas operativos móviles, como Android e iOS, y con los principales navegadores web, como Chrome, Firefox, y Safari.
- El sistema debe garantizar la seguridad y la privacidad de los datos de los usuarios, utilizando protocolos de cifrado, autenticación, y autorización.
- El sistema debe tener una interfaz de usuario intuitiva, atractiva, y accesible.
- El sistema debe tener un alto rendimiento, minimizando el tiempo de carga, el consumo de recursos, y los errores.

## Extras

### Modo historia

Este extra consiste en ofrecer al usuario una experiencia de aprendizaje más inmersiva y divertida, mediante la narración de historias relacionadas con los temas de la cátedra. El usuario podrá entrar en una “conversación” tipo chat con un personaje ficticio, que le planteará un problema y le hará preguntas para resolverlo. 

El usuario tendrá una serie de opciones para responder, y la historia continuará dependiendo de las respuestas del usuario. Cada historia tendrá un objetivo de aprendizaje, una trama, y un desenlace. Cada tema tendrá al menos una historia, y se desbloquearán a medida que el usuario avance por los temas. 

Los requisitos funcionales de este extra son los siguientes:
- El usuario debe poder acceder al modo historia desde el menú principal de la aplicación, o desde el tema correspondiente.
- El usuario debe poder ver las historias disponibles para cada tema, y seleccionar la que quiera jugar.
- El sistema debe mostrar al usuario una introducción a la historia, con el título, el personaje, el problema, y el objetivo de aprendizaje.
- El sistema debe iniciar una “conversación” tipo chat con el usuario, usando una interfaz similar a la de una aplicación de mensajería. El sistema debe mostrar el nombre y la foto del personaje, y el texto de la pregunta o el comentario que le hace al usuario.
- El usuario debe poder responder a las preguntas o comentarios del personaje, seleccionando una de las opciones que le ofrece el sistema. El sistema debe mostrar la opción seleccionada por el usuario, y la reacción del personaje.
- El sistema debe llevar un control del estado de la historia, y variar el desarrollo y el final de la misma según las respuestas del usuario.
- El sistema debe mostrar al usuario el final de la historia, con una retroalimentación sobre su rendimiento, una puntuación, y una insignia o recompensa si la ha completado con éxito.
### Amigos

Este extra consiste en permitir al usuario interactuar con otros usuarios de la aplicación, y crear una comunidad de aprendizaje. El usuario podrá agregar amigos, ver su progreso. 

Los requisitos funcionales de este extra son los siguientes:
- El usuario debe poder buscar a otros usuarios por su nombre o correo electrónico.
- El usuario debe poder enviar una solicitud de amistad a otro usuario, y aceptar o rechazar las solicitudes que reciba.
- El usuario debe poder ver la lista de sus amigos, y acceder a su perfil, donde podrá ver su nombre, foto, nivel, progreso, insignias, y recompensas.
- El usuario debe poder bloquear o eliminar a otro usuario de su lista de amigos, si lo desea.
### Modo duelo

Este extra consiste en ofrecer al usuario la posibilidad de competir con sus amigos o con otros usuarios en un quiz en tiempo real, al estilo de Kahoot. El usuario podrá crear o unirse a una sala de duelo, donde se enfrentará a otros usuarios en un quiz sobre un tema elegido. El usuario podrá ver su posición en el ranking, y ganar puntos o perderlos según su rendimiento.

Los requisitos funcionales de este extra son los siguientes:
    - El usuario debe poder acceder al modo duelo desde el menú principal de la aplicación, o desde el modo amigos.
    - El usuario debe poder crear una sala de duelo, donde podrá elegir el tema, el número y el tipo de preguntas, y el tiempo límite para responder. El usuario podrá invitar a sus amigos o a otros usuarios a unirse a la sala, o dejarla abierta al público.
    - El usuario debe poder unirse a una sala de duelo creada por otro usuario, si hay plazas disponibles y cumple los requisitos de nivel y tema.
    - El sistema debe iniciar el duelo cuando haya un número mínimo de usuarios en la sala, o cuando el creador de la sala lo indique. El sistema debe mostrar a los usuarios las preguntas y las opciones de respuesta, y el tiempo restante para responder.
    * Modo historia. En la que se desarrolla una historia y el usuario tiene la capacidad de interactuar directamente sobre ella, con una estructura similar a:
<br>

![](https://github.com/ManPuyol/Jean-Monet-Serious-Game/blob/main/out/Dani/modoHistoria/Historia.png)

<br>

* Resumen de la cuenta. Un esquema de la cuenta, mostrando gráficamente los distintos avances en las distintas asignaturas/unidades didácticas/tema.
<br>

* Modo difícil. Test extras que se podrían añadir con complicaciones suplementarias, tales como contador de tiempo, preguntas más "difíciles"... etc.
<br>

* Desafíos semanales
<br>

* Amigos
<br>

* Modo duelo (?)


    - El usuario debe poder responder a las preguntas del duelo, seleccionando una de las opciones posibles. El sistema debe validar las respuestas de los usuarios, y asignarles puntos según el número de aciertos, el tiempo empleado, y el nivel de dificultad.
    - El sistema debe mostrar a los usuarios el ranking de la sala, con la posición, el nombre, la foto, y los puntos de cada usuario. El sistema debe actualizar el ranking después de cada pregunta, y mostrar el ganador al final del duelo.

