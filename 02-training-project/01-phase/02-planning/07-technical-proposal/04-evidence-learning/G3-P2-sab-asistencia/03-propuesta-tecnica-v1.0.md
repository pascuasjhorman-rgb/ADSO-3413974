# B3 · Propuesta Técnica del Proyecto BioSENA / SAB — Versión 1.0

**Proyecto:** Sistema de Asistencia Biométrica y Control Operativo (**BioSENA / SAB**)  
**Referencia del caso:** `SRS-SAB-001` (v2.3) · **Ficha:** 3413974 · **Autor:** `@pascuasjhorman-rgb`  
**Entregable:** Guía 3 · Producto 2 · Artefacto B3 (RAP 593062)  
**Variante del escenario aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes pico, `2` sedes —Comercio e Industria—, `99,5 %` disponibilidad, tope Año 1 `$70.000.000 COP`)  
**Fecha versión 1.0:** `2026-12-03`  

> **Nota sobre supuesto de Variante B:** Por ajuste directo al piloto bi-sede del `SRS-SAB-001`, se estructura la solución bajo los parámetros de la **Variante B** del Anexo A (`Rubricas_G3.md`), declarando como supuesto contractual el SLA de `99,5 %` mensual y capacidad nominal pico de `30` usuarios concurrentes (con reserva de escalado $+25\%$).

---

## 1. Resumen Ejecutivo

La presente propuesta técnica y comercial define la arquitectura, especificaciones técnicas, plan de ejecución, gestión de riesgos y condiciones de servicio para la construcción, puesta en marcha y soporte por `36` meses del sistema **BioSENA / SAB** (*Sistema de Asistencia Biométrica y Control Operativo de Formación*).

El proyecto resuelve la pérdida de hasta `45` minutos efectivos por jornada formativa ocasionada por el llamado a lista manual y el registro fragmentado en plataforma actual, implementando una aplicación web modular en 3 capas con código QR rotativo cada `15 s`, verificación biométrica desacoplada (*WebAuthn/Facial*) y ruta alternativa supervisada bajo cumplimiento estricto de la **Ley 1581 de 2012**.

- **Alcance de usuarios / sedes:** **`120` usuarios totales (`30` concurrentes pico) en `2` sedes piloto (Comercio e Industria)**
- **Duración total de implementación (Ruta Crítica):** `46` días hábiles (`9,2` semanas calendario)
- **Precio total de venta Año 1 (con Contingencia, Margen 15 % e IVA 19 %):** **`$58.729.720 COP`** *(16,1 % por debajo del tope de `$70.000.000`)*
- **Inversión integral proyectada a 36 meses (con IVA):** **`$81.927.160 COP`**
- **Disponibilidad objetivo del servicio (`ANS-01`):** **`>= 99,5 %` mensual** (máx. `3,6 horas` de indisponibilidad/mes)

---

## 2. Entendimiento de la Necesidad

A partir del diagnóstico documentado en el repositorio del proyecto (`03-execute/16-week/02-optional-activity/registro de asistencia.md` y `03-execute/23-week/02-optional-activity/Sistema_Asistencia_1.1 (1).txt`), la gestión actual de asistencia en las fichas de formación presenta cuatro cuellos de botella críticos:

1. **Pérdida acumulada de tiempo instructivo:** El registro manual por jornada para una ficha de ~30 aprendices tarda entre `8` y `15` minutos por checkpoint. En jornadas de tres momentos de verificación (inicio, intermedio/receso y cierre), el instructor invierte hasta **`45` minutos diarios** en captura administrativa en lugar de formación técnica.
2. **Baja trazabilidad y riesgo de alteración:** Los listados manuales o planillas aisladas carecen de sello horario del servidor, facilitando errores de transcripción, omisiones o suplantación entre asistentes sin registro en bitácora.
3. **Ausencia de alertas tempranas e incidencias:** No existe detección automatizada de retardos reiterados, ausencias acumuladas o fallos de verificación.
4. **Exposición jurídica en datos sensibles:** El manejo informal de evidencias de identidad sin autorización explícita o sin supresión programada incumple los principios de finalidad y seguridad de la **Ley 1581 de 2012**.

---

## 3. Alcance de la Solución (Inclusiones, Exclusiones y Supuestos)

