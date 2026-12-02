# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación |
| Usuario de GitHub del autor | `@pascuasjhorman-rgb` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | Pendiente de confirmación del instructor *(parametrizado hasta asignación oficial)* |
| Caso de estudio (nombre del proyecto de mi fork) | Sistema de Asistencia Biométrica (`SAB / BioSENA`, ref. `SRS-SAB-001` v2.3) |
| Fecha de la última actualización | 2026-12-01 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Necesidad y justificación (`B3` Sec. 2) | `03-execute/23-week/02-optional-activity/Sistema_Asistencia_1.1 (1).txt` y `03-execute/16-week/02-optional-activity/registro de asistencia.md` | Extraje el diagnóstico cuantitativo (`45` min/jornada en 3 checkpoints manuales) para sustentar el retorno operativo de la propuesta. |
| Diagrama arquitectura y despliegue (`B3` Sec. 4) | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-sab-asistencia/03-arquitectura-decisiones.md` y `05-vista-despliegue.md` | Reutilicé la topología de 3 capas e incorporé el nuevo diagrama codificado por nodos (`N1` a `N5`) para trazabilidad exacta con el presupuesto. |
| Cronograma EDT (`B3` Sec. 6) | `03-execute/17-week/02-optional-activity/Hoja_de_Ruta_Sistema_Toma_de_Asistencias.md` | Convertí las 7 fases cualitativas en una EDT de 12 tareas con duraciones, predecesoras, hitos y cálculo matemático CPM de ruta crítica (`46` días hábiles). |
| Matriz de riesgos (`B3` Sec. 9) | `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-05`) y `03-execute/23-week/02-optional-activity/Plan de contingencia.png` | Adapté los vectores técnicos (`SEC-01`..`09`) y fallas operativas en 7 riesgos formales con respuesta y responsable definidos. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El comparativo de proveedores (`B1`), presupuesto con fórmulas (`B2`), presentación de negociación (`B4`), acta de validación (`B5`), lista de contrato/TdR/ANS (`B6`) y control de cambios v1.1 (`B7`) se construyen desde cero según `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `B3` Diagrama de despliegue G3 | Redibujé el diagrama identificando explícitamente 5 nodos (`N1`..`N5`), puertos/protocolos y mapa de correspondencia hacia los rubros presupuestales. | Criterios `C2` y `C3`: exigen diagrama propio ajustado y ligar cada rubro del presupuesto a su nodo o exclusión. |
| `B3` Propuesta técnica v1.0 | Redacté la estructura base de 12 secciones con EDT de 12 tareas, CPM (`46 d`), 7 riesgos y cláusulas legales/PI. | Criterio `C3`: cubre las 12 secciones obligatorias antes de inyectar cifras finales de la variante asignada. |
| `B6` Contrato, TdR y ANS | Construí lista de verificación contractual de 14 ítems, matriz TdR de 8 requisitos y tabla de 4 métricas ANS con ventana, instrumento y compensación. | Criterio `C7`: integra formalmente los tres instrumentos de validación contractual y técnica. |

## 4. Enlaces a los entregables

- [ ] B1. Análisis comparativo de proveedores (2 categorías, 3 alternativas reales c/u): *Pendiente de variante para ajustar capacidad/tiendas reales.*
- [ ] B2. Presupuesto de software y hardware (`.xlsx` con fórmulas, nodos y margen): *Pendiente de variante asignada.*
- [x] B3. Propuesta técnica (12 secciones, diagrama de arquitectura/despliegue, EDT y riesgos) versión 1.0 base: [`03-propuesta-tecnica-v1.0.md`](./03-propuesta-tecnica-v1.0.md) · [`03-diagrama-arquitectura-despliegue.svg`](./03-diagrama-arquitectura-despliegue.svg) · [`03-diagrama-arquitectura-despliegue.png`](./03-diagrama-arquitectura-despliegue.png)
- [ ] B4. Presentación a la contraparte (`.pptx`): *Se elabora al cerrar cifras de B1/B2.*
- [ ] B5. Acta de validación (sugerencias clasificadas y ajustes): *Se ejecuta con contraparte antes de la entrega final.*
- [x] B6. Lista de verificación para contrato, matriz de cumplimiento TdR y ANS (base lista para cierre con variante): [`06-contrato-tdr-ans.md`](./06-contrato-tdr-ans.md)
- [ ] B7. Propuesta ajustada versión 1.1 con control de cambios: *Posterior al acta B5.*

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P2] Alternativas por categoría / criterios que suman 100 % | Pendiente variante / Pendiente |
| [P2] Riesgos en la matriz (6 o más) / tareas de la EDT (10 o más, con duración y predecesoras) | 7 riesgos *(impactos $ pendientes)* / 12 tareas EDT con ruta crítica |
| [P2] Sugerencias clasificadas (4 o más) / ajustes de parámetros (2 o más) | Pendiente acta con contraparte / Pendiente |
| [P2] Fecha del acta de validación (anterior a la entrega) | Pendiente (antes de 2026-12-05) |
| Mis hojas de cálculo usan fórmulas | Pendiente B1/B2 tras variante |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-12-01 | Estructura inicial G3-P2: diagrama de despliegue N1–N5 ajustado, borrador completo de 12 secciones de Propuesta Técnica v1.0 con EDT/CPM (12 tareas) y 7 riesgos (`B3`), más lista de contrato (14 ítems), TdR y ANS base (`B6`). | Commit Día 1 G3-P2 |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| `Rubricas_G3.md` y `Guia_Aprendizaje_Propuesta_Tecnica.pdf` (material de apoyo actividad 07) | 2026-12-01 | Validación de secciones, convenciones CPM/contingencia y requisitos contractuales. |
| Artefactos del propio fork (`03-execute/16`, `17`, `23`, `24-week` y `G2-P1`/`G2-P2`) | 2026-12-01 | Trazabilidad real de tiempos manuales, fases EDT, vectores de riesgo y nodos de arquitectura. |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente Antigravity (Gemini) | Reestructuración de EDT/CPM, generación de diagrama SVG/PNG por nodos (`N1`–`N5`) y redacción base de propuesta/contrato. | Borradores base de `B3` y `B6`. | Validé manualmente cálculos ES/EF/LS/LF de la ruta crítica (`46` días hábiles), inspección visual del diagrama y alineación con `Rubricas_G3.md`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso de estudio `SRS-SAB-001` corresponde al equipo del proyecto del año; los documentos y diagramas de esta carpeta son de autoría individual de `@pascuasjhorman-rgb`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@pascuasjhorman-rgb` · Fecha: `2026-12-01`
