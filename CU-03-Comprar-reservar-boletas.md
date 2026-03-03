# CU‑03. Comprar (reservar) boletas

**Actor:** Usuario  
**Objetivo:** Reservar boletas para un evento elegido.

**Flujo básico:**
1. El usuario, habiendo seleccionado un evento, accede a la pantalla de compra.
2. El sistema muestra las zonas disponibles (A, B, C) y sus precios.
3. El usuario selecciona la cantidad de boletas por zona (máximo 10 en total).
4. El usuario ingresa su nombre y cédula.
5. El usuario selecciona el método de pago (crédito, débito o PSE) que usaría.
6. El sistema verifica la disponibilidad por zona y el límite de 10 boletas.
7. El sistema registra la reserva y marca las boletas como “reservadas” con una fecha/hora de expiración calculada según la configuración.