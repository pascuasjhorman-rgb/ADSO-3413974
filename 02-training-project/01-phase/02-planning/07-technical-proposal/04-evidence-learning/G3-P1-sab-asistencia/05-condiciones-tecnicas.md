# A5 · Estimación de Condiciones Técnicas de Capacidad y Servicio (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 1 · Artefacto A5 (RAP 593060)  
**Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes pico, `2` sedes —Comercio e Industria—, `99,5 %` disponibilidad mensual)  
**Reutilización en el fork:** Metas técnicas base derivadas de `G2-P1/01-ficha-interpretacion-plataforma.md`, `G2-P1/05-vista-despliegue.md` y `G2-P2/05-politicas-seguridad.md`.

---

## 1. Matriz de Parámetros Técnicos Estimados (7 Parámetros — Variante B)

| # | Parámetro de Capacidad o Servicio | Valor Estimado (Variante B) | Fórmula / Supuesto Declarado | Coherencia con Fichas Técnicas |
|---|---|---|---|---|
| **1** | **Usuarios totales activos y sedes operativas** | **`120` usuarios en `2` sedes** (`110` aprendices, `8` instructores, `2` superadmins) | Parámetros directos del Anexo A (**Variante B**): Sede Comercio y Sede Industria de Neiva (~4 fichas activas simultáneas de 30 aprendices). | `FT-SW-01` (#4) y `FT-HW-02` (#8: `5` lectores) |
| **2** | **Usuarios concurrentes en pico operativo** | **`30` concurrentes** *(dimensionado con margen $+25\% = 38$)* | Pico simultáneo al inicio de jornada (07:00, 13:00 y 18:00 h) dentro de ventana de `60 s`. Se asignan `4` workers ASGI Uvicorn y pool DB `>= 150` conexiones. | `FT-SW-01` (#4) y `FT-SW-02` (#2) |
| **3** | **Almacenamiento inicial y crecimiento a 36 meses** | **`32,4 GB` reales estimados** (`64,8 GB` con margen `2×` $\to$ disco **`160 GB SSD`**) | `SO+Apps (10 GB)` + `Cuentas/WebAuthn (120 × 0,1 MB = 0,012 GB)` + `Asistencias 36m (120 × 220 d × 3 × 2 KB = 0,158 GB)` + `Excusas PDF/IMG 36m (120 × 4/año × 3 × 1,5 MB = 2,160 GB)` + `Auditoría/Índices (0,466 GB)` + `7 backups locales rotativos (19,6 GB)` = **`32,40 GB`**. | `FT-HW-01` (#3: `160 GB SSD NVMe`) y `FT-SW-02` |
| **4** | **Ancho de banda requerido en hora pico** | **`17,3 Mbps` pico** *(tráfico mensual estimado `~38 GB/mes`)* | `30 concurrentes × 180 KB (1,44 Mbits) / 5 s = 8,64 Mbps sostenidos × 2 (ráfaga) = 17,3 Mbps`. Cubierto holgadamente por enlace VPS `>= 100 Mbps` y cuota mensual de `5 TB` (`5.000 GB`). | `FT-HW-01` (#4: `5 TB/mes` y `>= 100 Mbps`) |
| **5** | **Disponibilidad mensual objetivo y caída tolerada** | **`99,5 %` mensual** *(máx. **`3,6 horas/mes`** o `216 min`)* | Meta exigida por **Variante B** (superior al `99,0 %` base del SRS, declarada como supuesto contractual). Atendida con instancia VPS SLA `99,99 %` (`DigitalOcean`) y sonda externa `/api/salud` cada `60 s`. | `FT-SW-01` (#5) y `FT-HW-01` (#5) |
| **6** | **Tiempo de respuesta API (p95) y marcación total** | **`API p95 <= 3,0 s`** / **`Marcación <= 30 s`** | Fijado por `RNF-SAB-007` y `RNF-SAB-015` del `SRS-SAB-001` v2.3. La consulta indexada en MariaDB exige `<= 50 ms` y la captura biométrica local `<= 1,5 s`. | `FT-SW-01` (#1 y #2), `FT-SW-02` (#3) y `FT-HW-02` (#2) |
| **7** | **Continuidad y copias de seguridad (RPO / RTO)** | **`RPO <= 24 h`** / **`RTO <= 4 h`** | Copia transaccional diaria `mysqldump --single-transaction` cifrada GPG a las `23:00 h` replicada en volumen externo `N4` (`250 GB Object Storage`), con restauración probada $\le 4\text{ h}$. | `FT-SW-02` (#4 y #5) y diagrama `N4` |

---

## 2. Supuestos Declarados frente al SRS Original

1. **Adaptación a Variante B (Anexo A de `Rubricas_G3.md`):** El `SRS-SAB-001` contempla prueba piloto límite hasta `100` concurrentes y `99,0 %` de disponibilidad base. Para ajustar exactamente la propuesta a la **Variante B** (la que mejor representa las `2` sedes piloto Comercio e Industria), se contrata un escenario operativo nominal de `120` usuarios totales, `30` concurrentes pico y un SLA más exigente de **`99,5 %` mensual** dentro del tope de `$70.000.000 COP` en el primer año.
2. **Margen de capacidad:** El servidor VPS (`4 vCPU`, `8 GiB RAM`) y el margen $+25\%$ permiten absorber picos puntuales por encima de `30` concurrentes sin degradar el `p95 <= 3,0 s`.
