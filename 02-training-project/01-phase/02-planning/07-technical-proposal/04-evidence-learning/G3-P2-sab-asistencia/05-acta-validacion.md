# B5 · Acta de Validación de la Propuesta Técnica con Contraparte (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Ficha:** 3413974 · **Entregable:** Guía 3 · Producto 2 · Artefacto B5 (RAP 593061)  

---

## 1. Datos de la Reunión de Validación

| Campo | Registro de Validación |
|---|---|
| **Fecha y hora de realización** | `2026-12-03` · `20:30` – `21:05` COT *(fecha anterior a la entrega del `2026-12-05 06:00 a. m.`)* |
| **Medio de realización** | Sesión sincrónica virtual (Google Meet) + confirmación escrita en canal de equipo |
| **Propósito de la sesión** | Presentar la propuesta `v1.0` (`B4`), recoger observaciones de negocio y negociar ajustes técnicos, económicos y de ANS. |
| **Proponente / Autor** | `@pascuasjhorman-rgb` *(Líder Técnico / Proveedor BioSENA)* |
| **Contraparte (Cliente simulado)** | **`@CARDOZO869`** *(Rol: Representante Cliente / Coordinación Académica SENA — persona distinta del autor)* |
| **Documento base revisado** | [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md), [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) y [`04-presentacion-propuesta.pptx`](./04-presentacion-propuesta.pptx) |

---

## 2. Registro y Clasificación de Sugerencias / Objeciones de la Contraparte (`4` Sugerencias)

| ID | Sugerencia u Objeción Planteada por `@CARDOZO869` | Requisito Verificable Resultante | Clasificación | Prioridad | Justificación Técnica y de Negocio | Efecto Cuantificado en Costo, Plazo y Riesgo |
|---|---|---|---|---|---|---|
| **SUG-01** | *«El tiempo de respuesta de soporte ante incidentes críticos (`30 min` / `4 h`) es alto si falla un lector al inicio de clases; requerimos atención más rápida y `1` lector biométrico adicional para tener respaldo directo en cada sede sin subir mucho el precio.»* | **`REQ-VAL-01`:** Modificar `ANS-04` a primera respuesta `<= 15 min` y mitigación `<= 2 h` en horario académico, aumentar `FT-HW-02` de `5` a **`6` lectores USB HID**, y ajustar margen comercial de `15 %` a **`13 %`** para compensar parcialmente el costo. | **Negociada** | **Alta** | Con `6` lectores (`3` por sede incluyendo contingencia local) y guardia reforzada `ANS-04` se evita paralizar llamadas a lista en picos de 07:00/13:00/18:00 h; ceder `2` puntos de margen (aún dentro de la posición mínima `10 %`) mantiene la oferta altamente competitiva. | **Costo:** `+$260.000` hardware único (`1` lector) + `+$70.000/mes` soporte guardia (`+$840.000` Año 1 / `+$2.520.000` 36 m).<br>**Plazo:** `+0` días.<br>**Riesgo `R1`:** Probabilidad baja de `20 %` a **`10 %`** (`-$120.000` en reserva). |
| **SUG-02** | *«Necesitamos arrancar el piloto un par de días antes del cierre de trimestre; ¿pueden recortar al menos `2` días hábiles del cronograma de `46` días?»* | **`REQ-VAL-02`:** Reducir la ruta crítica de `46` a **`44` días hábiles** mediante automatización Docker Compose en `T5.1` (`4 d` $\to$ `3 d`) y ejecución paralela parcial de pruebas de carga en `T4.1` (`6 d` $\to$ `5 d`). | **Aceptada** | **Alta** | La contenerización Docker ya contemplada en `N2`/`N3` permite automatizar despliegue y reducir `1` día en `T5.1` y `1` día en `T4.1` sin degradar cobertura de pruebas OWASP ni `p95 <= 3 s`. | **Costo:** `$0` (mejora de proceso).<br>**Plazo:** **`-2 días hábiles`** en ruta crítica (`46 d` $\to$ **`44 d`**).<br>**Riesgo:** Neutro (`0`). |
| **SUG-03** | *«Los instructores rotan frecuentemente; necesitamos que la capacitación incluya cápsulas cortas en video HD y una guía paso a paso de contingencia sin internet.»* | **`REQ-VAL-03`:** Adicionar `4 h` de producción de cápsulas en video HD y guía rápida de contingencia offline (`POL-SEC-05`) dentro del paquete de Capacitación (`24 h` $\to$ **`28 h`**). | **Aceptada** | **Media** | Reduce la curva de aprendizaje de nuevos instructores y disminuye tickets repetitivos de soporte operativo en las 2 sedes. | **Costo:** **`+$180.000`** Año 1 único (`4 h × $45.000`).<br>**Plazo:** `+0` días (se produce en paralelo durante `T3.3`). |
| **SUG-04** | *«Queremos que el sistema guarde dentro de la `bitacora_auditoria` la fotografía completa capturada y la imagen de huella sin cifrar para verla directamente en el panel del Superadmin.»* | *No genera requisito en software (`N/A` — mantenemos bitácora sin biometría cruda).* | **Rechazada** | **Media** | **Argumento técnico y legal:** 1) Viola los **Arts. 5 y 6 de la Ley 1581 de 2012** y el principio de minimización de datos sensibles biométricos. 2) Contradice la regla `RN-022` del `SRS-SAB-001` v2.3 (*«Las bitácoras jamás almacenan imágenes ni plantillas crudas»*). 3) Incrementaría `>800 %` el almacenamiento y expondría evidencia crítica ante accesos indebidos (**Ley 1273 de 2009 art. 269F**). La auditoría conserva solo `id_usuario`, `id_sesion`, `marca_tiempo`, `ip`, `modalidad` y `resultado`. | **Costo:** `$0`.<br>**Plazo:** `+0` días.<br>**Riesgo:** Previene incremento crítico de exposición en `R4`. |

