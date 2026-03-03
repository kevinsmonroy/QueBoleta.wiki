# CU‑05. Expiración de reservas (proceso interno)

**Actor:** Sistema (sin intervención directa del usuario)  
**Objetivo:** Liberar boletas de reservas vencidas.

**Flujo básico:**
1. El sistema revisa periódicamente todas las reservas en estado “reservada”.
2. Para cada reserva, verifica si ya pasó el tiempo máximo permitido (por ejemplo, 24 horas configurables).
3. Si el tiempo se superó y no hay pago registrado correctamente, el sistema:
    a. Cambia el estado de la reserva a “cancelada” o “expirada”.
    b. Libera las boletas para que queden disponibles nuevamente.