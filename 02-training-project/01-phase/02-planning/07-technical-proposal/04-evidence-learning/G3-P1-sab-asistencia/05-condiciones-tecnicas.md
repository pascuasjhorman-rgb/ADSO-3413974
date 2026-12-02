# A5 · Estimación de Condiciones Técnicas de Capacidad y Servicio (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 1 · Artefacto A5 (RAP 593060)  
**Reutilización en el fork:** Metas técnicas base derivadas de `G2-P1/01-ficha-interpretacion-plataforma.md`, `G2-P1/05-vista-despliegue.md` y `G2-P2/05-politicas-seguridad.md`.

> **Estado respecto a la Variante del Escenario:** Se establecen las fórmulas paramétricas y las metas base invariables del sistema (latencia p95, RPO y RTO). Los valores finales dependientes de usuarios totales, pico concurrente, sedes y disponibilidad objetivo marcados como **`[PENDIENTE_VARIANTE]`** se calcularán automáticamente al confirmar la variante (A, B, C o D).

---

## 1. Matriz de Parámetros Técnicos Estimados (7 Parámetros)

| # | Parámetro de Capacidad o Servicio | Valor Estimado | Fórmula / Supuesto Declarado | Coherencia con Fichas Técnicas |
|---|---|---|---|---|
| **1** | **Usuarios totales activos y sedes operativas** | **`[PENDIENTE_VARIANTE]`** | Toma directamente el parámetro `Usuarios totales` y `Sedes` asignados en el Anexo A de la variante del escenario; incluye roles Aprendiz (aprox. 92 %), Instructor (7 %) y Superadmin (1 %). | `FT-SW-01` (#4) y `FT-HW-02` (#8) |
| **2** | **Usuarios concurrentes en pico operativo** | **`[PENDIENTE_VARIANTE]`** | Supuesto de pico simultáneo al inicio de jornada (07:00, 13:00 y 18:00 h) cuando múltiples fichas escanean QR y validan identidad dentro de la ventana de `60 s`. Se dimensionan workers de Uvicorn y pool DB con margen de seguridad $+25\%$. | `FT-SW-01` (#4) y `FT-SW-02` (#2) |
| **3** | **Almacenamiento inicial y crecimiento a 36 meses** | Base `12 GB` + **`[PENDIENTE_VARIANTE]`** | **Fórmula:** `SO + Apps (8 GB)` + `(Usuarios × 0,05 MB plantilla/cuenta)` + `(Usuarios × 220 sesiones/año × 3 años × 2 KB/registro)` + `(Excusas estimadas: 4 por usuario/año × 1,5 MB promedio adjunto × 3 años)` + `Bitácora (15 %)` + `Backups locales (2x)`. | `FT-HW-01` (#3) y `FT-SW-02` |
| **4** | **Ancho de banda requerido en hora pico** | **`[PENDIENTE_VARIANTE]`** | **Fórmula:** `Pico_concurrentes × 180 KB` (carga inicial SPA en caché o payload JSON + validación QR/WebAuthn) `/ 5 s ventana efectiva × 8 bits = Mbps mínimos sostenidos`, multiplicado por factor de ráfaga `2x`. | `FT-HW-01` (#4) |
| **5** | **Disponibilidad mensual objetivo y caída máxima tolerada** | **`[PENDIENTE_VARIANTE]`** | Derivada de la variante asignada (entre `99,0 %` $\to 7{,}2\text{ h/mes}$ máx. de indisponibilidad, y `99,9 %` $\to 43{,}2\text{ min/mes}$ máx.), midiendo 24×7 el endpoint `/api/salud`. | `FT-SW-01` (#5) y `FT-HW-01` (#5) |
| **6** | **Tiempo de respuesta API (p95) y tiempo de marcación** | `API p95 <= 3,0 s` / `Marcación total <= 30 s` | Fijado por `RNF-SAB-007` y `RNF-SAB-015` del `SRS-SAB-001` v2.3. Con FastAPI asíncrono + pool SQLAlchemy/PyMySQL y lectura local USB/móvil, el tiempo promedio esperado en backend es $< 350\text{ ms}$. | `FT-SW-01` (#1 y #2) y `FT-SW-02` (#3) |
| **7** | **Recuperación ante desastres: RPO y RTO** | `RPO <= 24 h` / `RTO <= 4 h` | Fijado por `POL-SEC-06` (`G2-P2`) y `RNF-SAB-010`: backup diario cifrado GPG a las 23:00 (`--single-transaction`) almacenado fuera del nodo primario (`RPO = 24 h`), y tiempo máximo de aprovisionamiento + restauración (`RTO = 4 h`). | `FT-SW-02` (#4 y #5) |

---

## 2. Resumen de Supuestos Técnicos de Operación

1. **Red local y contingencia:** El flujo QR rotativo (`15 s`) y código numérico (`60 s`) depende de la sincronización horaria NTP del servidor (`<= 2 s` de deriva). Ante pérdida temporal de internet en el aula, el instructor registra asistencia manual en modo contingencia tan pronto se restablezca el enlace (`POL-SEC-05`).
2. **Margen de crecimiento:** Toda fórmula de almacenamiento y conexiones contempla un margen operativo del **25 %** para absorber picos extraordinarios de inicio de trimestre académico sin degradación del p95.
