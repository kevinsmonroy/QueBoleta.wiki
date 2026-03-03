## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Ver estado de compras |
| **Descripción** | Permite al cliente consultar el estado de sus reservas y pagos por cédula. |
| **Datos entrada** | Cédula del usuario. |
| **Datos salida** | Detalle de eventos, boletas, valor y estado de cada transacción. |
| **Requerimiento** | RF-06 |
| **Precondiciones** | N/A |
| **Postcondiciones** | Visualización del histórico ordenado por fecha. |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona "Consultar compras" | |
| 2. Ingresa su cédula | |
| | 3. Recupera todas las transacciones asociadas. |
| | 4. Muestra información organizada desde la más reciente. |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 3. No existen registros | El sistema informa que no hay compras asociadas a esa cédula. |