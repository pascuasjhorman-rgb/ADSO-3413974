# B7 · Propuesta Técnica Ajustada del Proyecto BioSENA / SAB — Versión 1.1

**Proyecto:** Sistema de Asistencia Biométrica y Control Operativo (**BioSENA / SAB**)  
**Referencia del caso:** `SRS-SAB-001` (v2.3) · **Ficha:** 3413974 · **Autor:** `@pascuasjhorman-rgb`  
**Contraparte validadora:** `@CARDOZO869` *(Acta [`05-acta-validacion.md`](./05-acta-validacion.md))*  
**Entregable:** Guía 3 · Producto 2 · Artefacto B7 (RAP 593061 y 593062)  
**Variante del escenario:** **Variante B** (`120` usuarios totales, `30` concurrentes pico, `2` sedes —Comercio e Industria—, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`)  
**Versión vigente:** **`1.1`** · **Fecha:** `2026-12-03`  

---

## 0. Control de Cambios (`v1.0` $\to$ `v1.1` tras Negociación con Contraparte)

| Versión | Fecha | Autor | Contraparte | Descripción Detallada de Cambios Respecto a `v1.0` | Documentos Sincronizados |
|---|---|---|---|---|---|
| **`1.0`** | `2026-12-03` | `@pascuasjhorman-rgb` | — | Línea base inicial de 12 secciones bajo Variante B (`5` lectores, `24 h` capacitación, `46` días hábiles, margen `15 %`, Año 1 `$58.729.720`). | `03-propuesta-tecnica-v1.0.md` |
| **`1.1`** | `2026-12-03` | `@pascuasjhorman-rgb` | `@CARDOZO869` | 1) Incremento de `5` a **`6` lectores USB HID** (`+$260.000`), mejora **`ANS-04` (`<= 15 min` resp. / `<= 2 h` sol.)** (`+$70.000/mes` soporte) y ajuste margen `15 % -> 13 %` (`SUG-01`); reducción riesgo `R1` de `20 % -> 10 %` (contingencia `$3.210.000 -> $3.090.000`).<br>2) Reducción cronograma de `46` a **`44` días hábiles** en `T4.1`/`T5.1` (`SUG-02`).<br>3) Ampliación capacitación a **`28 h`** con video HD offline (`+$180.000`, `SUG-03`).<br>4) Rechazo documentado de `SUG-04` por Ley 1581/2012. | `07-propuesta-tecnica-v1.1.md`, `02-presupuesto-sw-hw.xlsx`, `06-contrato-tdr-ans.md`, `05-acta-validacion.md` |

---

## 1. Resumen Ejecutivo (`v1.1`)

La presente propuesta técnica y comercial consolidada (**versión `1.1`**) incorpora los acuerdos alcanzados con la contraparte **`@CARDOZO869`** en la sesión de validación del `2026-12-03`, optimizando los tiempos de entrega y fortaleciendo los acuerdos de soporte y respaldo en aula para la construcción y operación por `36` meses de **BioSENA / SAB** (*Sistema de Asistencia Biométrica y Control Operativo de Formación*).

El sistema resuelve la pérdida de hasta `45` minutos efectivos por jornada ocasionada por el llamado manual en `SOFIA Plus`, mediante una aplicación web modular en 3 capas con QR rotativo cada `15 s`, verificación biométrica desacoplada (*WebAuthn/Facial*) y ruta alternativa supervisada bajo cumplimiento estricto de la **Ley 1581 de 2012**.

- **Alcance de usuarios / sedes:** **`120` usuarios totales (`30` concurrentes pico) en `2` sedes piloto (Comercio e Industria)**
- **Hardware incluido en sitio (`v1.1`):** **`6` lectores biométricos USB HID DigitalPersona 4500** (`3` por sede incluyendo contingencia local inmediata)
- **Duración total de implementación ajustada (Ruta Crítica `v1.1`):** **`44` días hábiles** (`8,8` semanas calendario)
- **Precio total de venta Año 1 `v1.1` (con Contingencia `7,72 %`, Margen `13 %` e IVA `19 %`):** **`$58.966.278 COP`** *(apenas `+$236.558` frente a `v1.0`, manteniéndose **`$11.033.722` (`15,8 %`) debajo del tope de `$70.000.000`**)*
- **Inversión integral proyectada a 36 meses `v1.1` (con IVA):** **`$83.928.375 COP`**
- **Disponibilidad objetivo (`ANS-01`) y atención crítica (`ANS-04` `v1.1`):** **`>= 99,5 %` mensual** · Primera respuesta **`<= 15 min`** / mitigación **`<= 2 h`**

---

## 2. Entendimiento de la Necesidad

A partir del diagnóstico cuantitativo y de observación documentado en el repositorio (`03-execute/16-week/02-optional-activity/registro de asistencia.md` y `03-execute/23-week/02-optional-activity/Sistema_Asistencia_1.1 (1).txt`), la gestión actual en las sedes presenta cuatro problemáticas críticas:

1. **Pérdida acumulada de tiempo instructivo:** El registro manual por jornada para una ficha de ~30 aprendices tarda entre `8` y `15` minutos por checkpoint. En jornadas de tres momentos diarios (inicio, receso y cierre), el instructor invierte hasta **`45` minutos diarios** en gestión administrativa.
2. **Baja trazabilidad y riesgo de alteración:** Las planillas manuales carecen de sello horario del servidor, facilitando omisiones o suplantación sin auditoría inmutable.
3. **Ausencia de alertas e historial consolidado:** No existen incidencias automáticas ante fallos reiterados ni gestión digital centralizada de excusas con soportes.
4. **Riesgo normativo (Ley 1581 de 2012):** El tratamiento no estructurado de identidad sin autorización explícita o sin ruta alternativa vulnera el régimen legal de datos sensibles biométricos.

---

## 3. Alcance de la Solución (Inclusiones, Exclusiones y Supuestos Ajustados `v1.1`)

### 3.1 Inclusiones
- Diseño, desarrollo, pruebas y despliegue del sistema web **BioSENA / SAB** cubriendo los **30 Casos de Uso** y **100 Requisitos Funcionales** del `SRS-SAB-001` v2.3:
  - Módulo **Aprendiz:** marcación QR (`15 s`) + biometría (`WebAuthn`/facial) o código manual (`60 s`), historial, competencias y radicación de excusas (`<= 10 MB`).
  - Módulo **Instructor:** apertura/cierre de sesiones sin cruce de horario, proyección QR, monitoreo en tiempo real, contingencia manual auditada y exportación en **PDF** y **XLSX**.
  - Módulo **Superadmin:** gestión de sedes, fichas, programas, ambientes, horarios, novedades, bitácora *append-only* (sin almacenar imágenes ni plantillas crudas, ratificado tras rechazo de `SUG-04`) y supresión al egreso (`CU-17`).
- Aprovisionamiento de base de datos relacional normalizada en **3FN (`12` tablas en MariaDB InnoDB)**.
- Suministro de **`6` lectores biométricos USB HID (`FT-HW-02`)** (`3` por sede), VPS Cloud **DigitalOcean (`4 vCPU / 8 GB / 160 GB SSD`, `N2`/`N3`)**, almacenamiento externo `N4` (`250 GB`) y **`28 h` de capacitación** incluyendo cápsulas de video HD y guía offline (`SUG-03`).

### 3.2 Exclusiones
- Provisión de enlaces ISP de las sedes, cableado estructurado o equipos PC/smartphones de usuarios finales (`N1`).
- Integración RPA no autorizada con plataformas externas cerradas (la interoperabilidad es vía PDF/XLSX).
- Desarrollo de apps móviles compiladas nativas (operación web 100 % *responsive* desde `320 px`).

### 3.3 Supuestos Operativos y del Escenario
- Se adopta la **Variante B** (`120` usuarios, `30` concurrentes, `2` sedes, `99,5 %` SLA, tope `$70M`) declarando el ajuste frente al `99,0 %` base del SRS como supuesto del ejercicio contratado (Anexo A). Las sedes disponen de acceso HTTPS (`443`) estable.

---

## 4. Solución Propuesta y Arquitectura de Software y Despliegue

El sistema implementa una **Arquitectura Modular en 3 Capas** (Presentación SPA, Backend REST en Python 3.12 + FastAPI y Persistencia en MariaDB 10.4 InnoDB) con patrones **Strategy** (*WebAuthn / Facial / Ruta Manual*) y **Facade** (`AsistenciaFacade`).

![Diagrama de Arquitectura y Despliegue BioSENA G3](./03-diagrama-arquitectura-despliegue.png)

| Nodo en Diagrama | Función y Componentes Alojados | Protocolos y Puertos | Vínculo Presupuesto `B2` (`v1.1`) |
|---|---|---|---|
| **N1 · Cliente Web** | SPA HTML5/CSS3/JS *responsive* (`>= 320 px`, WCAG 2.2 AA), lector QR y WebAuthn. | Salida `HTTPS / TLS 1.2+` (TCP `443`). | Equipos cliente excluidos; UI y `28 h` capacitación cubiertas. |
| **N2 · Proxy & Core API** | VPS Ubuntu 22.04 LTS (`DigitalOcean 4 vCPU / 8 GB`): Nginx TLS + *Rate Limit* + FastAPI/Uvicorn (`COMP-01`..`06`) + NTP. | Público TCP `443`; interno `:8000`; salida privada TCP `3306`. | Talento Humano, VPS DigitalOcean (`$230.400/m`) y dominio TLS. |
| **N3 · Base de Datos** | MariaDB 10.4+ InnoDB (`sab_asistencia`, 12 tablas 3FN, `UNIQUE(id_sesion, id_aprendiz)`, bitácora *append-only*). | Escucha privada TCP `3306` (cerrada a Internet). | Modelado BD, conector `PyMySQL` (`MIT`), licencias `$0`. |
| **N4 · Backups & Monitoreo** | Cron `23:00` `mysqldump` cifrado GPG hacia Object Storage `250 GB` + monitoreo `/api/salud` + guardia SLA `ANS-04` (`v1.1`). | SFTP/TLS externo hacia Storage (`250 GB`). | Storage `$20.000/m` y soporte reforzado **`$420.000/m` (`v1.1`)**. |
| **N5 · Periférico Aula** | **`6` lectores biométricos USB HID DigitalPersona 4500 (`FT-HW-02`)** (`2` activos + `1` respaldo local por sede). | `USB 2.0+` hacia estación `N1` en HTTPS. | Hardware **`$1.560.000` (`6 × $260k`)** + montaje `$180.000`. |

---

## 5. Especificaciones Técnicas, Licenciamiento y Cumplimiento Normativo

Las especificaciones medibles y el marco legal completo integran el **Producto 1 (`G3-P1-sab-asistencia/`)**:
- **Formato `FT-BIO-STD-v1.0` (`15` campos) y 4 Fichas Técnicas:** `FT-SW-01`, `FT-SW-02`, `FT-HW-01` y `FT-HW-02` *(ajustado en `v1.1` de `5` a `6` lectores USB en ejecución)* ([`01-formato-ficha-tecnica.md`](../G3-P1-sab-asistencia/01-formato-ficha-tecnica.md), [`02-fichas-tecnicas-diligenciadas.md`](../G3-P1-sab-asistencia/02-fichas-tecnicas-diligenciadas.md)).
- **Referente Legal (`2026-12-01`):** **Ley 1581 de 2012** y **Decreto 1074 de 2015** (datos sensibles biométricos, consentimiento previo, ruta sin biometría y contrato de transmisión cloud), **Ley 23 de 1982** y **Decisión Andina 351 de 1993** (derechos morales/patrimoniales y registro DNDA), **Ley 1273 de 2009** y estándares **ISO/IEC 25010 / 27001 / WCAG 2.2 AA**, claramente separados de las reglas internas (`GOB-01`..`06`, `RN-001`..`029`) ([`03-referente-tecnico-normatividad.md`](../G3-P1-sab-asistencia/03-referente-tecnico-normatividad.md)).
- **Licenciamiento (`A4`):** Pila `100 %` libre de conflicto copyleft mediante librerías permisivas (**MIT/BSD/ISC**, `PyMySQL` MIT aislado del servidor MariaDB GPLv2) y licencia propietaria institucional para BioSENA ([`04-dimensionamiento-licencias.md`](../G3-P1-sab-asistencia/04-dimensionamiento-licencias.md)).

---

## 6. Metodología, EDT (12 Tareas) y Cronograma Ajustado (`44` Días Hábiles `v1.1`)

Ejecución **Scrum adaptado** (sprints de 2 semanas) con **12 tareas EDT** y **ruta crítica recalculada tras `SUG-02`** (`T4.1` de `6 d` $\to$ **`5 d`** y `T5.1` de `4 d` $\to$ **`3 d`** mediante automatización Docker Compose):

| ID EDT | Paquete / Tarea del Proyecto | Duración `v1.1` (Días) | Predecesoras | ES | EF | LS | LF | Holgura | ¿Crítica? | Hito |
|---|---|---|---|---|---|---|---|---|---|---|
| **T1.1** | Inicio, acta y diagnóstico operativo | `4` | — | `0` | `4` | `0` | `4` | `0 d` | **Sí** | |
| **T1.2** | Levantamiento y cierre de `SRS-SAB-001` | `6` | `T1.1` | `4` | `10` | `4` | `10` | `0 d` | **Sí** | **H1:** SRS |
| **T2.1** | Diseño arquitectura 3 capas y patrones | `5` | `T1.2` | `10` | `15` | `10` | `15` | `0 d` | **Sí** | |
| **T2.2** | Modelo BD 3FN (`12` tablas) y DDL MariaDB | `5` | `T1.2` | `10` | `15` | `10` | `15` | `0 d` | **Sí** | **H2:** Diseño |
| **T2.3** | Prototipos UI/UX *responsive* WCAG 2.2 | `4` | `T1.2` | `10` | `14` | `20` | `24` | `10 d` | No | |
| **T3.1** | Backend Core: Auth, RBAC y Gestión | `8` | `T2.1, T2.2` | `15` | `23` | `15` | `23` | `0 d` | **Sí** | |
| **T3.2** | Motor QR, Strategy WebAuthn y Facade | `10` | `T3.1` | `23` | `33` | `23` | `33` | `0 d` | **Sí** | **H3:** Core |
| **T3.3** | Frontend SPA + guías offline (`SUG-03`) | `9` | `T2.3, T3.1` | `23` | `32` | `24` | `33` | `1 d` | No | |
| **T3.4** | Reportes PDF/XLSX, Excusas y Auditoría | `6` | `T3.1` | `23` | `29` | `27` | `33` | `4 d` | No | |
| **T4.1** | Pruebas integrales, carga p95 y OWASP *(ajustado)* | **`5`** | `T3.2, T3.3, T3.4` | `33` | `38` | `33` | `38` | `0 d` | **Sí** | **H4:** QA |
| **T5.1** | Despliegue automatizado Docker/TLS/6 lectores *(ajustado)* | **`3`** | `T4.1` | `38` | `41` | `38` | `41` | `0 d` | **Sí** | |
| **T5.2** | Capacitación `28 h`, entrega y paso a soporte | `3` | `T5.1` | `41` | `44` | `41` | `44` | `0 d` | **Sí** | **H5:** Cierre |

* **Secuencia Crítica `v1.1` (`44` días hábiles $\approx 8{,}8$ semanas):** `T1.1 → T1.2 → (T2.1 || T2.2) → T3.1 → T3.2 → T4.1 → T5.1 → T5.2` (ahorro neto de **`2` días hábiles** frente a `v1.0`).

---

## 7. Equipo de Trabajo y Roles

| Rol del Proyecto | Responsabilidad Principal | Perfil / Dedicación |
|---|---|---|
| **Líder Técnico / Arquitecto Backend** | Arquitectura 3 capas, Strategy/Facade, FastAPI, seguridad TLS/JWT, despliegue Docker `N2` (`305 h`). | Tecnólogo/Ingeniero ADSO |
| **Desarrollador Full-Stack Frontend & UX** | SPA WCAG 2.2 (`N1`), flujo WebAuthn/QR, integración REST y producción cápsulas video `SUG-03` (`190 h`). | Tecnólogo ADSO |
| **Especialista Base de Datos, QA y Seguridad** | Modelo 3FN MariaDB (`N3`), bitácora, pruebas estrés p95, backups `N4` y pruebas OWASP (`125 h`). | Tecnólogo ADSO |
| **Contraparte Cliente (`@CARDOZO869`)** | Validación hitos `H1`–`H5`, aprobación de acta de cambios y gestión operativa en las `2` sedes (`N5`). | Coordinación Académica |

---

## 8. Costos y Presupuesto Consolidado (`v1.1` — Coherente con `B2`)

Cifras calculadas con fórmulas vivas en [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) (incluyendo comparativo `v1.0` vs. `v1.1` en su Hoja 4):

| Concepto Presupuestal (`B2 v1.1`) | Año 1 (12 Meses COP) | Años 2–3 (24 Meses COP) | Total 36 Meses (COP) |
|---|---|---|---|
| **Subtotal Software** (Talento SW 570 h + Dominio + Licencias `$0`) | `$23.945.000` | `$240.000` | `$24.185.000` |
| **Subtotal Hardware e Infraestructura** (`6` lectores HID + VPS DO + Storage `N4`) | `$4.744.800` | `$6.009.600` | `$10.754.400` |
| **Subtotal Servicios, Capacitación (`28 h`), Soporte (`$420k/m`) e Indirectos** | `$11.330.000` | `$12.000.000` | `$23.330.000` |
| **SUBTOTAL COSTOS SIN IVA (`v1.1`)** | **`$40.019.800`** | **`$18.249.600`** | **`$58.269.400`** |
| **Reserva de Contingencia** (Suma Valores Esperados 7 riesgos = **`7,72 %`**) | `$3.090.000` | `$0` | `$3.090.000` |
| **Costo Total Base (`Subtotal + Contingencia`)** | **`$43.109.800`** | **`$18.249.600`** | **`$61.359.400`** |
| **Utilidad Comercial (`13 %` margen sobre precio neto: `Costo/(1-0,13)`)** | `$6.441.694` | `$2.726.952` | `$9.168.646` |
| **IVA (`19 %` aplicado al final sobre valor venta neto)** | `$9.414.784` | `$3.985.545` | `$13.400.329` |
| **PRECIO TOTAL DE VENTA CON IVA (`v1.1`)** | **`$58.966.278`** | **`$24.962.097`** | **`$83.928.375`** |

* **Validación de tope (`$70.000.000`):** Año 1 `v1.1` queda **`$11.033.722` (`15,8 %`) debajo del tope**. Análisis comparativo de proveedores en [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md) y [`.xlsx`](./01-comparativo-proveedores.xlsx).

---

## 9. Matriz de Riesgos Actualizada (`v1.1` — `R1` Mitigado tras `SUG-01`)

| N.º | Riesgo | Causa Raíz | Prob. `v1.1` (%) | Impacto (COP) | Valor Esperado (`P × I`) | Respuesta | Plan de Acción y Responsable |
|---|---|---|---|---|---|---|---|
| **R1** | Incompatibilidad o fallo lector biométrico en aula *(Mitigado)* | Drivers PC o fallo puerto USB | **`10 %`** *(antes `20 %`)* | `$1.200.000` | **`$120.000`** *(baja `$120k`)* | **Mitigar** | **`6` lectores HID (`3`/sede con repuesto local)** + ruta manual `RN-015`. Resp.: Líder Técnico. |
| **R2** | Desincronización de reloj provocando rechazo QR (`SEC-09`) | Deriva horaria vs. ventana `15 s` | `15 %` | `$1.800.000` | **`$270.000`** | **Mitigar** | Reloj UTC servidor sincronizado vía NTP (`<= 2 s`) + `/api/salud`. Resp.: Esp. BD/Infra. |
| **R3** | Caída temporal de internet en sede al inicio de clase | Saturación Wi-Fi o corte ISP | `25 %` | `$2.000.000` | **`$500.000`** | **Mitigar / Aceptar** | Contingencia manual digital (`POL-SEC-05`) y guías offline `SUG-03`. Resp.: Instructor. |
| **R4** | Incidente de seguridad o exposición datos (`SEC-06`/`07`) | CORS abierto, fallo RBAC o cifrado | `10 %` | `$6.500.000` | **`$650.000`** | **Evitar** | Pruebas OWASP `T4.1`, CORS estricto, Argon2id, AES-256 y rechazo `SUG-04`. Resp.: Esp. Seguridad. |
| **R5** | Sobrecarga concurrente en picos de inicio de jornada | Picos > `30` concurrentes | `15 %` | `$3.200.000` | **`$480.000`** | **Transferir / Mitigar** | Escalado vertical VPS DigitalOcean y pool DB $+25\%$. Resp.: Líder Técnico. |
| **R6** | Retraso en insumos de contraparte (horarios/sedes) | Disponibilidad administrativa en `H1`/`H2` | `30 %` | `$2.400.000` | **`$720.000`** | **Mitigar** | Carga masiva CSV/XLSX estándar y seguimiento semanal con `@CARDOZO869`. Resp.: Gerente. |
| **R7** | Pérdida de disponibilidad por corrupción lógica de BD | Falla SSD o actualización en prod. | `5 %` | `$7.000.000` | **`$350.000`** | **Transferir / Mitigar** | Backups diarios GPG en Object Storage `N4` (`RPO <= 24 h`, `RTO <= 4 h`). Resp.: Esp. BD. |
| **TOTAL** | **RESERVA DE CONTINGENCIA `v1.1`** | — | — | — | **`$3.090.000`** | — | **Representa `7,72 %` del Subtotal Año 1 (rango `5–15 %`).** |

---

## 10. Garantías, Soporte Técnico y Acuerdos de Niveles de Servicio (ANS `v1.1`)

- **Garantías:** `12` meses de garantía correctiva de software BioSENA y `12` meses sobre los `6` lectores USB HID 4500.
- **ANS Comprometidos (`06-contrato-tdr-ans.md`):**
  - `ANS-01` Disponibilidad mensual: **`>= 99,5 %`** (crédito `5 %` por cada `0,5 %` de desviación).
  - `ANS-02` Latencia API: **`p95 <= 3,0 s`** en picos operativos.
  - `ANS-03` Recuperación: **`RPO <= 24 h`** y **`RTO <= 4 h`**.
  - `ANS-04` Soporte crítico *(reforzado en `v1.1` por `SUG-01`)*: primera respuesta **`<= 15 min`** y mitigación **`<= 2 h`**.

---

## 11. Condiciones Comerciales y de Propiedad Intelectual

- **Hitos de Pago (`30 / 40 / 30`):** `30 %` firma e hitos `H1+H2`; `40 %` entrega modular `H3+H4`; `30 %` puesta en producción `H5`.
- **Propiedad Intelectual (Ley 23 de 1982 y Decisión Andina 351 de 1993):** Derechos morales perpetuos de los autores; cesión patrimonial escrita o licencia institucional exclusiva al contratante tras pago total (`100 %`), más dependencias permisivas MIT/BSD sin carga copyleft.
- **Datos Personales (Ley 1581 de 2012 y Decreto 1074 de 2015):** El cliente es Responsable del Tratamiento; el operador actúa como Encargado bajo contrato de transmisión de datos y prohibición expresa de almacenar biometría cruda en bitácoras (`SUG-04` rechazada).

---

## 12. Vigencia de la Oferta y Anexos

- **Vigencia:** `30` días calendario desde `2026-12-03` (TRM base `$4.000 COP/USD`).
- **Anexos que integran esta propuesta `v1.1`:** Producto 1 (`G3-P1/01..06`), Comparativo (`01-comparativo-proveedores.*`), Presupuesto (`02-presupuesto-sw-hw.xlsx`), Presentación (`04-presentacion-propuesta.pptx`), Acta de Validación (`05-acta-validacion.md`) y Contrato/TdR/ANS (`06-contrato-tdr-ans.md`).
