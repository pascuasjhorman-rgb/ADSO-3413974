# B6 · Lista de Verificación Contractual, Matriz de Términos de Referencia y ANS (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 2 · Artefacto B6 (RAP 593061)  

> **Estado respecto a la Variante del Escenario:** La estructura completa de los tres instrumentos contractuales y técnicos está definida. Las cifras de **disponibilidad objetivo mensual** y **umbrales numéricos derivados** marcados con **`[PENDIENTE_VARIANTE]`** se completarán en cuanto el instructor asigne la variante (A, B, C o D) y se consolide la validación con la contraparte.

---

## Parte A · Lista de Verificación de Elementos para el Contrato (14 Elementos)

Verificación previa a la firma del contrato confirmando dónde queda respaldado cada elemento obligatorio dentro de la propuesta técnica [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) y sus anexos:

| # | Elemento Contractual Obligatorio | Estado | Sección donde se Cumple / Verifica | Observación Clave para Redacción Legal |
|---|---|---|---|---|
| **1** | **Identificación de las partes** | Cumple | Encabezado y Sec. 7 (`Equipo y Contraparte`) | Definir razón social, representante legal y NIT del contratante y proveedor en minuta final (datos públicos ficticios en repositorio académico). |
| **2** | **Objeto del contrato** | Cumple | Sec. 1 (`Resumen Ejecutivo`) | Desarrollo, configuración, despliegue y soporte por 36 meses de BioSENA / SAB. |
| **3** | **Alcance detallado (inclusiones y exclusiones)** | Cumple | Sec. 3 (`3.1 Inclusiones` y `3.2 Exclusiones`) | Limita responsabilidades sobre enlaces ISP y equipos cliente `N1`. |
| **4** | **Valor total y desglose tributario (IVA)** | En curso | Sec. 8 y `02-presupuesto-sw-hw.xlsx` | Valor cerrado en COP discriminando subtotal, contingencia, utilidad e IVA 19 % (`[PENDIENTE_VARIANTE]`). |
| **5** | **Forma e hitos de pago** | Cumple | Sec. 11 (`Condiciones Comerciales`) | Esquema `30 %` (H1+H2), `40 %` (H3+H4) y `30 %` (H5 entrega final). |
| **6** | **Plazos de ejecución y cronograma** | Cumple | Sec. 6 (`EDT y Ruta Crítica`) | `46` días hábiles de implementación con 5 hitos medibles (`H1` a `H5`). |
| **7** | **Entregables verificables** | Cumple | Sec. 3, Sec. 5 y Sec. 6 | Software desplegado, DDL MariaDB 3FN, manuales, capacitaciones y 4 fichas técnicas `G3-P1`. |
| **8** | **Criterios de aceptación formal** | Cumple | Sec. 5, Sec. 6 (`H4`) y `G3-P1/02-fichas` | Cero fallos críticos, latencia `p95 <= 3,0 s`, tasa de duplicación `0` y actas de pruebas firmadas. |
| **9** | **Garantías (software y hardware)** | Cumple | Sec. 10 (`Garantías y Soporte`) | `12` meses garantía correctiva de software + `12` meses garantía comercial lectores `FT-HW-02`. |
| **10** | **Propiedad intelectual y titularidad** | Cumple | Sec. 11 y `G3-P1/03-referente` / `04-licencias` | Resguardo derechos morales; cesión patrimonial escrita o licencia institucional según Ley 23/1982 y Decisión 351/1993. |
| **11** | **Confidencialidad y datos personales (Ley 1581)** | Cumple | Sec. 11 y `G3-P1/03-referente` | Contrato de **transmisión de datos** (Decreto 1074/2015), datos biométricos cifrados y supresión al finalizar programa. |
| **12** | **Acuerdos de Niveles de Servicio (ANS / SLA)** | En curso | Sec. 10 y Parte C de este documento | Métricas cuantificadas de disponibilidad (`[PENDIENTE_VARIANTE]`), respuesta, RPO/RTO y compensaciones. |
| **13** | **Causales de terminación y multas/remedios** | Cumple | Sec. 10, Parte C (ANS) y Sec. 11 | Terminación por mutuo acuerdo, incumplimiento grave de SLA tras ventana de cura o fuerza mayor. |
| **14** | **Vigencia de la oferta y del contrato** | Cumple | Sec. 12 (`Vigencia`) | Oferta válida por `30` días calendario; operación y soporte proyectados a `36` meses. |

---

## Parte B · Matriz de Cumplimiento de Términos de Referencia — TdR (8 Requisitos)

Simulación estructurada de los requisitos técnicos mínimos exigidos por la entidad contratante (*Términos de Referencia*) frente a la propuesta BioSENA:

