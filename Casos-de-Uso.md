# Casos de Uso del Sistema - QueBoleta!

Esta sección detalla los flujos de interacción entre el usuario y el sistema para cumplir con los objetivos del negocio.

## 📌 Índice de Casos de Uso
1. [CU-01: Crear evento](#cu-01-crear-evento)
2. [CU-02: Ver eventos disponibles](#cu-02-ver-eventos-disponibles)
3. [CU-03: Comprar (reservar) boletas](#cu-03-comprar-reservar-boletas)
4. [CU-04: Reportar pago](#cu-04-reportar-pago)
5. [CU-05: Expiración de reservas (Sistema)](#cu-05-expiración-de-reservas-sistema)
6. [CU-06: Ver estado de compras](#cu-06-ver-estado-de-compras)

---

### CU-01. Crear evento
* **Objetivo:** Registrar un nuevo evento con sus boletas y zonas.
* **Flujo básico:**
    1. El usuario selecciona la opción "Crear evento".
    2. El sistema solicita: hora, nombre, fecha, lugar, patrocinador, número de boletas y distribución por zonas (A, B, C).
    3. El usuario ingresa todos los datos y confirma.
    4. El sistema registra el evento y lo deja disponible para compras.

### CU-02. Ver eventos disponibles
* **Objetivo:** Ver eventos que tienen boletas disponibles.
* **Flujo básico:**
    1. El usuario selecciona "Ver eventos disponibles".
    2. El sistema muestra la lista con fecha, nombre y boletas disponibles por localidad.
    3. El usuario selecciona un evento para iniciar el flujo de compra.

### CU-03. Comprar (reservar) boletas
* **Objetivo:** Reservar boletas para un evento elegido.
* **Flujo básico:**
    1. El usuario accede a la pantalla de compra del evento seleccionado.
    2. El sistema muestra zonas disponibles (A, B, C) y sus precios.
    3. El usuario selecciona la cantidad de boletas (máximo 10 en total).
    4. El usuario ingresa nombre, cédula y selecciona método de pago simulado.
    5. El sistema verifica disponibilidad y registra la reserva con fecha de expiración configurada.

### CU-04. Reportar pago
* **Objetivo:** Confirmar el pago de boletas reservadas.
* **Flujo básico:**
    1. El usuario selecciona "Reportar pago" e ingresa su cédula.
    2. El sistema verifica la existencia de una reserva vigente.
    3. El usuario ingresa número de comprobante y valor pagado.
    4. El sistema valida que el valor coincida con el total de la reserva.
    5. Si los datos coinciden, el estado cambia a "pagada".

### CU-05. Expiración de reservas (Proceso Interno)
* **Objetivo:** Liberar boletas de reservas vencidas.
* **Flujo básico:**
    1. El sistema revisa periódicamente las reservas en estado "reservada".
    2. Verifica si se superó el tiempo máximo permitido (ej. 24 horas).
    3. Si expiró sin pago, el sistema cambia el estado a "cancelada" y libera las boletas.

### CU-06. Ver estado de compras
* **Objetivo:** Consultar el histórico y estado de transacciones por usuario.
* **Flujo básico:**
    1. El usuario selecciona "Ver estado de compras" e ingresa su cédula.
    2. El sistema muestra el detalle: evento, número de boletas, ubicaciones, valor total, fecha del evento y estado.
    3. Los resultados se organizan de la fecha más reciente a la más lejana.