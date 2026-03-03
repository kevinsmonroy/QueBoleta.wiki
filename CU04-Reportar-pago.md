## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Reportar pago |
| **Descripción** | Confirma el pago de una reserva existente mediante validación de monto. |
| **Datos entrada** | Cédula, número de comprobante, valor pagado. |
| **Datos salida** | Confirmación de compra exitosa. |
| **Requerimiento** | RF-05 |
| **Precondiciones** | Existencia de reserva vigente (no expirada). |
| **Postcondiciones** | Reserva cambia a estado "PAGADA". |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa cédula para buscar reserva | |
| | 2. Muestra detalles de la reserva activa. |
| 3. Ingresa datos del pago | |
| | 4. Valida que el valor coincida con el total de la reserva. |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 2. Reserva expirada | El sistema informa que la reserva fue cancelada por tiempo. |
| 4. Valor no coincide | El sistema rechaza el pago y solicita el monto correcto. |