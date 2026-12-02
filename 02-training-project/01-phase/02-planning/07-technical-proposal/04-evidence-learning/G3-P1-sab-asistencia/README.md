# G3 · Propuesta técnica · README de entrega

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P1 Especificaciones técnicas |
| Usuario de GitHub del autor | `@pascuasjhorman-rgb` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | Pendiente de confirmación del instructor *(parametrizado hasta asignación oficial)* |
| Caso de estudio (nombre del proyecto de mi fork) | Sistema de Asistencia Biométrica (`SAB / BioSENA`, ref. `SRS-SAB-001` v2.3) |
| Fecha de la última actualización | 2026-12-01 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen en mi fork (ruta) | Cómo lo reutilicé |
|---|---|---|
| Fichas técnicas (`A2`) | `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-sab-asistencia/01-ficha-interpretacion-plataforma.md`, `05-vista-despliegue.md` y `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-06`) | Tomé la pila tecnológica elegida (Python/FastAPI + MariaDB + Nginx + Linux) y la transformé en 4 fichas técnicas neutrales con características medibles (valor, unidad y verificación). |
| Referente técnico (`A3`) | `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-01`, `GOB-05`) y `G2-P2-sab-asistencia/05-politicas-seguridad.md` | Usé las reglas internas previas como contraste explícito frente a la normatividad legal colombiana vigente (Ley 1581/2012, Decreto 1074/2015, Ley 23/1982, Decisión 351/1993 y Ley 1273/2009). |
| Licencias y dependencias (`A4`) | `03-execute/12-week/01-session/design-software/web/package.json` y `G2-P1/03-arquitectura-decisiones.md` | Tomé el listado real de librerías UI/Backend y actualicé el inventario completo verificando licencias PyPI/npm y compatibilidad MIT/BSD frente a GPLv2. |
| Condiciones técnicas (`A5`) | `G1-P1-sab-asistencia/00-insumo-analisis-srs-sab.md` (`RNF-SAB-007`..`015`) y `G2-P2/05-politicas-seguridad.md` (`POL-SEC-06`) | Conservé las metas base p95 $\le 3\text{ s}$, RPO $\le 24\text{ h}$ y RTO $\le 4\text{ h}$, agregando fórmulas de almacenamiento y ancho de banda ligadas a la variante. |

Si algún artefacto no existe en mi fork, indicar de dónde tomé el punto de partida: El formato estándar propio de ficha técnica (`A1`), el referente jurídico completo con enlaces oficiales (`A3`), el análisis formal de licencias/dependencias (`A4`) y la hoja de cálculo económica (`A6`, por generar tras confirmar variante) se construyen desde cero siguiendo `Rubricas_G3.md`.

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué (necesidad del caso o criterio de la rúbrica) |
|---|---|---|
| `A1` Formato ficha técnica | Diseñé desde cero la plantilla `FT-BIO-STD-v1.0` de 15 campos con columna obligatoria de unidad y método de verificación y regla anti-marca. | Criterio `C1`: exige formato propio $\ge 12$ campos alineado a estándares técnicos (ISO/IEC 25010 e IEEE 29148). |
| `A2` Fichas técnicas | Diligencié 4 fichas (`FT-SW-01`, `FT-SW-02`, `FT-HW-01`, `FT-HW-02`) eliminando marcas cerradas y agregando lectores estándar WebAuthn/USB. | Criterio `C2`: exige 2 software + 2 hardware/infraestructura con $\ge 6$ características medibles cada una. |
| `A3` Referente técnico | Verifiqué y documenté 5 normas/estándares en fuentes oficiales del Estado y separé las reglas internas `GOB`/`RN` de la ley vigente. | Criterio `C3`: obliga a incluir Ley 1581 + Decreto 1074, Ley 23, Decisión 351, estándar técnico y separar norma interna de ley. |
| `A4` Licencias | Documenté 7 componentes, 9 dependencias reales y justifiqué el uso de `PyMySQL` (MIT) + licencia propietaria institucional para BioSENA. | Criterio `C4`: requiere dimensionamiento, inventario con alerta de compatibilidad y decisión sobre licencia propia. |
| `A5` Condiciones técnicas | Estructuré 7 parámetros con fórmulas de crecimiento de almacenamiento y ancho de banda pendientes únicamente de los parámetros numéricos de variante. | Criterio `C5`: exige $\ge 5$ parámetros coherentes con fichas y variante. |

