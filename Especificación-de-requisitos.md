#  Especificación de Requisitos del Sistema: QueBoleta!


## 1. Introducción
El sistema **QueBoleta!** es una aplicación standalone diseñada para la gestión integral de boletería en eventos. Este documento técnico define el marco de trabajo, las reglas financieras y las restricciones operativas que rigen el comportamiento del software.

## 2. Visión General
El software cubre el ciclo de vida de la asistencia a eventos:
* **Gestión Administrativa**: Configuración de eventos y aforos.
* **Ciclo de Venta**: Reserva temporal, validación de identidad y control de stock.
* **Cierre Financiero**: Reporte de pagos y conciliación de saldos.
* **Trazabilidad**: Historial detallado para el usuario final.

---

## 3. Matriz de Requerimientos Funcionales (RQ)
*Basada en los requerimientos aprobados por la dirección de proyecto.*

| Código | Requerimiento | Usuario Funcional |
| :--- | :--- | :--- |
| **RQ-01** | Creación de eventos con aforo estandarizado (A: 200, B: 100, C: 50). | Administrador |
| **RQ-02** | Proceso de reserva con límite de 10 boletas y expiración de 24h. | Cliente |
| **RQ-03** | Registro y validación de comprobantes de pago. | Cliente / Sistema |
| **RQ-04** | Consulta de historial de compras ordenado cronológicamente. | Cliente |
| **RQ-05** | Cartelera informativa con disponibilidad en tiempo real. | Cliente |

---

## 4. Restricciones y Reglas de Negocio
Estas reglas son de cumplimiento obligatorio y deben ser validadas por el equipo de QA:

###  Tarifas por Localidad
El sistema aplica precios fijos según la zona seleccionada:
* **Zona A**: $200.000 COP
* **Zona B**: $100.000 COP
* **Zona C**: $50.000 COP

###  Políticas de Venta
* **Límite de Compra**: Máximo **10 boletas** por persona para mitigar la reventa.
* **Tiempo de Gracia**: Las reservas se mantienen por **24 horas**. Este valor debe ser parametrizado externamente.
* **Validación de Pago**: No se confirma una venta si el valor reportado es inferior al total calculado (Boletas × Tarifa).

###  Capacidad del Sistema
* **Límite de Aforo**: Un evento no puede superar las **10.000 boletas** totales (sumatoria de todas las zonas).

---

## 5. Trazabilidad con Historias de Usuario (HU)
Para ver el detalle de implementación de estos requisitos, consulte el [Índice de Historias de Usuario](Listado_Historias_de_Usuario). Cada HU incluye los **Criterios de Validación (QA)** necesarios para probar las reglas de negocio aquí descritas.