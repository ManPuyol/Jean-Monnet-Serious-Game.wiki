El propósito de la aplicación es ofrecer una herramienta educativa y lúdica para los estudiantes de la  [Cátedra Jean Monnet de Política, Comunicaciones y Sociedad de la Información](https://www.uneatlantico.es/escuela-politecnica-superior/catedra-jean-monnet-politica-comunicaciones-y-sociedad-informacion#group-plan-de-estudios) . La aplicación pretende facilitar el aprendizaje y la evaluación de los contenidos de la cátedra mediante cuestionarios interactivos a los alumnos de instituto. La aplicación ofrecera hacer preguntas de opción múltiple y preguntas de verdadero o falso. 

La aplicación abarca los módulos de la cátedra, algunos de estos son: 
- Las Telecomunicaciones
- La Dimensión Histórica de la Unión Europea en su correspondencia con la articulación de la política de telecomunicaciones (1957-2020)
- El Marco Jurídico de la Unión Europea y su traslación de la trayectoria de la Política de Telecomunicaciones.
## Requisitos funcionales

- El usuario debe poder registrarse e iniciar sesión
- El usuario debe poder ver los módulos y temas disponibles, y seleccionar el que quiera estudiar.
- El usuario debe poder tomar cuestionarios con preguntas y respuestas relacionadas con el tema seleccionado. El número y el tipo de preguntas deben variar según el nivel de dificultad del tema y el rendimiento previo del usuario.
- El usuario debe poder responder a las preguntas del cuestionario, seleccionando una de las opciones posibles, marcando verdadero o falso.
- El sistema debe validar las respuestas del usuario, y mostrarle si ha acertado o no, y por qué. El sistema debe asignar una puntuación al usuario según el número de aciertos, el tiempo empleado, y el nivel de dificultad.
- El usuario debe poder ver su progreso y nivel en cada módulo y tema, y compararlo con el de otros usuarios.
- El sistema debe otorgar insignias y recompensas al usuario según su rendimiento y participación en la aplicación.

## Requisitos no funcionales

- El sistema debe ser compatible con los principales sistemas operativos móviles, como Android e iOS, y con los principales navegadores web, como Chrome, Firefox, y Safari.
- El sistema debe garantizar la seguridad y la privacidad de los datos de los usuarios, utilizando protocolos de cifrado, autenticación, y autorización.
- El sistema debe tener una interfaz de usuario intuitiva, atractiva, y accesible.
- El sistema debe tener un alto rendimiento, minimizando el tiempo de carga, el consumo de recursos, y los errores.

## Extras 

### Modo historia 📜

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

```mermaid
    graph TD
    subgraph Historia
        IntroduccionHistoria --> PrimeraBifurcacion
        PrimeraBifurcacion --> choice1
        choice1 -->|CaminoA| Respuesta1
        choice1 -->|CaminoB| Respuesta2

        Respuesta1 --> SegundaBifurcacion
        SegundaBifurcacion --> choice2
        choice2 -->|CaminoA| Respuesta1.1
        choice2 -->|CaminoB| Respuesta1.2

        Respuesta2 --> TerceraBifurcacion
        TerceraBifurcacion --> choice3
        choice3 -->|CaminoA| Respuesta2.1
        choice3 -->|CaminoB| Respuesta2.2

        Respuesta1.1 --> FinalIncorrecto
        Respuesta1.2 --> FinalIncorrecto
        Respuesta2.1 --> FinalIncorrecto
        Respuesta2.2 --> FinalCorrecto
    end
```
### Amigos 👥

Este extra consiste en permitir al usuario interactuar con otros usuarios de la aplicación, y crear una comunidad de aprendizaje. El usuario podrá agregar amigos, ver su progreso. 

Los requisitos funcionales de este extra son los siguientes:
- El usuario debe poder buscar a otros usuarios por su nombre o correo electrónico.
- El usuario debe poder enviar una solicitud de amistad a otro usuario, y aceptar o rechazar las solicitudes que reciba.
- El usuario debe poder ver la lista de sus amigos, y acceder a su perfil, donde podrá ver su nombre, foto, nivel, progreso, insignias, y recompensas.
- El usuario debe poder bloquear o eliminar a otro usuario de su lista de amigos, si lo desea.

### Modo difícil 🔥
Este extra consiste en ofrecer al usuario un mayor reto y una mayor recompensa al realizar los cuestionarios. El usuario podrá activar el modo difícil y tendrá que enfrentarse a complicaciones suplementarias, tales como un contador de tiempo, preguntas más "difíciles", o penalizaciones por errores. El usuario podrá ganar más puntos o insignias si completa el cuestionario en modo difícil. 

Los requisitos funcionales de este extra son los siguientes:
- El usuario debe poder activar o desactivar el modo difícil desde el menú de opciones del cuestionario, o desde el perfil de usuario.

- El sistema debe aplicar las complicaciones suplementarias al cuestionario según el modo difícil esté activado o no. Las complicaciones suplementarias pueden ser:

    - Un contador de tiempo que limite el tiempo disponible para responder a cada pregunta. El tiempo puede variar según el tipo y la dificultad de la pregunta.

    - Preguntas más "difíciles" que impliquen un mayor nivel de conocimiento, razonamiento, o memoria. El sistema debe usar las respuestas de otros alumnos para conocer cuáles de las preguntas han sido respondidas erróneamente más veces.

    - Penalizaciones por errores que resten puntos al usuario por cada respuesta incorrecta. La penalización puede variar según el tipo y la dificultad de la pregunta.

    - El sistema debe asignar más puntos o insignias al usuario si completa el cuestionario en modo difícil, teniendo en cuenta el número de aciertos, el tiempo empleado, y el nivel de dificultad.

### Desafíos semanales
Este extra consiste en ofrecer al usuario una motivación extra para seguir aprendiendo y practicando con la aplicación. El sistema propondrá al usuario un desafío semanal, que consistirá en un cuestionario especial sobre un tema de actualidad o de interés relacionado con la cátedra. El usuario podrá participar en el desafío semanal, y competir con otros usuarios por obtener la mejor puntuación. El usuario podrá ganar puntos o insignias especiales si completa el desafío semanal. Los requisitos funcionales de este extra son los siguientes:

- El sistema debe generar un cuestionario especial para el desafío semanal. El cuestionario especial debe tener un número y un tipo de preguntas diferentes a los cuestionarios normales, y un nivel de dificultad mayor.

- El sistema debe mostrar al usuario el desafío semanal desde el menú principal de la aplicación, o desde el modo amigos. El sistema debe indicar el tema, el número y el tipo de preguntas, el tiempo límite, y la recompensa del desafío semanal.

- El usuario debe poder participar en el desafío semanal, respondiendo a las preguntas del cuestionario especial. El usuario solo podrá participar una vez en el desafío semanal, y no podrá cambiar sus respuestas una vez enviadas.

- El sistema debe validar las respuestas del usuario, y asignarle una puntuación según el número de aciertos, el tiempo empleado, y el nivel de dificultad.

- El sistema debe otorgar puntos o insignias especiales al usuario si completa el desafío semanal, o si obtiene una de las mejores puntuaciones.

### Modo duelo ⚔️

Este extra consiste en ofrecer al usuario la posibilidad de competir con sus amigos o con otros usuarios en un cuestionario en tiempo real, al estilo de Kahoot. El usuario podrá crear o unirse a una sala de duelo, donde se enfrentará a otros usuarios en un cuestionario sobre un tema elegido. El usuario podrá ver su posición en el ranking, y ganar puntos o perderlos según su rendimiento.

Los requisitos funcionales de este extra son los siguientes:
- El usuario debe poder acceder al modo duelo desde el menú principal de la aplicación, o desde el modo amigos.
- El usuario debe poder crear una sala de duelo, donde podrá elegir el tema, el número y el tipo de preguntas, y el tiempo límite para responder. El usuario podrá invitar a sus amigos o a otros usuarios a unirse a la sala, o dejarla abierta al público.
- El usuario debe poder unirse a una sala de duelo creada por otro usuario, si hay plazas disponibles y cumple los requisitos de nivel y tema.
- El sistema debe iniciar el duelo cuando haya un número mínimo de usuarios en la sala, o cuando el creador de la sala lo indique. El sistema debe mostrar a los usuarios las preguntas y las opciones de respuesta, y el tiempo restante para responder.
- El usuario debe poder responder a las preguntas del duelo, seleccionando una de las opciones posibles. El sistema debe validar las respuestas de los usuarios, y asignarles puntos según el número de aciertos, el tiempo empleado, y el nivel de dificultad.
- El sistema debe mostrar a los usuarios el ranking de la sala, con la posición, el nombre, la foto, y los puntos de cada usuario. El sistema debe actualizar el ranking después de cada pregunta, y mostrar el ganador al final del duelo.


## Glosario

### Asignatura

Definición formal: _Cada una de las asignaturas que enseñan en un centro docente o forman un plan académico de estudios_.

En este ámbito sería algo como una categoría específico de conocimiento, funcionando como unidad organizativa que agrupa contenido relacionado.

El modelo entidad-relación sería de la siguiente forma en la estructura:

![Diagrama de asignatura](https://github.com/ManPuyol/Jean-Monet-Serious-Game/blob/main/out/Dani/relacionAsign-UD/AUD.png)

### Unidad didáctica

Definición formal: _Es la planificación de lsa actividades de aprendizaje en relación con el resto de elementos de la programación docente_.

En este ámbito estaría relacionado a la creación de una estructura educativa, que se utilizaría de manera organizativa y para planificar el proceso de enseñanza-aprendizaje de un contexto específico. Compuesto de varios temas o unidades más pequeás, agrupados de manera coherente y secuencial para abordar un objetivo educativo general.

### Tema

Definición formal: _Cada una de las unidades de contenido en que se divide un programa de estudios o de una oposición, o un libro de texto_.

En este ámbito es un área específica de contenido o conocimiento, que se aborda de manera individual dentro de cada unidad didáctica. Son pequeñas unidades que componene el plan de estudios y se centran en un conjunto particular de conceptos, habilidades o información.

### Logro

Reconocimiento o premio virtual que se otorga a los usuario por alcanzar ciertos hitos, objetivos o niveles dentro de la plataforma.
Son una forma de motivar a los usuarios y recompensar el progreso, creando así una experiencia más atractiva y gratificante.
Logros hablados:

* Logros por progreso
    * Por acabar temas/unidades didácticas
    * Por % de aciertos en tests
    * Por días consecutivos realizando las actividades
