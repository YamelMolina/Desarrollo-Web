---
title: "Documentación de Bases de Datos - TechCell"
author: "Yamel Eduardo Molina Cobo"
date: "2026-03-24"
subtitle: "Visualización del Diagrama ER y Creación de la BD Física en 4 Motores"
output:
  html_document:
    toc: true
    toc_depth: 3
    toc_float: true
    theme: flatly
    highlight: tango
    number_sections: true
---
Introducción

Este documento presenta el diseño e implementación de la base de datos TechCell, un sistema orientado a la gestión de una tienda de celulares que permite controlar ventas, reparaciones, inventario, usuarios y auditoría.

La base de datos fue diseñada bajo el modelo relacional y probada en cuatro motores: MySQL, PostgreSQL, SQL Server y Oracle.

Modelo Entidad-Relación
Descripción General

El sistema TechCell está compuesto por las siguientes tablas:

usuarios
roles
clientes
productos
repuestos
inventario
equipos
garantias
ventas
venta_detalle
orden_servicio
orden_detalle
pagos
audit_logs

Relaciones
Un rol puede tener muchos usuarios
Un usuario puede registrar muchas ventas
Un cliente puede tener muchas ventas
Una venta puede tener muchos detalles
Un producto puede estar en muchas ventas
Un cliente puede tener muchas órdenes de servicio
Una orden puede tener muchos repuestos
Un usuario puede generar registros de auditoría


SCRIPT BASE DE DATOS SQL BASE(MYSQL)
CREATE DATABASE techcell;
USE techcell;

CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50)
);

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(100),
    rol_id INT,
    FOREIGN KEY (rol_id) REFERENCES roles(id)
);

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    telefono VARCHAR(20),
    documento VARCHAR(50) UNIQUE
);

CREATE TABLE productos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    marca VARCHAR(50),
    precio DECIMAL(10,2)
);

CREATE TABLE repuestos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    precio DECIMAL(10,2)
);

CREATE TABLE inventario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    producto_id INT,
    repuesto_id INT,
    cantidad INT CHECK (cantidad >= 0)
);

CREATE TABLE ventas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cliente_id INT,
    usuario_id INT,
    fecha DATE,
    total DECIMAL(10,2),
    FOREIGN KEY (cliente_id) REFERENCES clientes(id),
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

CREATE TABLE venta_detalle (
    id INT AUTO_INCREMENT PRIMARY KEY,
    venta_id INT,
    producto_id INT,
    cantidad INT,
    precio DECIMAL(10,2),
    FOREIGN KEY (venta_id) REFERENCES ventas(id),
    FOREIGN KEY (producto_id) REFERENCES productos(id)
);

CREATE TABLE orden_servicio (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cliente_id INT,
    usuario_id INT,
    fecha DATE,
    estado VARCHAR(50),
    FOREIGN KEY (cliente_id) REFERENCES clientes(id),
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

CREATE TABLE orden_detalle (
    id INT AUTO_INCREMENT PRIMARY KEY,
    orden_id INT,
    repuesto_id INT,
    cantidad INT,
    FOREIGN KEY (orden_id) REFERENCES orden_servicio(id),
    FOREIGN KEY (repuesto_id) REFERENCES repuestos(id)
);

CREATE TABLE pagos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    venta_id INT,
    monto DECIMAL(10,2),
    fecha DATE,
    FOREIGN KEY (venta_id) REFERENCES ventas(id)
);

CREATE TABLE audit_logs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT,
    accion VARCHAR(100),
    fecha DATETIME,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

MySQL
Terminal
SHOW TABLES;

Workbench

DBeaver

PostgreSQL
Terminal
\dt

pgAdmin

DBeaver

SQL Server
Terminal
SELECT * FROM INFORMATION_SCHEMA.TABLES;

SSMS

DBeaver

Oracle
SQLPlus
SELECT table_name FROM user_tables;

SQL Developer

DBeaver

Conclusiones

La base de datos TechCell fue diseñada e implementada correctamente en múltiples motores, demostrando su portabilidad y robustez.

Se logró:

Integridad de datos
Control de inventario
Registro de ventas
Gestión de reparaciones
Auditoría del sistema