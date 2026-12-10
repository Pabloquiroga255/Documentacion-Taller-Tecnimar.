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

## 🔗 Documentos del Proyecto

### 📄 Documento
| Archivo | Descripción |
|---|---|
| [proyecto_tecnimar_actualizado.docx](documento/proyecto_tecnimar_actualizado.docx) | Documento consolidado del proyecto (planteamiento, marcos, requerimientos y diseño) |

### 📊 Diagramas
| Diagrama | Imagen | Editable (Draw.io) |
|---|---|---|
| Diagrama 0 — Flujo general del sistema | [diagrama_0.png](diagramas/diagrama_0.png) | [Diagrama_0.drawio](diagramas/Diagrama_0.drawio) |
| Flujo del Recepcionista / Atención al cliente | [diagrama_recepcionista.png](diagramas/diagrama_recepcionista.png) | [diagrama_recepcionista.drawio](diagramas/diagrama_recepcionista.drawio) |
| Flujo del Módulo de Inventario | [diagrama_inventario.png](diagramas/diagrama_inventario.png) | [Diagrama_Inventario.drawio](diagramas/Diagrama_Inventario.drawio) |

### 🗄️ Base de Datos
| Archivo | Descripción |
|---|---|
| [Tecnimar.png](base%20de%20datos/Tecnimar.png) | Modelo Entidad-Relación (MER) |
| [taller_tecnimar.sql](base%20de%20datos/taller_tecnimar.sql) | Script SQL de la base de datos relacional |

### 🎥 Pitch
Video pitch personal (perfil profesional ADSO). Haz clic en la imagen para verlo en YouTube:

[![Ver el pitch en YouTube](https://img.youtube.com/vi/sxTrgt4SDrs/hqdefault.jpg)](https://youtube.com/shorts/sxTrgt4SDrs)

▶️ **[Ver el pitch en YouTube](https://youtube.com/shorts/sxTrgt4SDrs)** · 📁 [Descargar pitch_personal.mp4](pitch/pitch_personal.mp4)

---

## 🖼️ Vista Previa de los Diagramas

### Diagrama 0 — Flujo general
![Diagrama 0](diagramas/diagrama_0.png)

### Flujo del Recepcionista
![Diagrama Recepcionista](diagramas/diagrama_recepcionista.png)

### Flujo del Inventario
![Diagrama Inventario](diagramas/diagrama_inventario.png)

### Modelo Entidad-Relación
![MER Tecnimar](base%20de%20datos/Tecnimar.png)

---

## 📂 Estructura del Repositorio

```text
├── base de datos/
│   ├── Tecnimar.png
│   └── taller_tecnimar.sql
├── diagramas/
│   ├── Diagrama_0.drawio
│   ├── Diagrama_Inventario.drawio
│   ├── diagrama_0.png
│   ├── diagrama_inventario.png
│   ├── diagrama_recepcionista.drawio
│   └── diagrama_recepcionista.png
├── documento/
│   └── proyecto_tecnimar_actualizado.docx
├── pitch/
│   └── pitch_personal.mp4
└── README.md
```
