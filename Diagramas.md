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
    Profesores -- Cuestionarios : Crean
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
    Profesor --> CreCues;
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
        CreCues["Crear cuestionario (tema, asignatura)"]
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
        
        [*] --> VistaAsignatura  
        note left of VistaAsignatura
            El sistema solicita en formulario
            - Nombre 
        end note
        VistaAsignatura --> [*] : Profesor envia formulario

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
  graph LR;
    Usuario((Alumno))
    Usuario --> VerMisAsignaturas[Ver mis asignaturas]
    VerMisAsignaturas --> VerTemas[Ver temas de asignatura]
    VerTemas --> VerCuestionarios[Ver cuestionarios]
    VerCuestionarios --> IniciarCuestionario[Iniciar cuestionario]
    IniciarCuestionario --> ResponderPregunta[Responder preguntas]
    ResponderPregunta --> VerCuestionarios
    Usuario --> VerPerfil[Ver perfil]
    VerPerfil --> AgregarAmigo[Aceptar solicitud amistad]
    Usuario --> BuscarAmigo[Buscar amigo]
    BuscarAmigo --> VerPerfilAmigo[Ver perfil amigo]
    VerPerfilAmigo --> EnviarSolicitud[Enviar solicitud amistad]
```

## Profesor

```mermaid
  graph LR;
    Profesor((Profesor))
    Profesor --> CrearAsignatura[Crear asignatura]
    Profesor --> VerMisAsignaturas
    VerMisAsignaturas --> CrearTemas[Crear tema]
    Profesor --> AsignarAlumno[Asignar alumno a asignatura]
    VerTemas --> CrearCuestionario[Crear cuestionario]
    VerMisAsignaturas --> VerTemas
    VerTemas --> VerCuestionarios
```


```mermaid
flowchart LR
    Profesor((Profesor))
    Profesor -->|Crear asignatura| CrearAsignatura[🖥️]
    Profesor -->|Ver mis asignaturas| VerMisAsignaturas[🖥️]
    VerMisAsignaturas -->|Crear tema| CrearTemas[🖥️]
    Profesor -->|Asignar alumno a asignatura| AsignarAlumno[🖥️]
    VerMisAsignaturas -->|Ver temas| VerTemas[🖥️]
    VerMisAsignaturas -->|Crear cuestionario| CrearCuestionario[🖥️]
    VerTemas -->|Crear pregunta| CrearPreguntas[🖥️]
    VerTemas -->|Ver preguntas| VerPreguntas[🖥️]
```