# CU‑04. Reportar pago

**Actor:** Usuario  
**Objetivo:** Reportar el pago de boletas reservadas.

**Flujo básico:**
1. El usuario selecciona “Reportar pago”.
2. El sistema solicita la cédula.
3. El usuario ingresa su cédula.
4. El sistema verifica si existe una reserva asociada a esa cédula.
5. Si existe, el sistema permite ingresar el número de comprobante y el valor pagado.
6. El sistema calcula el valor total de la reserva.
7. El sistema compara el valor pagado y el valor calculado.
8. Si coinciden y la reserva está vigente, el sistema asigna las boletas y marca la compra como “pagada”.