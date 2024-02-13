# Modelo del dominio

## Diagrama de clases
```mermaid
classDiagram
    direction TB
    Usuarios <|-- Profesores
    Usuarios <|-- Alumno
    Usuarios -- Usuarios : Conocen otros
    Alumno -- Logros : Tienen 
    Profesores -- Asignaturas : Crean
    Profesores -- Cuestionarios : Crean
    Profesores -- Temas : Crean
    Alumno -- Asignaturas : Toman
    Asignaturas -- Temas : Contienen
    Temas -- Cuestionarios : Contienen
```

## Casos de uso
```mermaid
  graph LR;
    Tiempo --> OL;
    Profesor --> CreAs;
    Profesor --> CreTe;
    Profesor --> AsigAlu;
    Profesor --> CreCues;
    Alumno --> VerCues;
    Alumno --> ReaCues;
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
        VerCues["Ver cuestionarios"]
        ReaCues["Realizar cuestionario"]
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