### 3.1 Inclusiones
- Diseño, desarrollo, pruebas y despliegue del sistema web **BioSENA / SAB** cubriendo los **30 Casos de Uso** y **100 Requisitos Funcionales** del `SRS-SAB-001` v2.3:
  - Módulo **Aprendiz:** marcación por QR rotativo (`15 s`) + verificación biométrica (`WebAuthn`/facial) o código de contingencia (`60 s`), consulta de historial, competencias y radicación de excusas (`<= 10 MB`).
  - Módulo **Instructor:** apertura/cierre de sesiones sin cruce horario, proyección de QR, monitoreo en tiempo real, registro manual auditado en contingencia y exportación en **PDF** y **XLSX**.
  - Módulo **Superadmin:** administración de sedes, fichas, programas, ambientes, horarios, novedades, bitácora inmutable *append-only* y supresión legal de biometría al egreso (`CU-17`).
- Aprovisionamiento del esquema de base de datos relacional normalizado en **3FN (`12` tablas en MariaDB InnoDB)**.
- Suministro y configuración de **`5` lectores biométricos USB HID DigitalPersona 4500 (`FT-HW-02`)** (`2` por sede + `1` respaldo), despliegue en VPS Cloud **DigitalOcean (`4 vCPU / 8 GB / 160 GB SSD`, `N2`/`N3`)** y capacitación por rol (`24 h`).

### 3.2 Exclusiones
- No incluye provisión ni ampliación de enlaces de internet ISP de las sedes del cliente, cableado estructurado ni estaciones PC/tablets de usuarios finales (`N1`).
- No incluye integración automática no documentada (RPA o API privada no autorizada) con plataformas externas cerradas del cliente; la interoperabilidad institucional se realiza mediante exportación estructurada en PDF y XLSX.
- No incluye desarrollo de aplicaciones móviles nativas instalables en tiendas Apple App Store o Google Play (el acceso es 100 % web *responsive*).

### 3.3 Supuestos Operativos
- Las sedes cuentan con conectividad LAN/Wi-Fi estable hacia internet HTTPS (puerto `443`) y al menos un terminal/proyector en ambiente para mostrar el QR de sesión.
- La entidad cliente designará un responsable funcional (*Product Owner* / Contraparte) con disponibilidad para validaciones de hitos y suscripción de acta de aceptación.

---

## 4. Solución Propuesta y Arquitectura de Software y Despliegue

El sistema adopta una **Arquitectura Modular en 3 Capas** (Presentación Web SPA, Capa de Negocio REST en Python 3.12 + FastAPI y Capa de Persistencia en MariaDB 10.4 InnoDB), aplicando los patrones de diseño **Strategy** (intercambio limpio entre validación WebAuthn, cotejo facial y ruta manual supervisada) y **Facade** (`AsistenciaFacade` como coordinador transaccional de apertura, token, identidad y auditoría).

### Diagrama de Arquitectura y Despliegue por Nodos (`N1` a `N5`)

![Diagrama de Arquitectura y Despliegue BioSENA G3](./03-diagrama-arquitectura-despliegue.png)

| Nodo en Diagrama | Función y Componentes Alojados | Protocolos y Puertos | Vínculo Presupuesto B2 |
|---|---|---|---|
| **N1 · Cliente Web** | Navegador web moderno ejecutando bundle SPA (`HTML5`, `CSS3`, `JS`, módulo QR y cliente WebAuthn). | Salida `HTTPS / TLS 1.2+` (TCP `443`). | Excluido (equipos existentes del cliente); UI construida en rubro Desarrollo. |
| **N2 · Proxy & Core API** | Servidor Linux Ubuntu 22.04 LTS con `Nginx` (TLS + *Rate Limit* `429`), `Uvicorn` + `FastAPI` (`COMP-01` a `COMP-06`) y `systemd-timesyncd` (NTP). | Entrada pública TCP `443`; interna Unix Socket `:8000`; salida privada TCP `3306`. | Rubros Talento Humano, Nube/Hosting VPS y Licencias. |
| **N3 · Base de Datos** | Instancia `MariaDB 10.4+ InnoDB` con esquema `sab_asistencia` (`12` tablas 3FN), restricción `UNIQUE(id_sesion, id_aprendiz)` y bitácora *append-only*. | Escucha privada exclusiva TCP `3306` (cerrada a Internet vía firewall `ufw`). | Rubros Talento Humano (BD), Licencias (MariaDB Community / PyMySQL) y Hosting VPS. |
| **N4 · Backups & Monitoreo** | Tarea `cron` diaria `23:00` con `mysqldump --single-transaction` cifrado GPG hacia almacenamiento secundario + sondas HTTP `/api/salud`. | SFTP/TLS saliente hacia Object Storage externo; verificación HTTP local. | Rubro Nube/Operación (almacenamiento backups) y Soporte/ANS. |
| **N5 · Periférico Aula** | Lector biométrico USB estándar FIDO2 / WebAuthn o sensor óptico `>= 500 DPI` (`FT-HW-02`) para estaciones de ambiente. | `USB 2.0+` / `CTAP2` hacia navegador `N1` en contexto HTTPS. | Rubro Hardware y Periféricos. |