---

## 3. Resumen de Parámetros Técnicos y Económicos Modificados (Base para Propuesta `v1.1`)

| # | Parámetro Modificado | Valor Antes (`v1.0`) | Valor Después (`v1.1`) | Motivo del Ajuste | Impacto Cuantificado (Costo / Plazo / Riesgo) |
|---|---|---|---|---|---|
| **1** | **Cantidad de lectores biométricos (`FT-HW-02`) y SLA soporte crítico (`ANS-04`)** | `5` lectores (`$1.300.000`) · `ANS-04: <= 30 min / <= 4 h` (`$350.000/mes`) · Margen `15 %` | **`6` lectores** (`$1.560.000`) · **`ANS-04: <= 15 min / <= 2 h`** (`$420.000/mes`) · **Margen `13 %`** | Garantizar repuesto inmediato en ambas sedes y atención rápida en horas pico (`SUG-01`). | Subtotal Año 1 `+$1.100.000`; `R1` baja `20 % -> 10 %` (`-$120.000` contingencia); con margen reducido a `13 %`, el precio Año 1 con IVA pasa de `$58.729.720` a **`$58.966.278`** (`+$236.558`, aún `$11,03M` bajo tope). |
| **2** | **Plazo total cronograma (Ruta Crítica `T4.1` + `T5.1`)** | `46` días hábiles (`T4.1: 6 d`, `T5.1: 4 d`) | **`44` días hábiles** (`T4.1: 5 d`, `T5.1: 3 d`) | Acelerar entrada en operación piloto antes del cierre de trimestre (`SUG-02`). | **`-2 días hábiles`** en fecha de entrega (`H5`); `$0` sobrecosto. |
| **3** | **Alcance de Capacitación (cápsulas video HD y guía offline)** | `24 h` (`$1.080.000`) | **`28 h`** (`$1.260.000`) | Facilitar inducción continua de instructores rotativos (`SUG-03`). | **`+$180.000`** costo directo único; `+0` días en ruta crítica. |

---

## 4. Confirmación Escrita de la Contraparte

> **Constancia de validación por escrito (`2026-12-03`):**  
> *«Yo, **`@CARDOZO869`**, en calidad de contraparte asignada para la revisión de la propuesta técnica BioSENA / SAB (Ficha 3413974, Variante B), confirmo que participé en la sesión de presentación del `2026-12-03`, formulé las cuatro observaciones registradas (`SUG-01` a `SUG-04`), revisé la justificación legal de rechazo de `SUG-04` (Ley 1581 de 2012) y apruebo los ajustes cuantificados de plazo (`44` días), inventario (`6` lectores), capacitación (`28 h`), `ANS-04` (`<= 15 min / <= 2 h`) y precio Año 1 actualizado (`$58.966.278 COP` con IVA) para su incorporación en la Propuesta Ajustada `v1.1`».*
>
> *Confirmado por escrito vía canal oficial del equipo el `2026-12-03 21:05 COT` — Contraparte: **`@CARDOZO869`**.*
