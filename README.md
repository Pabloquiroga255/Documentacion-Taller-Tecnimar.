# Proyecto Formativo — Sistema de Gestión de Reparaciones para Taller Tecnimar

Repositorio central de documentación técnica, modelado de procesos, diseño de base de datos relacional y material de presentación del sistema de información **Taller Tecnimar**, desarrollado como proyecto formativo en el programa **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** del **SENA — Girardot, Cundinamarca**.

---

## 📋 Descripción del Proyecto

**Taller Tecnimar** es un sistema de gestión y control diseñado para optimizar los procesos operativos de diagnóstico, mantenimiento preventivo y reparación de ventiladores y equipos de refrigeración en Girardot. La solución reemplaza el registro manual en formatos físicos por una plataforma centralizada que permite:

* Gestionar clientes, equipos ingresados (marca, modelo, tipo, número de serie, estado físico y accesorios) y órdenes de servicio.
* Asignar técnicos, documentar diagnósticos, controlar estados de reparación (`Recibido`, `En revisión`, `Reparado`, `Entregado`) y calcular costos totales de mano de obra y repuestos.
* Administrar el inventario de insumos mediante control de entradas, salidas por orden de servicio y alertas de stock mínimo.
* Generar comprobantes de recepción/entrega y reportes administrativos según los perfiles de usuario del taller.

---

## 📂 Estructura del Repositorio

```text
├── documento/
│   └── proyecto_tecnimar.docx          # Documento consolidado del proyecto (planteamiento, marcos, requerimientos y diseño)
├── diagramas/
│   ├── diagrama_0.png                  # Diagrama 0: Flujo general del sistema
│   ├── diagrama_0.drawio               # Archivo editable Draw.io del Diagrama 0
│   ├── diagrama_recepcionista.png      # Diagrama de flujo: Rol Recepcionista / Atención al cliente
│   ├── diagrama_recepcionista.drawio   # Archivo editable Draw.io del flujo de Recepcionista
│   ├── diagrama_inventario.jpg         # Diagrama de flujo: Módulo de Inventario de repuestos
│   └── diagrama_inventario.drawio      # Archivo editable Draw.io del flujo de Inventario
├── base_de_datos/
│   ├── Tecnimar.jpg                    # Modelo Entidad-Relación (MER) en SQL Designer
│   └── taller_tecnimar.sql             # Script DDL/DML físico de la base de datos relacional
├── pitch/
│   └── pitch_tecnimar.mp4              # Video pitch / presentación ejecutiva del proyecto
└── README.md