---

## 5. Especificaciones Técnicas y Cumplimiento Legal

Las especificaciones técnicas medibles y el marco legal completo se detallan en el **Producto 1 (`G3-P1-sab-asistencia/`)**, del cual forman parte contractual integral:
- **Formato propio de ficha técnica (`FT-BIO-STD-v1.0`):** `15` campos basados en ISO/IEC 25010 e IEEE 29148 ([`01-formato-ficha-tecnica.md`](../G3-P1-sab-asistencia/01-formato-ficha-tecnica.md)).
- **Fichas técnicas diligenciadas:** `FT-SW-01` (BioSENA Web/API), `FT-SW-02` (Base de datos MariaDB 10.4), `FT-HW-01` (Servidor Cloud Linux) y `FT-HW-02` (Lector Biométrico USB/WebAuthn) ([`02-fichas-tecnicas-diligenciadas.md`](../G3-P1-sab-asistencia/02-fichas-tecnicas-diligenciadas.md)).
- **Referente normativo legal verificado (`2026-12-01`):** Cumplimiento de **Ley 1581 de 2012** y **Decreto 1074 de 2015** (datos sensibles biométricos, consentimiento informado y contrato de transmisión con proveedor cloud), **Ley 23 de 1982** y **Decisión Andina 351 de 1993** (derechos morales, patrimoniales y registro DNDA), **Ley 1273 de 2009** y estándares **ISO/IEC 25010 / 27001 / WCAG 2.2 AA**, claramente separados de las reglas internas del proyecto (`GOB-01`..`06`, `RN-001`..`029`) ([`03-referente-tecnico-normatividad.md`](../G3-P1-sab-asistencia/03-referente-tecnico-normatividad.md)).
- **Licenciamiento (`A4`) y Capacidad (`A5`):** Pila backend/frontend 100 % basada en dependencias permisivas (**MIT/BSD/ISC**), evitando contagio GPL mediante conector `PyMySQL` (MIT), y modelo de licencia propietaria institucional para BioSENA ([`04-dimensionamiento-licencias.md`](../G3-P1-sab-asistencia/04-dimensionamiento-licencias.md), [`05-condiciones-tecnicas.md`](../G3-P1-sab-asistencia/05-condiciones-tecnicas.md)).

---

## 6. Metodología, EDT (12 Tareas) y Cronograma con Ruta Crítica Calculada (CPM)

El proyecto se ejecuta bajo un enfoque iterativo incremental (**Scrum adaptado** en sprints de 2 semanas con entregas verificables), estructurado a partir de la hoja de ruta del proyecto (`03-execute/17-week/02-optional-activity/Hoja_de_Ruta_Sistema_Toma_de_Asistencias.md`) en **12 tareas organizadas en 5 paquetes de trabajo (EDT)**:

### 6.1 Tabla de EDT, Precedencias, Hitos y Ruta Crítica (`46` días hábiles)

