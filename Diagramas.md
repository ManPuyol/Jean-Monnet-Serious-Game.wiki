# Modelo del dominio

<div align="center">
    <img src="https://github.com/ManPuyol/Jean-Monnet-Serious-Game/assets/102489316/da43313b-0f1c-4048-a014-e05cd988dad8" alt="Classes"/>
</div>

# Use cases

## Authentication
<div align="center">
    <img src="out\plantuml\useCases\useCases-Login\useCasesLogin.png" alt="useCasesLogin"/>
</div>

## Student
<div align="center">
    <img src="out\plantuml\useCases\useCasesStudent\useCasesStudent.png" alt="useCasesStudent"/>
</div>

## Teacher
<div align="center">
    <img src="out\plantuml\useCases\useCasesTeacher\useCasesTeacher.png" alt="useCasesTeacher"/>
</div>

# Use case details

## Register
<div align="center">
    <img src="https://github.com/ManPuyol/Jean-Monnet-Serious-Game/assets/102489316/bde8a354-2446-437f-9ed3-dc40dcbd643b" alt="detailRegister"/>
</div>

## Login
<div align="center">
    <img src="https://github.com/ManPuyol/Jean-Monnet-Serious-Game/assets/102489316/b34ec632-a7de-4c18-8846-cdcb249dca05" alt="detailLogin"/>
</div>

## Create subject
<div align="center">
    <img src="https://github.com/ManPuyol/Jean-Monnet-Serious-Game/assets/102489316/fbd9fac4-cbf7-4156-b702-d9ecfdb71745" alt="detailCreateSubject"/>
</div>

## Create unit
<div align="center">
    <img src="https://github.com/ManPuyol/Jean-Monnet-Serious-Game/assets/102489316/ef5cd1aa-76df-4b81-9c36-814d78121938" alt="detailCreateUnit"/>
</div>

## Create question
<div align="center">
    <img src="out\plantuml\detailUseCases\detailCreateQuestion\detailCreateQuestion.svg" alt="detailCreateQuestion"/>
</div>
## List Units

```mermaid
stateDiagram
    Dashboard --> VerTemas : Alumno elige ver temas

    state VerTemas {

        Vista : 🖥️
        
        [*] --> Vista : El sistema muestra los cuestionarios
        Vista --> [*]
    }
```

## Ver cuestionarios

```mermaid
stateDiagram
    Dashboard --> VerCuestionarios : Alumno elige ver cuestionarios

    state VerCuestionarios {

        Vista : 🖥️
        
        [*] --> Vista : El sistema muestra los cuestionarios
        Vista --> [*] 
    }
```

## Realizar cuestionarios

```mermaid
stateDiagram
    VerCuestionarios --> RealizarCuestionario : Alumno elige realizar un cuestionario

    state RealizarCuestionario {

        Vista : 🖥️
        state Validacion  <<choice>> 
        Paso2 : 🖥️
        Paso3 : 🖥️

        [*] --> Vista  
        note left of Vista
            El sistema solicita las respuestas
            del formulario
        end note
        Vista --> Validacion : Usuario rellena cuestionario
        Validacion --> Vista : No está completo
        Validacion --> Paso2 : Cuestionario finalizado
        note left of Paso2
            El sistema comprueba el cuestionario
        end note

        Paso2 --> Paso3 : El sistema muestra el resultado

        Paso3 --> Vista : Repite cuestionario

        note left of Paso3
            El alumno elige si repetir cuestionario
            o navegar a otra página
        end note

        Paso3 --> [*] : Finaliza


    }
```

## Ver perfil

```mermaid
stateDiagram
    Dashboard --> VerPerfil : Alumno elige ver su perfil

    state VerPerfil {

        Vista : 🖥️
        
        [*] --> Vista  : El sistema muestra perfil del usuario
        Vista --> [*] 
    }
```


# Contexto

## Alumno
```mermaid
flowchart TB 
    Login -->|Login| VistaAsignatura[Listando Asignaturas]
    VistaAsignatura -->|Ver temas| VistaTemas[Listando Temas]
    VistaTemas -->|Ver cuestionarios| VerCuestionarios[Listando Cuestionarios]
    VerCuestionarios -->|Iniciar cuestionario| VistaCuestionario
    VistaCuestionario -->|Responder preguntas| VistaCuestionario
    VistaCuestionario -->|Ver cuestionarios| VerCuestionarios

    VistaAsignatura -->|Ver perfil| VistaPerfil
    VistaPerfil -->|Aceptar solicitud amistad| VistaPerfil
    VistaPerfil -->|Buscar amigo| BuscarAmigo[Listando Usuarios]
    BuscarAmigo -->|Ver perfil| VistaPerfil
    BuscarAmigo -->|Enviar solicitud amistad| BuscarAmigo
```

## Profesor

```mermaid
flowchart TB 
    Login -->|Login| VistaAsignatura[Listando Asignaturas]

    VistaAsignatura -->|Crear asignatura| CrearAsignatura[ ]
    VistaAsignatura -->|Asignar alumno a asignatura| VistaAsignatura
    VistaAsignatura -->|Eliminar asignatura| VistaAsignatura
    CrearAsignatura -->|Ver mis asignaturas| VistaAsignatura

    VistaAsignatura -->|Ver temas| VistaTemas[Listando Temas]
    VistaTemas -->|Eliminar tema| VistaTemas
    VistaTemas -->|Crear tema| CrearTemas[ ]
    CrearTemas -->|Ver temas| VistaTemas


    VistaTemas -->|Ver preguntas| VistaPreguntas[Vista Preguntas]
    VistaPreguntas -->|Crear pregunta| VistaPreguntas
    VistaPreguntas -->|Editar pregunta| VistaPreguntas
    VistaPreguntas -->|Eliminar pregunta| VistaPreguntas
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
        smallint score
        varchar meta "Correct answer"
        date created_at
        date updated_at
    }
    QUIZ_DETAILS {
        int id PK
        int quiz_id FK
        int user_id FK
        int question_id PK
        int unit_id FK
        int answer_id PK
        boolean correct
        date created_at
        date updated_at
    }

    USERS }|--|{ ACHIEVEMENTS : obtains
    USERS }|--|{ SUBJECTS : takes
    USERS }|--|{ UNITS : unlocks
    USERS ||--|{ QUIZZES : takes

    QUIZZES ||--|{ QUIZ_DETAILS : contains
    QUIZ_DETAILS ||--|| USERS : belongs
    QUIZ_DETAILS ||--|| UNITS : contains
    QUIZ_DETAILS ||--|| QUESTIONS : contains
    QUIZ_DETAILS ||--|| ANSWERS : contains

    SUBJECTS ||--|{ UNITS : contains
    UNITS ||--|{ QUESTIONS : contains
    QUESTIONS ||--|{ ANSWERS : contains
```
