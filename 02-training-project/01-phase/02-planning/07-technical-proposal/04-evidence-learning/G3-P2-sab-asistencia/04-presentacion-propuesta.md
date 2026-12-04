# B4 · Presentación de Negociación y Guion de 10 Minutos (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 2 · Artefacto B4 (RAP 593061)  
**Archivo de diapositivas (10 diapositivas):** [`04-presentacion-propuesta.pptx`](./04-presentacion-propuesta.pptx)  

---

## 1. Declaración Formal del Propósito de Negociación

* **Objetivo de la reunión:** Presentar la solución técnica y financiera **BioSENA / SAB** bajo escenario **Variante B** (`120` usuarios, `30` concurrentes, `2` sedes) buscando aprobar alcance, cronograma de `46` días hábiles y presupuesto de **`$58.729.720 COP` (Año 1 con IVA)**.
* **Posición Ideal:** Suscripción completa a `36` meses (`$81.927.160 COP` con IVA), margen comercial del `15 %`, SLA `99,5 %`, `5` lectores USB HID (`FT-HW-02`) e hitos de pago `30 % / 40 % / 30 %`.
* **Posición Mínima Aceptable:** Reducir margen comercial hasta `10 %` (piso Año 1 con IVA $\approx$ **`$54.520.000 COP`**) o ajustar hasta `5` días hábiles en tareas con holgura, **sin sacrificar controles de Ley 1581 de 2012, cifrado ni respaldos RPO/RTO**.
* **MAAN (Mejor Alternativa a un Acuerdo Negociado):** Desplegar fase piloto acotada a `1` sede únicamente con flujo QR/PIN sin adquisición de lectores USB físicos, conservando la propiedad intelectual total del código para futuras licitaciones.

---

## 2. Guion Cronometrado de Exposición (10 Minutos — Orden del Interés del Cliente)

| Tiempo | Diapositivas | Bloque Temático | Guion Clave y Cifras Coherentes |
|---|---|---|---|
| **0:00 – 1:30** | **Slides 1 y 2** | **Apertura y Problema** | Presentar el diagnóstico medido: hoy se pierden hasta `45` minutos por jornada en llamados manuales en 3 checkpoints (`SOFIA Plus`), con errores de registro y riesgos frente a la Ley 1581. |
| **1:30 – 3:00** | **Slide 3** | **Beneficios para el Negocio** | Reducción del registro a `<= 30 s` por aprendiz, cero duplicidad transaccional (`UNIQUE`), reportes inmediatos PDF/XLSX y cumplimiento integral de Habeas Data con ruta sin biometría (`RN-015`). |
| **3:00 – 5:00** | **Slides 4 y 5** | **Solución, Arquitectura y Ley** | Mostrar los 5 nodos (`N1–N5`), stack Python/FastAPI + MariaDB 3FN, VPS DigitalOcean `4 vCPU / 8 GB / 160 GB`, `5` lectores HID 4500 y 100 % de librerías MIT/BSD sin riesgo copyleft. |
| **5:00 – 7:00** | **Slide 6** | **Costos e Inversión (`B2`)** | Subtotal operativo Año 1 `$38.739.800` + Contingencia `$3.210.000` (`8,29 %`) + Margen 15 % + IVA 19 % = **`$58.729.720 COP` Año 1** (`$11.270.280` debajo del tope `$70M`). Flujo 36 meses `$81.927.160`. |
| **7:00 – 8:30** | **Slides 7 y 8** | **Plazo, Riesgos y ANS** | Cronograma de `46` días hábiles (ruta crítica explicada), garantía de `12` meses y SLA `99,5 %`, `API p95 <= 3,0 s`, `RPO <= 24 h`, `RTO <= 4 h`. |
| **8:30 – 10:00** | **Slides 9 y 10** | **Objeciones y Cierre** | Responder las 4 objeciones clave (ver tabla inferior), revisar los 14 puntos del contrato y abrir espacio para sugerencias en el **Acta de Validación (`B5`)**. |

---

## 3. Objeciones Anticipadas y Respuestas Objetivas (4 Objeciones)

| # | Objeción Anticipada del Cliente | Respuesta Preparada Basada en Criterios Objetivos |
|---|---|---|
| **1** | *«Vultr cuesta menos al mes ($192.000 vs. $230.400 de DigitalOcean), ¿por qué no el más barato?»* | En el comparativo ponderado (`B1`), DigitalOcean obtiene **`92,1` pts vs. `88,2` pts** porque incluye **`5 TB` de transferencia mensual** (25 % más que Vultr) y panel de snapshots más maduro por apenas `$38.400/mes` de diferencia. |
| **2** | *«El valor inicial supera lo que pensábamos desembolsar de contado en el primer mes.»* | El total Año 1 (`$58.729.720`) ya está **`16,1 %` debajo del tope de `$70.000.000`**. Además se divide en hitos `30 / 40 / 30` según entregas verificables, y dentro del margen de negociación podemos ajustar hasta el piso mínimo sin reducir seguridad. |
| **3** | *«¿Qué pasa si un aprendiz no quiere registrar su huella o si se cae internet en una sede?»* | La Ley 1581 prohíbe condicionar el servicio al dato biométrico sensible; por eso BioSENA trae la ruta supervisada sin biometría (`RN-015`) y el modo de contingencia manual del instructor (`POL-SEC-05`). |
| **4** | *«Si contratamos la plataforma, ¿qué derechos legales tenemos sobre código y datos?»* | Según la Ley 23 de 1982 y Decisión 351 de 1993, el cliente recibe licencia institucional o cesión patrimonial escrita al completar pagos; sobre datos personales, el cliente es Responsable y el proveedor firma contrato de **transmisión** como Encargado. |