| ID EDT | Paquete / Tarea del Proyecto | Duración (Días hábiles) | Predecesoras | ES (Inicio Temp.) | EF (Fin Temp.) | LS (Inicio Tard.) | LF (Fin Tard.) | Holgura (`LS - ES`) | ¿Ruta Crítica? | Hito Asociado |
|---|---|---|---|---|---|---|---|---|---|---|
| **T1.1** | Inicio, acta y diagnóstico operativo | `4` | — | `0` | `4` | `0` | `4` | `0 d` | **Sí** | |
| **T1.2** | Levantamiento y cierre de `SRS-SAB-001` | `6` | `T1.1` | `4` | `10` | `4` | `10` | `0 d` | **Sí** | **H1:** SRS Aprobado |
| **T2.1** | Diseño arquitectura 3 capas y patrones GoF | `5` | `T1.2` | `10` | `15` | `10` | `15` | `0 d` | **Sí** | |
| **T2.2** | Modelo BD 3FN (`12` tablas) y DDL MariaDB | `5` | `T1.2` | `10` | `15` | `10` | `15` | `0 d` | **Sí** | **H2:** Diseño Aprobado |
| **T2.3** | Prototipos UI/UX *responsive* WCAG 2.2 | `4` | `T1.2` | `10` | `14` | `20` | `24` | `10 d` | No | |
| **T3.1** | Backend Core: Auth, RBAC y Gestión Académica | `8` | `T2.1, T2.2` | `15` | `23` | `15` | `23` | `0 d` | **Sí** | |
| **T3.2** | Motor QR rotativo, Strategy WebAuthn y Facade | `10` | `T3.1` | `23` | `33` | `23` | `33` | `0 d` | **Sí** | **H3:** Core Biométrico |
| **T3.3** | Frontend SPA (Aprendiz, Instructor, Superadmin) | `9` | `T2.3, T3.1` | `23` | `32` | `24` | `33` | `1 d` | No | |
| **T3.4** | Módulo Reportes PDF/XLSX, Excusas y Auditoría | `6` | `T3.1` | `23` | `29` | `27` | `33` | `4 d` | No | |
| **T4.1** | Pruebas integrales, estrés p95 y seguridad OWASP | `6` | `T3.2, T3.3, T3.4` | `33` | `39` | `33` | `39` | `0 d` | **Sí** | **H4:** QA Aprobado |
| **T5.1** | Despliegue Cloud VPS, TLS, NTP y lectores aula | `4` | `T4.1` | `39` | `43` | `39` | `43` | `0 d` | **Sí** | |
| **T5.2** | Capacitación, entrega final y paso a soporte | `3` | `T5.1` | `43` | `46` | `43` | `46` | `0 d` | **Sí** | **H5:** Acta de Cierre |

### 6.2 Resultado del Análisis de Ruta Crítica (CPM)
- **Secuencia crítica (`holgura = 0`):** `T1.1 → T1.2 → (T2.1 || T2.2) → T3.1 → T3.2 → T4.1 → T5.1 → T5.2`
- **Duración mínima total del proyecto:** **`46` días hábiles** ($\approx 9{,}2$ semanas). Cualquier retraso en el módulo biométrico/QR (`T3.2`) o en la arquitectura/BD (`T2.1`/`T2.2`) desplaza directamente la fecha de entrega final; en cambio, el diseño UI (`T2.3`, holgura `10 d`) y reportes (`T3.4`, holgura `4 d`) admiten absorción controlada de ajustes sin afectar el hito `H5`.

---

## 7. Equipo de Trabajo y Roles

| Rol del Proyecto | Responsabilidad Principal | Perfil / Dedicación |
|---|---|---|
| **Líder Técnico / Arquitecto Backend** | Diseño de arquitectura 3 capas, patrones Strategy/Facade, API FastAPI, seguridad TLS/JWT y supervisión de despliegue (`N2`). | Ingeniero / Tecnólogo ADSO — Dedicación según estimación `A6`/`B2`. |
| **Desarrollador Full-Stack Frontend & UX** | Implementación SPA responsive WCAG 2.2 (`N1`), flujo QR/WebAuthn en navegador, integración REST y pruebas funcionales. | Tecnólogo ADSO — Dedicación por horas en módulos UI. |
| **Especialista Base de Datos, QA y Seguridad** | Normalización 3FN (`N3`), scripts MariaDB, bitácora inmutable, pruebas de carga p95, respaldo RPO/RTO (`N4`) y documentación normativa. | Tecnólogo ADSO — Dedicación por módulos BD/QA. |
| **Contraparte / Representante del Cliente** | Validación funcional de entregas en hitos `H1`–`H5`, aprobación de requisitos y gestión institucional de sedes (`N5`). | Delegado de coordinación académica (sin costo al proyecto). |

---

## 8. Costos y Presupuesto Resumido

El presupuesto detallado con fórmulas vivas, clasificación directos/indirectos y únicos/recurrentes a `36` meses, trazabilidad 100 % hacia los nodos (`N1`–`N5`), reserva de contingencia matemática (`8,29 %`), margen de utilidad (`15 %` sobre precio neto = `Costo/(1-0,15)`) e IVA (`19 %`) aplicado al final reside en [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx):

