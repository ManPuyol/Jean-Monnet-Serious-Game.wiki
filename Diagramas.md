# Modelo del dominio

```mermaid
classDiagram
    direction TB
    Usuarios <|-- Profesores
    Usuarios <|-- Alumnos
    Usuarios -- Usuarios : Conocen otros
    Alumnos -- Logros : Tienen 
    Profesores -- Asignaturas : Crean
    Profesores -- Cuestionarios : Crean
    Profesores -- Temas : Crean
    Alumnos -- Asignaturas : Toman
    Asignaturas -- Temas : Contienen
    Temas -- Cuestionarios : Contienen
```

# Casos de uso
```mermaid
  graph LR;
    Tiempo --> OL;
    Profesor --> CreAs;
    Profesor --> CreTe;
    Profesor --> AsigAlu;
    Profesor --> CreCues;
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

    subgraph System
      subgraph Logros
        OL["Otorgar logros"]
      end

      subgraph ProfesorAct
        CreAs["Crear asignatura"]
        CreTe["Crear temas"]
        AsigAlu["Asignar alumno a asignatura"]
        CreCues["Crear cuestionario (tema, asignatura)"]
      end

      subgraph AlumnoAct
        VerMisAsignatiras["Ver mis asignaturas"]
        VerTemas["Ver temas de asignatura"]
        VerCues["Ver cuestionarios"]
        IniciarCuestionario["Iniciar cuestionario"]
        ResponderPregunta["Responder pregunta"]
        VerPerf["Ver perfil (progreso, logros...)"]
      end

      subgraph Extras
        AgAmigo["Agregar amigo"]
        BusAmigo["Buscar amigo"]
        VerAmigo["Ver perfil amigo"]
        EnvSol["Enviar solicitud amistad"]
      end
    end
```