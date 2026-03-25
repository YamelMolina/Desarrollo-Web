# Gate 1 — Problema Aprobado: TechCell

**Documento de Inicio del Proyecto - Metodología Híbrida (PMBOK + Scrum)**

---

## 1. Nivel Macro — PMBOK (Marco Estratégico)

### Acta de Proyecto Formalizada

| Campo | Descripción |
|---|---|
| **Nombre del Proyecto** | TechCell - Sistema de Gestión de Ventas, Reparaciones e Inventario |
| **Gerente de Proyecto** | Yamel Eduardo Molina Cobo |
| **Patrocinador (Sponsor)** | Gerente del negocio TechCell |
| **Fecha de Inicio** | 2026-03-24 |
| **Fecha de Cierre Estimada** | 2026-05-30 |
| **Duración Estimada** | 8 semanas |
| **Propósito** | Diseñar e implementar una base de datos relacional robusta que permita gestionar ventas, reparaciones, inventario y auditoría. |

---

## 2. Problema Claramente Definido

### Situación Actual (Problemas Identificados)

1. **Desorganización de la Información**
   - Datos almacenados en cuadernos o archivos separados.
   - Información duplicada o incompleta.

2. **Falta de Control de Inventario**
   - No se conoce el stock real de productos y repuestos.
   - Pérdidas económicas por errores.

3. **Falta de Trazabilidad**
   - No se registra quién realiza cada operación.
   - No existe historial de cambios.

4. **Procesos Manuales**
   - Reportes hechos manualmente.
   - Alto riesgo de errores.

5. **Gestión Deficiente de Garantías**
   - No hay control sobre productos en garantía.
   - Dificultad para responder a clientes.

---

### Consecuencias

- Pérdida de dinero.
- Mala atención al cliente.
- Decisiones sin datos confiables.
- Desorden operativo.

---

## 3. Justificación del Sistema

### Beneficios Esperados

| Beneficio | Descripción | Impacto |
|---|---|---|
| Centralización | Información unificada | 100% control |
| Inventario | Control de stock | Reducción de pérdidas |
| Trazabilidad | Registro completo | Mejor control |
| Reportes | Automatización | Ahorro de tiempo |
| Auditoría | Seguimiento de acciones | Seguridad |

---

## 4. Objetivos del Proyecto

### Objetivo General

Diseñar e implementar una base de datos relacional para **TechCell** que garantice integridad, control y trazabilidad.

---

### Objetivos Específicos

| ID | Objetivo |
|---|---|
| OBJ-01 | Modelar clientes, productos y ventas |
| OBJ-02 | Implementar inventario |
| OBJ-03 | Registrar reparaciones |
| OBJ-04 | Permitir reportes |
| OBJ-05 | Implementar auditoría |

---

## 5. Alcance del Proyecto

### Dentro del Alcance (IN)

| Módulo | Descripción |
|---|---|
| Usuarios | Gestión de roles |
| Clientes | Registro de clientes |
| Productos | Venta de celulares |
| Repuestos | Insumos de reparación |
| Inventario | Control de stock |
| Ventas | Registro de ventas |
| Órdenes de Servicio | Reparaciones |
| Pagos | Registro de pagos |
| Auditoría | Registro de acciones |

---

### Fuera del Alcance (OUT)

| Elemento | Razón |
|---|---|
| Aplicación móvil/web | Solo BD |
| Facturación electrónica | No requerido |
| Integración bancaria | Fase futura |

---

## 6. Reglas de Negocio

### Generales

- Toda tabla debe tener estado.
- No existe detalle sin cabecera.
- Integridad referencial obligatoria.
- El inventario no puede ser negativo.

---

### Específicas

| Entidad | Regla |
|---|---|
| Usuario | Email único |
| Cliente | Documento único |
| Venta | Total correcto |
| Pago | No negativo |
| Inventario | Stock ≥ 0 |

---

## 7. Stakeholders

| Stakeholder | Rol | Interés |
|---|---|---|
| Dueño | Patrocinador | Control |
| Técnico | Usuario | Reparaciones |
| Vendedor | Usuario | Ventas |
| Cliente | Beneficiario | Servicio |
| DBA | Técnico | Integridad |

---

## 8. Riesgos

| ID | Riesgo | Probabilidad | Impacto |
|---|---|---|---|
| R1 | Error en implementación | Media | Alta |
| R2 | Datos incorrectos | Alta | Media |
| R3 | Bajo uso del sistema | Media | Alta |
| R4 | Errores de inventario | Alta | Alta |

---

## 9. Plan de Trabajo (Scrum)

### Sprint 1
- Diseño del modelo ER

### Sprint 2
- Creación de la BD en MySQL

### Sprint 3
- Migración a otros motores

### Sprint 4
- Pruebas y validación

---

## 10. Criterios de Éxito

- Base de datos funcional
- Relaciones correctas
- Consultas eficientes
- Sistema usable

---

## 11. Próximos Pasos

1. Validar documento  
2. Diseñar ER  
3. Crear BD  
4. Probar sistema  
5. Implementar  

---

*Documento generado: 24 de marzo de 2026*  
*Aprobado por: ____________________*