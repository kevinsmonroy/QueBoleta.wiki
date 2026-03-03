# CU01 Crear evento

## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Crear evento |
| **Descripción** | Permite registrar un evento con nombre, fecha, hora, lugar, patrocinador y distribución de boletas. |
| **Datos entrada** | Nombre, fecha, hora, lugar, patrocinador, boletas por zona. |
| **Datos salida** | Confirmación de registro exitoso. |
| **Requerimiento** | RF-01 |
| **Precondiciones** | Ninguna. |
| **Postcondiciones** | Existencia del evento para la venta. |
| **Mockup** | N/A |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona "Crear evento" | |
| 2. Ingresa datos del evento y zonas | |
| | 3. Valida que el total de boletas no supere las 10,000. |
| | 4. Almacena el evento en la persistencia local. |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 3. La sumatoria de boletas supera 10,000 | El sistema muestra mensaje de error y no guarda el evento. |