## 4. Enlaces a los entregables

- [x] A1. Formato de ficha técnica: [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md)
- [x] A2. Fichas técnicas diligenciadas (4 o más, en curso por parámetro de variante): [`02-fichas-tecnicas-diligenciadas.md`](./02-fichas-tecnicas-diligenciadas.md)
- [x] A3. Referente técnico (5 referentes con fecha y enlace oficial de verificación): [`03-referente-tecnico-normatividad.md`](./03-referente-tecnico-normatividad.md)
- [x] A4. Dimensionamiento de licencias e inventario de dependencias (en curso por parámetro de variante): [`04-dimensionamiento-licencias.md`](./04-dimensionamiento-licencias.md)
- [x] A5. Estimación de condiciones técnicas (7 parámetros, en curso por parámetro de variante): [`05-condiciones-tecnicas.md`](./05-condiciones-tecnicas.md)
- [ ] A6. Estimación preliminar de condiciones económicas (hoja de cálculo `.xlsx` con fórmulas): *Se genera al confirmar variante asignada.*

## 5. Autoevaluación de mínimos (marca solo lo que verificaste)

Los mínimos y las rúbricas están en `Rubricas_G3.md` (carpeta `03-support-material` de esta actividad).

| Mínimo | Mi conteo |
|---|---|
| [P1] Fichas diligenciadas / características medibles por ficha | 4 fichas / 6 a 7 medibles por ficha *(falta cerrar valores numéricos de variante)* |
| [P1] Referentes técnicos (4 o más) / incluyen Ley 1581 de 2012, Ley 23 de 1982, Decisión Andina 351 y un estándar | 5 referentes / sí |
| [P1] Componentes de licencias / dependencias inventariadas | 7 componentes / 9 dependencias |
| Mis hojas de cálculo usan fórmulas | En construcción (A6 pendiente de variante) |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-12-01 | Estructura inicial G3-P1: formato A1, base de 4 fichas A2, referente normativo completo A3, análisis de licencias/dependencias A4 y condiciones técnicas A5. | Commit Día 1 G3-P1 |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| Secretaría del Senado — Ley 1581 de 2012 ([ley_1581_2012.html](http://www.secretariasenado.gov.co/senado/basedoc/ley_1581_2012.html)) | 2026-12-01 | Verificación artículos de datos sensibles biométricos y transferencia/transmisión. |
| Gestor Normativo Función Pública — Ley 1581 y Decreto 1074 de 2015 ([norma 49981](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981)) | 2026-12-01 | Confirmación reglamentación compilada en capítulos 25 y 26 del DUR 1074/2015. |
| Dirección Nacional de Derecho de Autor — Ley 23 de 1982 y Decisión 351 de 1993 ([derechodeautor.gov.co](https://www.derechodeautor.gov.co)) | 2026-12-01 | Verificación derechos morales, cesión patrimonial de software y registro declarativo. |
| Secretaría del Senado — Ley 1273 de 2009 ([ley_1273_2009.html](https://www.secretariasenado.gov.co/senado/basedoc/ley_1273_2009.html)) | 2026-12-01 | Referente penal de protección de información, datos y prevención de suplantación. |
| PyPI / Documentación oficial de paquetes (`fastapi`, `uvicorn`, `pydantic`, `sqlalchemy`, `PyMySQL`, `argon2-cffi`, `reportlab`, `openpyxl`, `mariadb`) | 2026-12-01 | Verificación de licencias permisivas (MIT/BSD) vs. copyleft (GPLv2/LGPL). |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Asistente Antigravity (Gemini) | Estructuración de tablas técnicas a partir de `G2` y `03-execute/`, búsqueda de fuentes legales y redacción de especificaciones. | Borradores base de `A1`, `A2`, `A3`, `A4` y `A5`. | Contrasté cada norma y licencia en enlaces oficiales (Secretaría del Senado, Función Pública, DNDA, PyPI) y verifiqué coherencia frente a `Rubricas_G3.md` y `SRS-SAB-001`. |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año en mi fork, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. Si trabajé con compañeros de equipo, lo indico aquí: el caso de estudio `SRS-SAB-001` corresponde al proyecto del equipo del año, mientras que esta estructuración técnica, fichas y licenciamiento son de autoría individual de `@pascuasjhorman-rgb`.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `@pascuasjhorman-rgb` · Fecha: `2026-12-01`