| Concepto Presupuestal (`B2`) | Año 1 (12 Meses COP) | Años 2–3 (24 Meses COP) | Total 36 Meses (COP) |
|---|---|---|---|
| **Subtotal Software** (Talento SW 570 h + Dominio + Licencias `$0`) | `$23.945.000` | `$240.000` | `$24.185.000` |
| **Subtotal Hardware e Infraestructura** (`5` lectores + VPS DO + Storage `N4`) | `$4.484.800` | `$6.009.600` | `$10.494.400` |
| **Subtotal Servicios, Capacitación, Soporte e Indirectos** | `$10.310.000` | `$10.320.000` | `$20.630.000` |
| **SUBTOTAL COSTOS SIN IVA** | **`$38.739.800`** | **`$16.569.600`** | **`$55.309.400`** |
| **Reserva de Contingencia** (Suma Valores Esperados 7 riesgos = `8,29 %`) | `$3.210.000` | `$0` | `$3.210.000` |
| **Costo Total Base (`Subtotal + Contingencia`)** | **`$41.949.800`** | **`$16.569.600`** | **`$58.519.400`** |
| **Utilidad Comercial (`15 %` margen sobre precio neto)** | `$7.402.906` | `$2.924.047` | `$10.326.953` |
| **IVA (`19 %` aplicado sobre valor venta neto)** | `$9.377.014` | `$3.694.793` | `$13.080.807` |
| **PRECIO TOTAL DE VENTA CON IVA** | **`$58.729.720`** | **`$23.197.440`** | **`$81.927.160`** |

> **Validación contra tope Variante B (`$70.000.000`):** El Año 1 integral (incluyendo margen e IVA) queda **`$11.270.280 COP` (`16,1 %`) por debajo del tope máximo**, y el análisis comparativo de proveedores reside en [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md).

---

## 9. Matriz de Riesgos del Proyecto (7 Riesgos Identificados)

Elaborada reutilizando los vectores técnicos identificados en `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-05`) y `03-execute/23-week/02-optional-activity/Plan de contingencia.png`, calculada en [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx) (hoja `2_Riesgos_Contingencia`):

| N.º | Riesgo | Causa Raíz | Prob. (%) | Impacto (COP) | Valor Esperado (`P × I`) | Respuesta | Plan de Acción y Responsable |
|---|---|---|---|---|---|---|---|
| **R1** | Incompatibilidad o fallo de lector biométrico en aula (`SEC-HW`) | Variación de drivers en PC o fallo físico puerto USB | `20 %` | `$1.200.000` | **`$240.000`** | **Mitigar** | Lectores HID 4500 con `1` unidad de respaldo + ruta manual supervisada (`RN-015`). Resp.: Líder Técnico. |
| **R2** | Desincronización de reloj provocando rechazo falso de QR (`SEC-09`) | Deriva horaria entre servidores o clientes vs. ventana `15 s` | `15 %` | `$1.800.000` | **`$270.000`** | **Mitigar** | Validación exclusiva con reloj UTC del servidor sincronizado vía NTP (`<= 2 s`) y `/api/salud`. Resp.: Esp. BD/Infra. |
| **R3** | Caída temporal de internet en sede durante inicio de clase | Saturación Wi-Fi institucional o corte ISP en hora pico | `25 %` | `$2.000.000` | **`$500.000`** | **Mitigar / Aceptar** | Registro manual digital diferido con motivo por el instructor (`POL-SEC-05`) sin bloqueo. Resp.: Instructor / Líder. |
| **R4** | Incidente de seguridad o exposición indebida de datos (`SEC-06`/`07`) | Mala configuración CORS, endpoint sin RBAC o fallo cifrado | `10 %` | `$6.500.000` | **`$650.000`** | **Evitar** | Pruebas obligatorias OWASP en `T4.1`, CORS estricto, Argon2id y cifrado AES-256. Resp.: Esp. Seguridad. |
| **R5** | Sobrecarga concurrente en picos de inicio de jornada | Picos superiores a `30` concurrentes simultáneos | `15 %` | `$3.200.000` | **`$480.000`** | **Transferir / Mitigar** | Escalamiento vertical rápido VPS DigitalOcean y *pool* dimensionado $+25\%$. Resp.: Líder Técnico. |
| **R6** | Retraso en entrega de insumos de contraparte (horarios/sedes) | Disponibilidad limitada de contraparte en hitos `H1`/`H2` | `30 %` | `$2.400.000` | **`$720.000`** | **Mitigar** | Carga por lotes CSV/XLSX estándar y actas semanales cortas con contraparte. Resp.: Gerente / Equipo. |
| **R7** | Pérdida de disponibilidad por daño lógico o corrupción de BD | Falla almacenamiento SSD o migración fallida en prod. | `5 %` | `$7.000.000` | **`$350.000`** | **Transferir / Mitigar** | Backups diarios cifrados en Object Storage externo (`N4`) garantizando `RPO <= 24 h` / `RTO <= 4 h`. Resp.: Esp. BD. |
| **TOTAL** | **RESERVA DE CONTINGENCIA (7 Riesgos Cubiertos)** | — | — | — | **`$3.210.000`** | — | **Representa `8,29 %` del Subtotal Año 1 (rango `5–15 %`).** |

