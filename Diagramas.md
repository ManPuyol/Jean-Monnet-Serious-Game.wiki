# Tabla de contenidos
1. [Modelo de dominio](#modelo-de-dominio)
2. [Glosario](#glosario)
3. [Casos de uso](#casos-de-uso)
4. [Detalle de casos de uso](#detalle-de-casos-de-uso)
5. [Estados](#estados)
6. [Contexto](#contexto)
7. [Diagrama entidad-relación](#diagrama-entidad-relacion)


# Modelo de dominio

<div align="center">
    <img src="./out/plantuml/class/classDiagram/Classes.svg" alt="Classes"/>
</div>

## Glosario

**Usuarios**: representa a las personas que interactúan con el sistema. Pueden ser profesores o alumnos.<br>
**Profesores**: son usuarios con roles docentes. Tienen la capacidad de crear y gestionar contenido educativo, como asignaturas, temas y preguntas.<br>
**Alumnos**: son usuarios que participan en el proceso de aprendizaje. Cursan asignaturas, responden cuestionarios y pueden obtener logros.<br>
**Logros**: representan los hitos o metas alcanzadas por los alumnos. Pueden estar relacionados con el desempeño o acciones específicas.<br>
**Asignaturas**: son unidades de estudio o cursos. Los profesores las crean y los alumnos las cursan.<br>
**Temas**: contenidos específicos dentro de una asignatura. Los profesores crean temas, y estos contienen preguntas.<br>
**Preguntas**: son elementos de evaluación. Los profesores las crean, y los alumnos las responden mediante cuestionarios.<br>
**Cuestionarios**: agrupaciones de preguntas utilizadas para evaluar el conocimiento de los alumnos.<br>

# Casos de uso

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

# Detalle de casos de uso

## Both

### Register
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailRegister/detailRegister.svg"/>
</div>

### Login
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailLogin/detailLogin.svg" alt="detailLogin"/>
</div>

## Teacher

### Create subject
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailCreateSubject/detailCreateSubject.svg"/>
</div>

### Create unit
<div align="center">
    <img src="./out/plantuml/detailUseCases/detailCreateUnit/detailCreateUnit.svg"/>
</div>

### Create question
<div align="center">
    <img src="out\plantuml\detailUseCases\detailCreateQuestion\detailCreateQuestion.svg"/>
</div>

## Student 

### List units

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailListUnits/detailListUnits.svg"/>
</div>

### List quizzes

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailListQuizzes/detailListQuizzes.svg"/>
</div>


### Start quiz

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailStartQuiz/detailStartQuiz.svg"/>
</div>


### View profile

<div align="center">
    <img src="./out/plantuml/detailUseCases/detailShowProfile/detailShowProfile.svg"/>
</div>

# Estados

<div align="center">
    <img src="./out/plantuml/states/state/stateDiagram.svg"/>
</div>

# Contexto

## Student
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

## Teacher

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

# Diagrama Entidad Relacion

```mermaid
erDiagram 
    LANGUAGE {
        int id
        string language
    }
    USERS {
        uuid id PK
        string full_name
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
        uuid user_id FK
        int unit_id FK
        smallint score
        varchar meta "Correct answer"
        date created_at
        date updated_at
    }
    QUIZ_DETAILS {
        int id PK
        int quiz_id FK
        uuid user_id FK
        int question_id FK
        boolean correct
        date created_at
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