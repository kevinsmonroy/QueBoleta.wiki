# Índice de Casos de Uso - QueBoleta!

Esta página centraliza la documentación técnica de los flujos de interacción del sistema, vinculando cada proceso con su requerimiento funcional correspondiente.

## 📌 Listado de Fichas Técnicas

| ID | Caso de Uso (Enlace a Ficha) | Requerimiento Base | Descripción Breve |
| :--- | :--- | :--- | :--- |
| **CU01** | [CU01 Crear evento](CU01-Crear-evento) | RF-01 | Registro de nuevos eventos y validación de capacidad. |
| **CU02** | [CU02 Ver información del evento](CU02-Ver-información-del-evento) | RF-02 | Visualización de eventos con boletas disponibles. |
| **CU03** | [CU03 Reservar boletas](CU03-Reservar-boletas) | RF-03, RF-04 | Proceso de reserva temporal y límite de 10 boletas. |
| **CU04** | [CU04 Reportar pago](CU04-Reportar-pago) | RF-05 | Validación de montos para confirmar la venta. |
| **CU05** | [CU05 Ver estado de compras](CU05-Ver-estado-de-compras) | RF-06 | Consulta histórica de transacciones por cédula. |

---

### 🛠️ Notas de Implementación
* **Estándar:** Todos los casos de uso siguen el modelo de arquitectura en capas (Presentación -> Negocio -> Datos).
* **Persistencia:** Las consultas y registros se realizan sobre la base de datos local **SQLite**.
* **Seguridad:** Se aplican validaciones de negocio antes de confirmar cualquier cambio en el estado de las boletas.

> **Importante:** Esta documentación es estrictamente funcional y se deriva del documento técnico inicial del proyecto.