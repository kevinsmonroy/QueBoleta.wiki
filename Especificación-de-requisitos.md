# Sistema de Gestión de Eventos: QueBoleta!

## 📌 Índice
1. [Introducción](#introducción)
2. [Visión General](#visión-general)
3. [Requisitos Funcionales](#requisitos-funcionales)
4. [Restricciones y Reglas de Negocio](#restricciones-y-reglas-de-negocio)
5. [Arquitectura Técnica](#arquitectura-técnica)

---

## 1. Introducción
Este sistema está diseñado para la gestión de ventas de boletas para eventos locales, funcionando como una aplicación **standalone** (ejecutable local) para puntos de venta. El objetivo principal es registrar eventos, gestionar categorías de boletas y procesar pagos de forma eficiente.

## 2. Visión General
El sistema permite un flujo completo desde la creación del evento hasta la consulta del estado de la compra:
* **Creación de eventos**: Configuración de información básica y zonas.
* **Reserva**: Bloqueo temporal de boletas por zona y cantidad.
* **Pagos**: Reporte y validación de pagos simulados.
* **Consultas**: Seguimiento mediante la cédula del comprador.

## 3. Requisitos Funcionales
| ID | Nombre | Descripción |
|---|---|---|
| **RF-01** | Crear evento | [cite_start]Registrar nombre, fecha, hora, lugar y distribución de boletas por zona (A, B, C). |
| **RF-02** | Lista de eventos | [cite_start]Visualizar eventos con disponibilidad de boletas por localidad. |
| **RF-03** | Reservar boletas | [cite_start]Registro de compra (máx. 10 boletas) asociado a la cédula y método de pago. |
| **RF-04** | Mantener reservas | [cite_start]Bloqueo de boletas por un tiempo configurable (default 24h). |
| **RF-05** | Reportar pago | [cite_start]Validación del valor pagado contra el total reservado para confirmar la venta. |
| **RF-06** | Estado de compras | [cite_start]Consulta detallada de eventos, ubicaciones y estados por cédula. |

## 4. Restricciones y Reglas de Negocio
* **Capacidad Máxima**: Los eventos no pueden superar las 10,000 boletas en total.
* **Límite por Cliente**: Un usuario solo puede adquirir un máximo de 10 boletas por operación.
* **Restricción de Tiempo**: No se permiten ventas después de 1 hora de iniciado el evento.
* **Precios por Zona**: 
    * Zona A: $200,000 
    * Zona B: $100,000 
    * Zona C: $50,000

## 5. Arquitectura Técnica
* **Modelo**: Arquitectura en capas (Presentación, Negocio, Datos).
* **Persistencia**: Base de datos local.
* **Configuración**: El tiempo de expiración debe ser externo (archivo de propiedades).