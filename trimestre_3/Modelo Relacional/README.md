# 🗄️ Modelo Relacional — Sistema de Gestión de Inventario (Villa de Guaduas)

![MySQL](https://img.shields.io/badge/Motor_BD-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/Herramienta-MySQL_Workbench-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Finalizado-2EA44F?style=for-the-badge)

## 📋 Descripción General

Esta sección contiene el diseño y la evolución del **Modelo Relacional** de la base de datos (`villa_guaduas`) para el sistema de información enfocado en la **gestión de inventario de materias primas** de la microempresa **Villa de Guaduas** (Guaduas, Cundinamarca).

El modelo traduce las reglas de negocio identificadas en la fase de análisis a una estructura relacional normalizada, garantizando la integridad referencial, la trazabilidad de lotes y el control operativo de entradas y salidas de insumos.

---

## 🧩 Módulos de la Arquitectura de Datos

La base de datos está estructurada en **cuatro módulos funcionales** compuestos por **18 entidades** interrelacionadas:

| Módulo | Propósito Operativo | Entidades Principales |
| :--- | :--- | :--- |
| **👥 Colaboradores y Ubicación** | Administración de usuarios operativos, roles del sistema, tipos de identificación, ciudades y medios de contacto. | `colaborador`, `rol`, `tipo_identificacion`, `ciudad`, `telefono_colaborador` |
| **🚚 Proveedores y Dirección** | Registro de proveedores de materias primas, nomenclatura física de entrega, teléfonos y relación de suministro. | `proveedor`, `Direccion`, `telefono_proveedor`, `materia_prima_proveedor` |
| **📦 Inventario y Ubicación Física** | Control de materias primas, saldos actuales, alertas de stock mínimo, unidades de medida, categorías y distribución física en bodega. | `materia_prima`, `categoria`, `unidad_medida`, `estante`, `zona` |
| **🔄 Movimientos y Lotes** | Trazabilidad de transacciones de entrada y salida, control de vencimientos por lote (PEPS) y respaldo documental. | `movimiento`, `detalle_movimiento`, `lote`, `documento_soporte` |

---

## ⚙️ Características Técnicas del Diseño

* **Integridad Referencial:** Definición estricta de llaves primarias (`PK`), llaves foráneas (`FK`) y restricciones de obligatoriedad (`NN`) para evitar registros huérfanos o inconsistentes.
* **Control de Trazabilidad:** Separación entre el catálogo general de materias primas y sus lotes específicos (`lote`), permitiendo gestionar fechas de expedición, vencimiento y costos unitarios por movimiento.
* **Escalabilidad:** Normalización de atributos multivaluados (teléfonos y direcciones) y resolución de relaciones muchos a muchos (`N:M`) mediante tablas intermedias.
* **Documentación Integrada:** Cada tabla y columna cuenta con comentarios descriptivos dentro del esquema para la generación automatizada del diccionario de datos.

---

## 🛠️ Herramientas Utilizadas

* **Modelado y Diseño:** MySQL Workbench (`.mwb`)
* **Motor de Base de Datos Objetivo:** MySQL
* **Control de Versiones:** Git & GitHub

---

## 👨‍💻 Equipo de Desarrollo

**Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) — Ficha `3411004`  
**Centro de Formación:** Centro de Electricidad, Electrónica y Telecomunicaciones (CEET) — SENA

* Daniel Ricardo Borbón Sandoval
* Cristhian Felipe Ariza Torres
* Miguel Ángel Dorado Colorado
* Yersy Esteban Carrillo Olivera