---

## 10. Garantías, Soporte Técnico y Acuerdos de Niveles de Servicio (ANS)

- **Garantía de Software:** **`12` meses** calendario contados desde el acta de entrega final (`H5`), cubriendo corrección sin costo adicional de defectos funcionales o desviaciones respecto al `SRS-SAB-001` v2.3. No cubre fallos derivados de manipulación directa del código o base de datos por personal no autorizado.
- **Garantía de Hardware Periférico (`FT-HW-02`):** **`12` meses** contra defectos de fabricación con reemplazo físico en máximo `3` días hábiles.
- **Mesa de Soporte y Mantenimiento:** Soporte preventivo y correctivo incluido en operación mensual con métricas formales de **ANS (disponibilidad, latencia p95, RPO/RTO y tiempos de respuesta)** definidas en [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md).

---

## 11. Condiciones Comerciales y de Propiedad Intelectual

- **Esquema de Pagos Propuesto (Hitos Verificables):**
  - `30 %` a la firma del contrato y aprobación del diseño detallado (`H1` + `H2`).
  - `40 %` a la entrega de módulos funcionales validados en ambiente de pruebas (`H3` + `H4`).
  - `30 %` a la puesta en producción, capacitación y firma del acta de entrega (`H5`).
- **Propiedad Intelectual (Ley 23 de 1982 y Decisión Andina 351 de 1993):**
  - Los **derechos morales** de autoría e integridad permanecen de forma perpetua e irrenunciable en cabeza del equipo desarrollador.
  - Los **derechos patrimoniales** del código fuente propio de BioSENA se regulan según la modalidad contratada: **licencia institucional exclusiva de uso** (con entrega de código fuente en depósito acordado) o **cesión patrimonial total por escrito** tras el pago del `100 %` del contrato (conforme al art. 20 de la Ley 23 de 1982 modificado por Ley 1450/2011).
  - Los componentes de terceros mantienen sus licencias permisivas verificadas (MIT / BSD / ISC) sin restricciones ocultas para el cliente.
- **Protección de Datos (Ley 1581 de 2012 y Decreto 1074 de 2015):** El cliente actúa como **Responsable del Tratamiento** de los datos de aprendices e instructores; el equipo desarrollador/operador actúa únicamente como **Encargado del Tratamiento** sujeto a contrato de transmisión y deber estricto de confidencialidad.

---

## 12. Vigencia de la Oferta y Anexos Técnicos

- **Vigencia de la propuesta:** **`30` días calendario** a partir de la fecha de radicación formal. Valores sujetos a variación de tasa representativa (TRM base `$4.000 COP/USD`) si superan dicha vigencia.
- **Anexos que integran la propuesta:**
  - *Anexo 1 (`G3-P1`):* Formato propio de ficha técnica (`01-formato-ficha-tecnica.md`) y 4 fichas diligenciadas (`02-fichas-tecnicas-diligenciadas.md`).
  - *Anexo 2 (`G3-P1`):* Referente técnico normativo (`03-referente-tecnico-normatividad.md`), dimensionamiento de licencias (`04-dimensionamiento-licencias.md`), condiciones técnicas (`05-condiciones-tecnicas.md`) y hoja de cálculo económica preliminar.
  - *Anexo 3 (`G3-P2`):* Comparativo de proveedores, presupuesto detallado (`02-presupuesto-sw-hw.xlsx`), lista de verificación contractual, matriz de términos de referencia y ANS (`06-contrato-tdr-ans.md`).
