# A1 · Formato Propio de Ficha Técnica (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 1 · Artefacto A1 (RAP 593060)  
**Estándares de referencia:** ISO/IEC 25010 (Modelo de Calidad de Sistemas y Software), ISO/IEC/IEEE 29148:2018 (Especificación de Requisitos) y directrices SENA para estructuración de propuestas técnicas.

---

## 1. Propósito del Formato

Este formato estándar de ficha técnica permite especificar de manera **objetiva, medible y neutral frente a marcas** todos los componentes de software, servicios en la nube, hardware e infraestructura requeridos para el funcionamiento de **BioSENA / SAB**, garantizando trazabilidad directa con los requisitos del SRS y comparabilidad transparente entre proveedores.

> **Regla de neutralidad tecnológica:** Ninguna ficha exige una marca o fabricante comercial único como requisito obligatorio; cuando se cita compatibilidad con un estándar o ecosistema (por ejemplo W3C WebAuthn, USB 2.0 o SQL estándar), se especifica la interfaz o norma abierta que permite múltiples proveedores equivalentes.

---

## 2. Plantilla Oficial de Ficha Técnica (`FT-BIO-STD-v1.0` — 15 Campos)

| # | Nombre del Campo | Descripción y Regla de Diligenciamiento |
|---|---|---|
| **1** | **Código de Ficha** | Identificador único con convención `FT-SW-XX` (software/servicio) o `FT-HW-XX` (hardware/infraestructura). |
| **2** | **Nombre del Componente / Bien / Servicio** | Denominación técnica genérica y funcional del elemento especificado. |
| **3** | **Categoría Tecnológica** | Clasificación obligatoria: `Software propio`, `Software base / Servicio`, `Infraestructura / Nube` o `Hardware / Periférico`. |
| **4** | **Versión / Edición de Referencia** | Versión mínima soportada o línea base técnica (ej. Python 3.12+, TLS 1.2+, USB 2.0+). |
| **5** | **Descripción Funcional y Rol en SAB** | Explicación concreta de la función que cumple dentro de la arquitectura en 3 capas de BioSENA. |
| **6** | **Requisitos y Casos de Uso Atendidos** | Trazabilidad explícita hacia los códigos `RF-SAB-XXX`, `RNF-SAB-XXX` y `CU-XX` del sistema. |
| **7** | **Características Técnicas Medibles** | Subtabla de **mínimo 6 características** con cuatro columnas obligatorias: *Parámetro*, *Valor requerido*, *Unidad de medida* y *Método de verificación*. Sin adjetivos ambiguos («rápido», «potente»). |
| **8** | **Cantidad y Unidad de Medida** | Cantidad exacta solicitada (ej. instancias, unidades físicas, licencias nominales o concurrentes) derivada de la variante asignada. |
| **9** | **Compatibilidad e Integraciones** | Protocolos, sistemas operativos, formatos de intercambio o APIs con las que debe interoperar sin fallos. |
| **10** | **Normas Legales y Estándares Aplicables** | Leyes vigentes (Ley 1581 de 2012, Ley 23 de 1982, etc.) y normas técnicas (ISO/IEC 25010, ISO/IEC 27001, WCAG 2.2) que rigen el componente. |
| **11** | **Seguridad, Privacidad y Continuidad** | Controles de cifrado, autenticación, control de acceso, respaldo (RPO/RTO) o protección de datos sensibles aplicables. |
| **12** | **Garantía, Soporte y Ciclo de Vida** | Tiempo mínimo de garantía, ventanas de soporte, actualizaciones de seguridad y vida útil esperada. |
| **13** | **Supuestos y Dependencias** | Condiciones previas de red, energía, navegador o infraestructura necesarias para su operación. |
| **14** | **Exclusiones y Restricciones** | Elementos explícitamente excluidos del alcance o restricciones legales/técnicas (incluyendo regla de no exigencia de marca única). |
| **15** | **Control Documental (Autor, Fecha y Fuente)** | Usuario de GitHub del autor, fecha de elaboración y enlaces de referencia oficial consultados. |

---

## 3. Estructura Visual para Diligenciamiento

```markdown
### FICHA TÉCNICA [FT-XX-00]: [Nombre del Componente]

| Campo | Especificación |
|---|---|
| 1. Código de ficha | |
| 2. Nombre del componente | |
| 3. Categoría tecnológica | |
| 4. Versión / Edición mínima | |
| 5. Descripción funcional y rol en SAB | |
| 6. Requisitos y casos de uso atendidos | |
| 8. Cantidad y unidad de medida | |
| 9. Compatibilidad e integraciones | |
| 10. Normas y estándares aplicables | |
| 11. Seguridad y continuidad | |
| 12. Garantía, soporte y ciclo de vida | |
| 13. Supuestos y dependencias | |
| 14. Exclusiones y neutralidad | |
| 15. Control documental y fuente | |

#### 7. Características Técnicas Medibles
| # | Parámetro técnico | Valor requerido | Unidad de medida | Método de verificación |
|---|---|---|---|---|
| 1 | | | | |
```
