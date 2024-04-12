# Modelo del dominio

<div align="center">
    <img src="./out/plantuml/class/classDiagram/Classes.svg" alt="Classes"/>
</div>

## Glosario

**Usuarios**: representa a las personas que interactúan con el sistema. Pueden ser profesores o alumnos.
**Profesores**: son usuarios con roles docentes. Tienen la capacidad de crear y gestionar contenido educativo, como asignaturas, temas y preguntas.
**Alumnos**: son usuarios que participan en el proceso de aprendizaje. Toman asignaturas y pueden obtener logros.
**Logros**: representan los hitos o metas alcanzadas por los alumnos. Pueden estar relacionados con el desempeño o acciones específicas.
**Asignaturas**: son unidades de estudio o cursos. Los profesores las crean y los alumnos las toman.
**Temas**: contenidos específicos dentro de una asignatura. Los profesores crean temas, y estos contienen preguntas.
**Preguntas**: son elementos de evaluación. Los profesores las crean, y los Alumnos las responden.
**Cuestionarios**: agrupaciones de preguntas utilizadas para evaluar el conocimiento de los alumnos.

# Use cases

## Authentication
<div align="center">
    <img src="./out/plantuml/useCases/useCases-Login/useCasesLogin.svg" alt="useCasesLogin"/>
</div>

## Student
<div align="center">
    <img src="./out/plantuml/useCases/useCasesStudent/useCasesStudent.svg" alt="useCasesStudent"/>
</div>

## Teacher
<div align="center">
    <img src="./out/plantuml/useCases/useCasesTeacher/useCasesTeacher.svg" alt="useCasesTeacher"/>
</div>

# Use case details

## Register
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailRegister/detailRegister.svg"/>
</div>

## Login
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailLogin/detailLogin.svg" alt="detailLogin"/>
</div>

## Create subject
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailCreateSubject/detailCreateSubject.svg"/>
</div>

## Create unit
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailCreateUnit/detailCreateUnit.svg"/>
</div>

## Create question
<div align="center">
    <img src="out\plantuml\detailUseCases\detailCreateQuestion\detailCreateQuestion.svg"/>
</div>

## List units

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailListUnits/detailListUnits.svg"/>
</div>

## List quizzes

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailListQuizzes/detailListQuizzes.svg"/>
</div>


## Start quiz

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailStartQuiz/detailStartQuiz.svg"/>
</div>


## Ver perfil

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailShowProfile/detailShowProfile.svg"/>
</div>

# State

<div align="center">
    <img src="./out/plantuml/states/state/stateDiagram.svg"/>
</div>

# Context

## Alumno
```mermaid
flowchart TB 
    start[Usuario no autenticado] -->|Login| Login[Usuario autenticado]
    Login -->|Listar asignaturas| VistaAsignatura[Listando Asignaturas]

    VistaAsignatura -->|Listar cuestionarios de tema| VistaTemas[Listando Temas]
    VistaTemas -->|Listar temas de asignaturas| VerCuestionarios[Listando Cuestionarios]
    VerCuestionarios -->|Iniciar cuestionario| RespondiendoCuestionario
    RespondiendoCuestionario -->|Responder preguntas| RespondiendoCuestionario
    RespondiendoCuestionario -->|Listar cuestionarios de tema| VerCuestionarios

    VistaAsignatura -->|Ver perfil| ViendoPerfil[Viendo perfil]
```

## Profesor

```mermaid
flowchart TB 
    start[Usuario no autenticado] -->|Login| Login[Usuario autenticado]
    Login -->|Listar asignaturas| VistaAsignatura[Listando Asignaturas]

    VistaAsignatura -->|Crear asignatura| CrearAsignatura[ ]
    VistaAsignatura -->|Editar asignatura| CrearAsignatura[ ]
    VistaAsignatura -->|Eliminar asignatura| VistaAsignatura
    CrearAsignatura -->|Listar asignaturas| VistaAsignatura

    VistaAsignatura -->|Listar temas de asignaturas| VistaTemas[Listando Temas]
    VistaTemas -->|Eliminar temas| VistaTemas
    VistaTemas -->|Crear tema| CrearTemas[ ]
    VistaTemas -->|Editar tema| CrearTemas[ ]
    CrearTemas -->|Listar temas de asignatura| VistaTemas


    VistaTemas -->|Listar preguntas de tema| VistaPreguntas[Listando Preguntas]
    VistaPreguntas -->|Eliminar preguntas| VistaPreguntas
    VistaPreguntas -->|Crear pregunta| CrearPreguntas[ ]
    CrearPreguntas -->|Listar preguntas de tema| VistaPreguntas

```
# Diagrama Entidad-Relacion

```mermaid
erDiagram 
    LANGUAGE {
        int id
        string language
    }
    USERS {
        varchar id PK
        string name
        string password
        string email
        string role
        date created_at
        date updated_at
    }    
    ACHIEVEMENTS {
        int id PK
        string name
        string description
        date created_at
        date updated_at
    }
    SUBJECTS {
        int id PK
        string name
        string description
        boolean active
        date created_at
        date updated_at
    }
    UNITS {
        int id PK
        int subject_id FK
        string name
        boolean active
        smallint questions_per_quiz
        date created_at
        date updated_at
    }
    QUESTIONS {
        int id PK
        int unit_id FK
        string question
        boolean hard
        boolean active
        date created_at
        date updated_at
    }
    ANSWERS {
        int id PK
        int question_id PK
        string answer
        boolean correct
        date created_at
        date updated_at
    }
    QUIZZES {
        int id PK
        int user_id FK
        int unit_id FK
        smallint score
        varchar meta "Correct answer"
        date created_at
        date updated_at
    }
    QUIZ_DETAILS {
        int id PK
        int quiz_id FK
        int user_id FK
        int question_id FK
        int answer_id FK
        boolean correct
        date created_at
        date updated_at
    }

    USERS }|--|{ ACHIEVEMENTS : obtains
    USERS }|--|{ SUBJECTS : takes
    USERS }|--|{ UNITS : unlocks
    USERS ||--|{ QUIZZES : takes

    QUIZZES }|--|| UNITS : contains
    QUIZZES ||--|{ QUIZ_DETAILS : contains
    QUIZ_DETAILS ||--|| USERS : belongs
    QUIZ_DETAILS ||--|| QUESTIONS : contains
    QUIZ_DETAILS ||--|| ANSWERS : contains

    SUBJECTS ||--|{ UNITS : contains
    UNITS ||--|{ QUESTIONS : contains
    QUESTIONS ||--|{ ANSWERS : contains

    
```
