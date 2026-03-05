# Diseño de Arquitectura y UML

El sistema **QueBoleta!** sigue una arquitectura de tres capas para separar la lógica de presentación, las reglas de negocio y el acceso a datos.

## Diagrama de Clases
A continuación se presenta el diseño de clases que estructura los DTOs, Gestores y Utilidades del sistema.

![Diagrama de Clases](https://github.com/kevinsmonroy/QueBoleta/blob/develop/docs/diagrama_clases.png)


## Descripción de Componentes
* **DTO (Data Transfer Objects)**: Contiene las entidades base como Evento, Usuario y ZonaEvento.
* **GESTOR**: Clases encargadas de la lógica de negocio (Creación de eventos, ventas y expiración).
* **UTIL**: Herramientas transversales como la lectura de configuración externa.