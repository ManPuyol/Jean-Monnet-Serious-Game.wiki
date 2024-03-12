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
    IDIOMAS {
        int id
        string recurso_id FK
    }
    RECURSOS {
        int id
        string token
        int idioma_id FK
        string recurso
    }
    USUARIOS {
        string id PK
        string nombre
        string correo
        string rol
    }    
    LOGROS {
        string id PK
        int recurso_id FK "Nombre"
        int recurso_id FK "Descripcion"
    }
    ASIGNATURAS {
        int id PK
        string nombre
        string descripcion
        int recurso_id FK "Nombre"
        boolean activo
        date fecha_de_creacion
    }
    TEMAS {
        int id PK
        int asignatura_id FK
        int recurso_id FK "Nombre"
        boolean activo
        date fecha_de_creacion
    }
    PREGUNTAS {
        int id PK
        int tema_id FK
        int recurso FK "Enunciado"
        int dificultad
        boolean activo
        date fecha_de_creacion
    }
    RESPUESTAS {
        int id PK
        int pregunta_id PK
        int recurso FK "Enunciado"
        boolean correcta
    }
    CUESTIONARIOS {
        int id PK
        int user_id FK
        decimal(5-2) aciertos
        string meta_datos "Respuestas correctas"
    }
    DETALLE_CUESTIONARIO {
        int id PK
        int cuestionario_id FK
        int user_id FK
        int pregunta_id PK
        int tema_id FK
        int respuesta_id PK
        boolean correcta
    }

    LOGROS ||--|| RECURSOS : contieine
    ASIGNATURAS ||--|| RECURSOS : contieine
    TEMAS ||--|| RECURSOS : contieine
    PREGUNTAS ||--|| RECURSOS : contieine
    RESPUESTAS ||--|| RECURSOS : contieine

    USUARIOS }|--|{ LOGROS : obtiene
    USUARIOS }|--|{ ASIGNATURAS : cursa
    USUARIOS }|--|{ TEMAS : desbloquea
    USUARIOS ||--|{ CUESTIONARIOS : resuelve

    CUESTIONARIOS ||--|{ DETALLE_CUESTIONARIO : contieine
    DETALLE_CUESTIONARIO ||--|| USUARIOS : pertenecen
    DETALLE_CUESTIONARIO ||--|| TEMAS : contieine
    DETALLE_CUESTIONARIO ||--|| PREGUNTAS : contieine
    DETALLE_CUESTIONARIO ||--|| RESPUESTAS : contieine

    ASIGNATURAS ||--|{ TEMAS : contieine
    TEMAS ||--|{ PREGUNTAS : contieine
    PREGUNTAS ||--|{ RESPUESTAS : contieine
    
    RECURSOS ||--|| IDIOMAS : contieine
```
