# CU03 Reservar boletas

## Identificación
| Campo | Información |
| :--- | :--- |
| **Actor** | Usuario |
| **Nombre** | Reservar boletas |
| **Descripción** | Registra la reserva de boletas (máx 10) para un usuario y método de pago. |
| **Datos entrada** | Cédula, nombre, cantidad de boletas, zona, método de pago. |
| **Datos salida** | Comprobante de reserva con fecha de expiración. |
| **Requerimiento** | RF-03, RF-04 |
| **Precondiciones** | Existencia del evento y disponibilidad en la zona. |
| **Postcondiciones** | Reserva en estado "RESERVADA" y descuento temporal de stock. |

## Flujo
| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona evento y zona | |
| 2. Ingresa datos personales y cantidad | |
| | 3. Valida que la cantidad no supere las 10 boletas. |
| | 4. Genera registro con tiempo de expiración (24h default). |

## Excepciones
| Paso | Solución |
| :--- | :--- |
| 3. Cantidad mayor a 10 | El sistema impide la transacción y notifica el límite. |
| 4. No hay disponibilidad | El sistema informa que la zona está agotada. |