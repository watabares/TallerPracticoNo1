# TallerPracticoNo1 -- Sistema de Reserva de Eventos - Arquitectura de Microservicios
Ecosistema Distribuido ITM-Tickets

Este proyecto implementa un sistema de reserva de boletos para eventos utilizando una arquitectura orientada a microservicios con .NET 8. El sistema utiliza un **Orquestador (Booking API)** para gestionar transacciones distribuidas siguiendo el **Patrón SAGA**.

## Características Principales

* **Desacoplamiento Total:** Cada microservicio es independiente, con sus propios contratos (DTOs) y lógica de negocio.
* **Paralelismo Real:** Uso de `Task.WhenAll` para optimizar tiempos de respuesta al consultar múltiples servicios simultáneamente.
* **Resiliencia:** Implementación de `Microsoft.Extensions.Http.Resilience` para manejo de reintentos y fallos de red.
* **Patrón SAGA (Coreografía/Orquestación):** Manejo de compensación de stock en caso de fallos en la pasarela de pagos.
* **Manejo de Errores Flexibles:** Gestión de errores 404 en cupones de descuento sin interrumpir el flujo de venta principal.

## Arquitectura del Sistema

El ecosistema se divide en tres servicios principales:

1.  **Booking.Api (Puerto 5000):** El Orquestador. Recibe las peticiones, coordina la reserva de stock y la aplicación de descuentos.
2.  **Event.Api (Puerto 5001):** Gestiona el inventario de tickets y el stock disponible.
3.  **Discount.Api (Puerto 5002):** Valida códigos promocionales y devuelve porcentajes de descuento.



##  Tecnologías Utilizadas

* .NET 8 (ASP.NET Core Minimal APIs)
* HttpClientFactory & Resilience Handlers
* Swagger / OpenAPI para documentación
* C# Records para DTOs inmutables
* Powershell (Script de lanzamiento)

## Requisitos Previos

* [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
* Visual Studio 2022 o VS Code

## Instalación y Ejecución

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/watabares/TallerPracticoNo1.git](https://github.com/watabares/TallerPracticoNo1.git)
