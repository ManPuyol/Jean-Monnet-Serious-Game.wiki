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
    Tiempo --> OL;
    Profesor --> CreAs;
    Profesor --> CreTe;
    Profesor --> CrearPregunta;
    Profesor --> AsigAlu;
    Profesor --> VerCuestionarios;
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
      subgraph Logros
        OL["Otorgar logros"]
      end

      subgraph Acciones_Profesor
        CreAs["Crear asignatura"]
        CreTe["Crear temas"]
        CrearPregunta["Crear pregunta"]
        AsigAlu["Asignar alumno a asignatura"]
        VerCuestionarios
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
        state Validacion  <<choice>> 
        
        [*] --> VistaAsignatura  
        note left of VistaAsignatura
            El sistema solicita en formulario
            - Nombre 
        end note
        VistaAsignatura --> Validacion : Profesor envia formulario
        Validacion --> VistaAsignatura : Asignatura ya exixte
        Validacion --> [*] : Asignatura valida

    }

```
![Imagen de WhatsApp 2024-02-18 a las 12 43 44_9e0b1937](https://github.com/ManPuyol/Jean-Monet-Serious-Game/assets/102489316/af281920-d515-40ce-a8d2-3b4472d091e7)

## Crear tema

```mermaid
stateDiagram
     CrearAsignatura --> CrearTema : Profesor elige crear tema dentro de una asignatura
 
    state CrearTema {

        Vista : 🖥️
        
        [*] --> Vista  
        note left of Vista
            El sistema solicita en formulario
            - Nombre 
        end note
        Vista --> [*] : Profesor envia formulario

    }
```

## Crear pregunta

```mermaid
stateDiagram
     CrearTema --> CrearPregunta : Profesor elige crear pregunta dentro de un tema
 
    state CrearPregunta {

        Vista : 🖥️
        
        [*] --> Vista  
        note left of Vista
            El sistema solicita en formulario
            - Pregunta 
            - Dificultad
            - Respuestas posibles
            - Respuesta correcta
        end note
        Vista --> [*] : Profesor envia formulario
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

