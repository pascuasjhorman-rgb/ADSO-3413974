# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación |
| Usuario de GitHub del autor | `@pascuasjhorman-rgb` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | `B` *(120 usuarios, 30 concurrentes, 2 sedes, 99,5 %, tope $70.000.000 COP — coherente con `G3-P1`)* |
| Caso de estudio (nombre del proyecto de mi fork) | Sistema de Asistencia Biométrica (`SAB / BioSENA`, ref. `SRS-SAB-001` v2.3) |
| Fecha de la última actualización | 2026-12-03 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Necesidad y justificación (`B3` Sec. 2) | `03-execute/23-week/02-optional-activity/Sistema_Asistencia_1.1 (1).txt` y `03-execute/16-week/02-optional-activity/registro de asistencia.md` | Extraje el diagnóstico cuantitativo (`45` min/jornada en 3 checkpoints manuales) para sustentar el retorno operativo de la propuesta. |
| Diagrama arquitectura y despliegue (`B3` Sec. 4) | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-sab-asistencia/03-arquitectura-decisiones.md` y `05-vista-despliegue.md` | Reutilicé la topología de 3 capas e incorporé el nuevo diagrama codificado por nodos (`N1` a `N5`) para trazabilidad exacta con el presupuesto `B2`. |
| Cronograma EDT (`B3` Sec. 6) | `03-execute/17-week/02-optional-activity/Hoja_de_Ruta_Sistema_Toma_de_Asistencias.md` | Convertí las 7 fases cualitativas en una EDT de 12 tareas con duraciones, predecesoras, hitos y cálculo matemático CPM de ruta crítica (`46` días hábiles). |
| Matriz de riesgos (`B2`/`B3` Sec. 9) | `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-05`) y `03-execute/23-week/02-optional-activity/Plan de contingencia.png` | Adapté los vectores técnicos (`SEC-01`..`09`) y fallas operativas en 7 riesgos cuantificados (`$3.210.000` reserva de contingencia = `8,29 %`). |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El comparativo real de proveedores (`B1`), presupuesto con fórmulas vivas a 36 meses (`B2`), presentación ejecutiva de negociación (`B4`), acta de validación con `@CARDOZO869` (`B5`), lista de contrato/TdR/ANS (`B6`) y propuesta `v1.1` con control de cambios (`B7`) se construyeron desde cero según `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `B1` Comparativo de proveedores | Evalué 2 categorías × 3 alternativas reales (`DigitalOcean`/`Vultr`/`Linode` e `HID 4500`/`ZKTeco`/`SecuGen`) con matriz 100 % y TCO 36 meses en `.xlsx` y `.md`. | Criterio `C1`: requiere cotizaciones reales con fecha, matriz de 5 criterios y TCO a 36 meses comparando ganadora y mejor descartada. |
| `B2` Presupuesto SW/HW (`v1.0` y `v1.1`) | Creé `02-presupuesto-sw-hw.xlsx` con 20 rubros, enlaces a nodos `N1–N5`, flujo 36 meses (`COINCIDE 100%`) y hoja `4_Control_Cambios_v1.1` (margen `13 %`, contingencia `$3.090.000`, Año 1 `$58.966.278`). | Criterio `C2` y `C6`: exige fórmulas vivas, reconciliación por nodos y trazabilidad presupuestal exacta de los acuerdos `v1.1`. |
| `B3` Propuesta v1.0 | Consolidé las 12 secciones con cifras exactas Año 1 (`$58.729.720`) y 36m (`$81.927.160`), diagrama `N1–N5`, EDT 12 tareas (`46 d`) y 7 riesgos cuantificados. | Criterio `C3`: asegura coherencia matemática exacta entre `G3-P1`, `B1`, `B2` y `B3`. |
| `B4` Presentación | Generé `04-presentacion-propuesta.pptx` (10 diapositivas) y guion de 10 min declarando objetivo, ideal, mínima, MAAN y 4 objeciones anticipadas. | Criterio `C4`: prepara la negociación formal con la contraparte antes del acta. |
| `B5` Acta de validación | Documenté la sesión del `2026-12-03` (`20:30–21:05` COT) con la contraparte `@CARDOZO869`, 4 sugerencias clasificadas (`SUG-01` Negociada, `SUG-02` y `SUG-03` Aceptadas, `SUG-04` Rechazada con sustento legal/técnico) y acuerdos. | Criterio `C5`: exige clasificación real de observaciones y rechazo fundamentado de al menos una sugerencia no viable. |
| `B6` Contrato, TdR y ANS | Actualicé el contrato (`14` ítems), TdR (`8` reqs.) y `ANS-01`..`ANS-04` (`99,5 %`, `44 d`, S1 `<= 15 min / <= 2 h`) con las cifras cerradas de `v1.1`. | Criterio `C7`: alinea métricas SLA, valor contractual y alcance técnico. |
| `B7` Propuesta ajustada v1.1 | Generé [`07-propuesta-tecnica-v1.1.md`](./07-propuesta-tecnica-v1.1.md) con tabla de Control de Cambios (`v1.0` -> `v1.1`) y recálculo integral de cronograma (`44 d`), riesgos (`7,72 %`) y presupuesto (`$58.966.278` Año 1 / `$83.928.375` 36m). | Criterio `C6`: demuestra trazabilidad total desde el acta `B5` hasta el presupuesto y contrato finales. |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas reales c/u): [`01-comparativo-proveedores.md`](./01-comparativo-proveedores.md) · [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx)
- [x] B2. Presupuesto de software y hardware (Excel con fórmulas, nodos, margen y control v1.1): [`02-presupuesto-sw-hw.xlsx`](./02-presupuesto-sw-hw.xlsx)
- [x] B3. Propuesta técnica (12 secciones, diagrama `N1–N5`, EDT y riesgos) versión 1.0: [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) · [`03-diagrama-arquitectura-despliegue.svg`](./03-diagrama-arquitectura-despliegue.svg) · [`03-diagrama-arquitectura-despliegue.png`](./03-diagrama-arquitectura-despliegue.png)
- [x] B4. Presentación a la contraparte (10 diapositivas `.pptx` + guion): [`04-presentacion-propuesta.pptx`](./04-presentacion-propuesta.pptx) · [`04-presentacion-propuesta.md`](./04-presentacion-propuesta.md)
- [x] B5. Acta de validación con contraparte `@CARDOZO869` (4 sugerencias clasificadas y acuerdos): [`05-acta-validacion.md`](./05-acta-validacion.md)
- [x] B6. Lista de verificación para contrato, matriz de cumplimiento TdR y ANS: [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md)
- [x] B7. Propuesta ajustada versión 1.1 con control de cambios: [`07-propuesta-tecnica-v1.1.md`](./07-propuesta-tecnica-v1.1.md)

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | 3 alternativas c/u (2 cat.) / sí (`100 %`) |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | 7 riesgos (`$3.210.000` v1.0 / `$3.090.000` v1.1) / 12 tareas EDT con ruta crítica (`46 d` v1.0 / `44 d` v1.1) |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | 4 sugerencias (`SUG-01`..`SUG-04`, 1 rechazada) / 5 parámetros ajustados (`6` lectores, `28 h`, `ANS-04 15m/2h`, `44 d`, margen `13 %`) |
| [P2] Fecha del acta de validación (anterior a la entrega) | `2026-12-03` (`20:30–21:05` COT, contraparte `@CARDOZO869`) |
| Mis hojas de cálculo usan fórmulas | Sí (`SUM`, `SUMIF`, `SUMPRODUCT`, `IF`, `ROUND`, cálculo de margen, IVA y `4_Control_Cambios_v1.1`) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-12-01 | Día 1: diagrama despliegue `N1–N5`, borrador 12 secciones `B3`, EDT/CPM, riesgos base y contrato/TdR/ANS (`B6`) + `README.md`. | `6d93101` |
| 2026-12-03 | Día 2: comparativo real `B1` (`.md`/`.xlsx`), presupuesto `B2` (`v1.0` y `v1.1`), presentación `.pptx` (`B4`), cierre `B3`, acta de validación `B5` con `@CARDOZO869`, ajuste `B6` y propuesta final `B7` (`v1.1`) + `README.md`. | Commit Día 2 `G3-P2` |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| DigitalOcean Pricing ([digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets)) | 2026-12-03 | Cotización plan Basic Droplet 4 vCPU / 8 GB / 160 GB SSD (`$48 USD/m` + backups `20 %`) y SLA `99,99 %`. |
| Vultr Pricing ([vultr.com/pricing](https://www.vultr.com/pricing/)) & Akamai/Linode ([linode.com/pricing](https://www.linode.com/pricing/)) | 2026-12-03 | Alternativas reales comparables en Categoría 1 Cloud VPS (`$40 USD/m` y `$48 USD/m`). |
| MercadoLibre Colombia ([mercadolibre.com.co](https://www.mercadolibre.com.co)) | 2026-12-03 | Referencias de mercado vigentes en Colombia para HID DigitalPersona 4500, ZKTeco ZK4500 y SecuGen Hamster Pro 20. |
| `Rubricas_G3.md` y artefactos del fork (`03-execute/16,17,23,24-week` y `G2`) | 2026-12-01 / 2026-12-03 | Reglas de cálculo (TRM `$4.000`, IVA `19 %`, contingencia), tiempos base y nodos de arquitectura. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente Antigravity (Gemini) | Automatización de libros Excel (`B1`/`B2`), generación de diapositivas `.pptx` (`B4`), estructuración de acta (`B5`) y propuesta `v1.1` (`B7`). | `B1`..`B7`. | Validé que `02-presupuesto-sw-hw.xlsx` coincida peso a peso en `v1.0` (`$58.729.720`) y `v1.1` (`$58.966.278`) con `COINCIDE 100%` en reconciliación de nodos. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso de estudio `SRS-SAB-001` corresponde al proyecto del equipo del año; los análisis comparativos, presupuestos Excel, presentación y propuesta técnica de esta carpeta son de autoría individual de `@pascuasjhorman-rgb`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@pascuasjhorman-rgb` · Fecha: `2026-12-03`
