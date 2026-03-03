# CU02 Ver eventos disponibles

## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Ver eventos disponibles |
| **Descripción** | Lista los eventos que tienen boletas disponibles para la venta. |
| **Datos entrada** | N/A |
| **Datos salida** | Lista de eventos (Nombre, fecha, disponibilidad por localidad). |
| **Requerimiento** | RF-02 |
| **Precondiciones** | Existencia de eventos registrados. |
| **Postcondiciones** | Visualización de la oferta actual. |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona "Ver eventos" | |
| | 2. Consulta en la persistencia los eventos activos. |
| | 3. Muestra lista filtrada por disponibilidad. |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. No hay eventos registrados | El sistema informa que no hay eventos disponibles. |