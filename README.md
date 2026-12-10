# Proyecto Formativo — Sistema de Gestión de Reparaciones para Taller Tecnimar

Repositorio central de documentación técnica, modelado de procesos, diseño de base de datos relacional y video pitch personal del proyecto formativo **Taller Tecnimar**, desarrollado en el programa **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** del **SENA — Girardot, Cundinamarca**.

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
│   └── pitch_personal.mp4              # Video pitch personal (perfil profesional ADSO)
└── README.md

📑 Artefactos Incluidos1. Documento Consolidado del ProyectoArchivo: documento/proyecto_tecnimar.docxContenido: Título del emprendimiento, planteamiento del problema, justificación, objetivos general y específicos, marcos teórico y conceptual, estudio administrativo (misión, visión, objeto social, imagen corporativa, políticas, valores y organigrama), levantamiento de 40 requerimientos funcionales y 40 no funcionales, y sección de diseño del sistema y base de datos.   2. Diagramas de Procesos y FlujoDiagrama 0 — Flujo General del Sistema: Ilustra la autenticación, validación contra la base de datos y navegación por los 7 módulos operativos principales (Gestión de clientes, Recepción de equipos, Reparaciones, Inventario de repuestos, Pagos y entrega, Consultas e historial y Reportes y usuarios).   Diagrama de Flujo — Rol Recepcionista / Atención al Cliente: Detalla las 5 funciones de atención en mostrador (gestión de clientes, recepción física del equipo, generación de orden de servicio, registro de pago/entrega y búsqueda de reparaciones).   Diagrama de Flujo — Módulo de Inventario de Repuestos: Describe el control de entradas, salidas vinculadas a órdenes, consulta de disponibilidad, descarga de reportes en PDF y alertas automáticas al alcanzar el stock mínimo.   3. Diseño de Base de Datos Relacional (MER)Modelo Relacional (1:N / N:1): Estructurado en 4 tablas normalizadas (usuarios, ordenes, articulos y repuestos) sin tablas intermedias N:N:usuarios: Centraliza los 5 perfiles operativos (Administrador, Recepcionista, Tecnico, Encargado_Inventario, Cliente) mediante un campo ENUM.   ordenes: Registra cada solicitud de servicio vinculando al cliente, recepcionista y técnico responsable (1:N).   articulos: Permite que un cliente registre múltiples equipos (1:N) y que una orden agrupe varios artículos (1:N).   repuestos: Controla las piezas consumidas en cada orden (1:N) y su despacho por parte del encargado de inventario (1:N).   4. Video Pitch PersonalArchivo: pitch/pitch_personal.mp4Objetivo: Presentación personal de 1 minuto de Jhon Estiven Ortiz Martínez como Tecnólogo en Análisis y Desarrollo de Software (ADSO), destacando habilidades técnicas, formación en el SENA y perfil profesional.🔗 Repositorios ComplementariosBase de Datos y Scripts SQL: St7v07/Base-De-Datos-TecnimarDiagramas de Flujo: St7v07/Diagramas-Taller-Tecnimar👥 Equipo de DesarrolloJuan Camilo Muñoz MoscosoJhon Estiven Ortiz MartínezOscar David Estupiñán P.Pablo Emilio Quiroga A.Programa: Tecnólogo en Análisis y Desarrollo de Software (ADSO)   Institución: Servicio Nacional de Aprendizaje — SENA (Girardot, Cundinamarca)   Año: 2026[cite: 8]
