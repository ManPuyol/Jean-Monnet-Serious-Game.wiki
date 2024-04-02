# Modelo del dominio

```mermaid
classDiagram
    direction TB
    Usuarios <|-- Profesores
    Usuarios <|-- Alumnos
    Usuarios -- Usuarios : Conocen otros
    Alumnos -- Logros : Tienen 
    Profesores -- Asignaturas : Crean
    Profesores -- Temas : Crean
    Profesores -- Preguntas : Crean
    Alumnos -- Asignaturas : Toman
    Asignaturas -- Temas : Contienen
    Temas -- Preguntas : Contienen
    Cuestionarios -- Temas : Contienen
    Preguntas -- Cuestionarios : Contienen
```

# Casos de uso
```mermaid
  graph LR;
    Profesor --> CreAs;
    Profesor --> CreTe;
    Profesor --> CrearPregunta;
    Profesor --> AsigAlu;

    Alumno --> VerCues;
    Alumno --> VerTemas;
    Alumno --> VerMisAsignatiras;
    Alumno --> IniciarCuestionario;
    Alumno --> ResponderPregunta;
    Alumno --> VerPerf;
    Alumno --> AgAmigo;
    Alumno --> BusAmigo;
    Alumno --> VerAmigo;
    Alumno --> EnvSol;

    subgraph Systema

      subgraph Acciones_Profesor
        CreAs["Crear asignatura"]
        CreTe["Crear temas"]
        CrearPregunta["Crear pregunta"]
        AsigAlu["Asignar alumno a asignatura"]
      end

      subgraph Acciones_Alumno
        VerMisAsignatiras["Ver mis asignaturas"]
        VerTemas["Ver temas de asignatura"]
        VerCues["Ver cuestionarios"]
        IniciarCuestionario["Iniciar cuestionario"]
        ResponderPregunta["Responder pregunta"]
        VerPerf["Ver perfil (progreso, logros...)"]
      end

      subgraph Extras
        BusAmigo["Buscar amigo"]
        VerAmigo["Ver perfil amigo"]
        EnvSol["Enviar solicitud amistad"]
        AgAmigo["Aceptar solicitud amistad"]
      end
    end
```
# Detalle de casos de uso

## Crear asignatura

```mermaid
stateDiagram

    [*] --> CrearAsignatura : Profesor elige crear asigatura
 
    state CrearAsignatura {

        VistaAsignatura : 🖥️
        Paso2 : 🖥️
        state Validacion  <<choice>> 
        
        [*] --> VistaAsignatura  
        note left of VistaAsignatura
            El sistema solicita en formulario
            - Nombre 
        end note
        VistaAsignatura --> Validacion : Profesor envia formulario
        Validacion --> VistaAsignatura : Asignatura ya exixte
        Validacion --> Paso2 : Asignatura valida
        note left of Paso2
            El sistema guarda la nueva asignatura
        end note
        Paso2 --> [*] 

    }

```

## Crear tema

```mermaid
stateDiagram

    CrearAsignatura --> CrearTema : Profesor elige crear tema dentro de una asignatura
 
    state CrearTema {

        Paso1 : 🖥️
        Paso2 : 🖥️
        state Validacion  <<choice>> 
        
        [*] --> Paso1  
        note left of Paso1
            El sistema solicita en formulario
            - Nombre 
        end note
        Paso1 --> Validacion : Profesor envia formulario
        Validacion --> Paso1 : Tema ya existe
        Validacion --> Paso2 : Tema valido
        note left of Paso2
            El sistema guarda el nuevo tema
        end note
        Paso2 --> [*] 

    }

```

## Crear pregunta

```mermaid
stateDiagram
     CrearTema --> CrearPregunta : Profesor elige crear pregunta dentro de un tema
 
    state CrearPregunta {

        Vista : 🖥️
        state Validacion  <<choice>> 
        Paso2 : 🖥️

        
        [*] --> Vista  
        note left of Vista
            El sistema solicita en formulario
            - Pregunta 
            - Dificultad
            - Respuestas posibles
            - Respuesta correcta
        end note
        Vista --> Validacion : Profesor envia formulario
        Validacion --> Vista : Pregunta ya exixte
        Validacion --> Paso2 : Pregunta valida
        note left of Paso2
            El sistema guarda la nueva pregunta
        end note
        Paso2 --> [*] 
    }
```

## Ver temas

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