| ID TdR | Requisito de Términos de Referencia | Estado | Evidencia en Propuesta / Artefactos G3 |
|---|---|---|---|
| **TDR-01** | Solución web responsiva accesible desde dispositivos móviles y escritorio ($\ge 320\text{ px}$) cumpliendo accesibilidad WCAG 2.1/2.2 AA. | **Cumple** | Propuesta Sec. 4 (`N1`), Ficha `FT-SW-01` (#6) y referente `G3-P1/03-referente` (#4). |
| **TDR-02** | Control de duplicidad de asistencia y prevención de fraude mediante código dinámico y biometría o ruta alternativa sin perjuicio académico. | **Cumple** | Propuesta Sec. 3.1 y 4 (`QR 15 s`, `Strategy WebAuthn/Facial/Manual`, `UNIQUE` en MariaDB). |
| **TDR-03** | Tratamiento legal de datos sensibles biométricos conforme a Ley 1581 de 2012 y Decreto 1074 de 2015, sin exponer imágenes crudas. | **Cumple** | Referente `G3-P1/03-referente` (#1), Ficha `FT-SW-01` y política `POL-SEC-02`. |
| **TDR-04** | Especificaciones técnicas y hardware sin restricción de marca propietaria única ni dependencias copyleft restrictivas sin declarar. | **Cumple** | Formato neutral `FT-BIO-STD-v1.0` (`A1`), Fichas `FT-HW-01/02` (`A2`) e inventario `MIT/BSD` (`A4`). |
| **TDR-05** | Capacidad concurrente, número de sedes y disponibilidad mensual acordes con el escenario asignado al proyecto. | **Pendiente variante** | Se ajustan cifras exactas al confirmar variante A/B/C/D en `FT-SW-01`, `FT-HW-01`, `A5` y Parte C. |
| **TDR-06** | Presupuesto detallado a 36 meses con análisis de riesgos, contingencia e IVA discriminado dentro del tope asignado. | **Pendiente variante** | Matriz de 7 riesgos lista en Sec. 9; cifras e IVA en `02-presupuesto-sw-hw.xlsx` tras variante. |
| **TDR-07** | Plan de trabajo detallado con EDT verificable, hitos de control y determinación matemática de ruta crítica. | **Cumple** | Propuesta Sec. 6 (`12` tareas EDT, duración, predecesoras, ES/EF/LS/LF y holguras: `46` días hábiles). |
| **TDR-08** | Garantía mínima de 12 meses sobre software y hardware, más plan de copias de seguridad (RPO $\le 24\text{ h}$, RTO $\le 4\text{ h}$). | **Cumple** | Propuesta Sec. 10, Fichas `FT-SW-02` / `FT-HW-02` y Parte C de este documento. |

---

## Parte C · Acuerdos de Niveles de Servicio — ANS / SLA (4 Métricas Medibles)

| # | Métrica ANS | Valor Objetivo Comprometido | Ventana de Medición | Fuente / Instrumento de Medición | Compensación / Remedio por Incumplimiento |
|---|---|---|---|---|---|
| **ANS-01** | **Disponibilidad mensual del servicio web y API** | **`[PENDIENTE_VARIANTE]`** *(ej. 99,0 % / 99,5 % / 99,9 % mensual)* | Continua `24×7` consolidada al cierre de cada mes calendario (excluyendo ventanas de mantenimiento pactadas con 48 h de aviso). | Sonda HTTP automática externa cada `60 s` sobre `/api/salud` + logs de Uvicorn/Nginx (`N4`). | Crédito en la tarifa de operación/soporte mensual equivalente al `5 %` por cada `0,5 %` de desviación debajo del objetivo (tope `20 %` mensual). |
| **ANS-02** | **Tiempo de respuesta API de marcación y consulta (p95)** | **`<= 3,0 s`** para el `95 %` de peticiones en carga nominal | Medición continua por ventanas horarias pico (`06:45–08:30`, `12:45–14:30`, `17:45–19:00` COT). | Registros de latencia en proxy `Nginx` (`$request_time`) y reporte mensual de APM. | Si el p95 supera `3,0 s` en más de `3` días del mes, el proveedor ejecuta optimización de índices/workers sin costo en `<= 5` días hábiles. |
| **ANS-03** | **Respaldo y recuperación ante fallas graves (RPO / RTO)** | **`RPO <= 24 h`** y **`RTO <= 4 h`** | Verificación diaria de backups (`23:00`) + simulacro trimestral programado. | Registro de ejecución `cron` + checksum GPG en almacenamiento externo (`N4`) y acta de simulacro. | Reejecución correctiva inmediata y extensión sin costo de `1` mes de soporte por incidente donde se exceda el RTO pactado. |
| **ANS-04** | **Atención y resolución de incidentes críticos (Severidad 1)** | Primera respuesta **`<= 30 min`** · Solución/mitigación **`<= 4 h`** | Horario operativo académico (`Lunes a Sábado 06:00–22:00` COT). | Sistema de tickets de soporte con marca de tiempo de apertura y cierre validado por contraparte. | Descuento del `3 %` de la mensualidad de soporte por cada incidente crítico no mitigado dentro del umbral `4 h`. |
