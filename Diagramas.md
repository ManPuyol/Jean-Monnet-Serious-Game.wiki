# Modelo del dominio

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