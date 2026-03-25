---
title: "TechCell — Épicas e Historias de Usuario"
author: "Yamel Eduardo Molina Cobo"
date: "2026-03-24"
subtitle: "Especificación de Requerimientos por Épicas (Scrum) — Modelo Conceptual ER"
output:
  html_document:
    toc: true
    toc_depth: 3
    toc_float: true
    theme: flatly
    highlight: tango
    number_sections: true
---

TechCell — Épicas e Historias de Usuario

Especificación de Requerimientos por Épicas (Scrum) — Modelo Conceptual ER Completo

0. Contexto y Alcance del Sprint 1

Objetivo Sprint 1: Construir el modelo conceptual ER completo para el sistema TechCell, enfocado en la gestión integral de una tienda de celulares.

Épicas incluidas
E1 — Gestión de Productos e Inventario: productos, repuestos, inventario. Control de dispositivos y piezas disponibles.
E2 — Ventas y Clientes: clientes, ventas, venta_detalle, pagos. Gestión completa de ventas.
E3 — Reparaciones y Servicios: orden_servicio, orden_detalle, equipos, garantias. Control de reparaciones.
E4 — Seguridad y Auditoría: usuarios, roles, audit_logs. Control de acceso y trazabilidad.

Derivación de Entidades desde la Narrativa
1.1 Core del Negocio (E1 — E3)

| Entidad          | Épica | Justificación                                |
| ---------------- | ----- | -------------------------------------------- |
| `productos`      | E1    | Representa celulares disponibles para venta. |
| `repuestos`      | E1    | Componentes usados en reparaciones.          |
| `inventario`     | E1    | Controla stock de productos y repuestos.     |
| `clientes`       | E2    | Personas que compran o solicitan servicios.  |
| `ventas`         | E2    | Registro de transacciones comerciales.       |
| `venta_detalle`  | E2    | Productos vendidos por cada venta.           |
| `pagos`          | E2    | Registro de pagos realizados.                |
| `orden_servicio` | E3    | Solicitudes de reparación.                   |
| `orden_detalle`  | E3    | Repuestos usados en reparaciones.            |
| `equipos`        | E3    | Equipos recibidos para reparación.           |
| `garantias`      | E3    | Garantías asociadas a productos o servicios. |


1.2 Seguridad (E4)
| Entidad      | Épica | Justificación                                    |
| ------------ | ----- | ------------------------------------------------ |
| `usuarios`   | E4    | Usuarios del sistema (admin, vendedor, técnico). |
| `roles`      | E4    | Define permisos y accesos.                       |
| `audit_logs` | E4    | Registro de acciones del sistema.                |


2. Identificación de Entidades
| Entidad          | Tipo        | Criterio          |
| ---------------- | ----------- | ----------------- |
| `usuarios`       | Fuerte      | Independiente     |
| `roles`          | Fuerte      | Define permisos   |
| `clientes`       | Fuerte      | Entidad principal |
| `productos`      | Fuerte      | Inventario        |
| `repuestos`      | Fuerte      | Inventario        |
| `ventas`         | Fuerte      | Evento principal  |
| `venta_detalle`  | Débil       | Depende de ventas |
| `orden_servicio` | Fuerte      | Evento reparación |
| `orden_detalle`  | Débil       | Depende de orden  |
| `pagos`          | Fuerte      | Transacción       |
| `audit_logs`     | Dependiente | Auditoría         |


3. Atributos
| Campo  | Tipo    |
| ------ | ------- |
| id     | PK      |
| nombre | texto   |
| marca  | texto   |
| precio | decimal |

3.3 Ventas
| Campo    | Tipo  |
| -------- | ----- |
| id       | PK    |
| nombre   | texto |
| telefono | texto |


4. Relaciones
| Relación           | Tipo |
| ------------------ | ---- |
| Cliente → Ventas   | 1:N  |
| Venta → Detalle    | 1:N  |
| Producto → Detalle | 1:N  |
| Usuario → Ventas   | 1:N  |
| Venta → Pagos      | 1:N  |
| Orden → Detalle    | 1:N  |


5. Claves
| Tabla     | PK | Únicas    |
| --------- | -- | --------- |
| usuarios  | id | email     |
| clientes  | id | documento |
| productos | id | —         |
| ventas    | id | —         |


6. Diccionario de Datos
| Campo  | Descripción   |
| ------ | ------------- |
| id     | Identificador |
| nombre | Nombre        |
| email  | Correo        |
| rol_id | FK            |


7.Productos
| Campo  | Descripción   |
| ------ | ------------- |
| id     | Identificador |
| nombre | Nombre        |
| precio | Precio        |


7. Justificación
Separación entre productos y repuestos permite mejor control
ventas y detalle permiten historial completo
auditoría mejora seguridad
roles permiten control de acceso
8. Checklist
 Entidades definidas
 Relaciones definidas
 Claves definidas
 Diccionario creado

 