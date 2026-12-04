# B1 · Análisis Comparativo de Proveedores y TCO a 36 Meses (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 2 · Artefacto B1 (RAP 593062)  
**Hoja de cálculo con fórmulas vivas:** [`01-comparativo-proveedores.xlsx`](./01-comparativo-proveedores.xlsx)  
**Fecha de consulta y cotización pública:** `2026-12-03` · **TRM:** `$4.000 COP/USD` · **Valores sin IVA** (Anexo D)

---

## 1. Categoría 1: Infraestructura Cloud / VPS Linux (Comparado contra Ficha `FT-HW-01`)

**Especificación base normalizada (igual para todas las alternativas):** `4 vCPU`, `8 GiB RAM`, `160 GB SSD NVMe/Regular`, sistema Linux Ubuntu 22.04 LTS, $\ge 4\text{ TB}$ transferencia mensual, backups automáticos de plataforma y SLA $\ge 99{,}9\%$.

### 1.1 Alternativas Reales Evaluadas (3 Proveedores)

| # | Proveedor y Plan | Especificaciones Verificadas | Precio Base Mensual | Backups Automáticos | Total Mensual (COP sin IVA) | Fuente / Enlace y Fecha de Consulta |
|---|---|---|---|---|---|---|
| **1** | **DigitalOcean** — Basic Droplet (`4 vCPU / 8 GB / 160 GB SSD / 5 TB`) *(Recomendada)* | 4 vCPU, 8 GiB RAM, 160 GB SSD, **5 TB** salida, **SLA 99,99 %** | `$48,00 USD` (`$192.000`) | `+20 %` (`$9,60 USD` = `$38.400`) | **`$230.400 COP/mes`** (`$57,60 USD`) | [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets) · Consultado: `2026-12-03` |
| **2** | **Vultr** — Cloud Compute Regular (`vc2-4c-8gb`) *(Mejor Descartada)* | 4 vCPU, 8 GB RAM, 160 GB SSD, **4 TB** salida, SLA 99,99 % | `$40,00 USD` (`$160.000`) | `+20 %` (`$8,00 USD` = `$32.000`) | **`$192.000 COP/mes`** (`$48,00 USD`) | [vultr.com/pricing](https://www.vultr.com/pricing/) · Consultado: `2026-12-03` |
| **3** | **Akamai Cloud (Linode)** — Shared CPU (`Linode 8 GB`) | 4 vCPU, 8 GB RAM, 160 GB SSD, 5 TB salida, SLA 99,99 % | `$48,00 USD` (`$192.000`) | `$20,00 USD` (`$80.000`, tier 8 GB) | **`$272.000 COP/mes`** (`$68,00 USD`) | [linode.com/pricing](https://www.linode.com/pricing/) · Consultado: `2026-12-03` |

### 1.2 Matriz de Criterios Ponderados (Suma = `100 %`, Escala `1` a `5`)

| Criterio de Evaluación | Peso (%) | DigitalOcean | Vultr | Akamai / Linode | Justificación Técnica |
|---|---|---|---|---|---|
| 1. Costo mensual y TCO a 36 meses | `25 %` | `4,2` | `4,9` | `3,4` | Vultr tiene la tarifa base menor (`$40 USD`); DigitalOcean equilibra precio y cuota extra de red. |
| 2. Transferencia y cumplimiento `FT-HW-01` | `20 %` | `4,8` | `4,2` | `4,8` | DigitalOcean y Linode ofrecen `5 TB` salientes frente a `4 TB` de Vultr (mayor holgura para descargas PDF/XLSX). |
| 3. SLA de disponibilidad y estabilidad Américas | `25 %` | `4,8` | `4,4` | `4,7` | SLA documentado `99,99 %` con créditos automáticos y baja latencia hacia Colombia (centros NY/Miami). |
| 4. Gestión de backups automáticos y panel | `15 %` | `4,7` | `4,3` | `4,2` | Snapshots y backups integrados `+20 %` con restauración en 1 clic sin tarifas fijas escalonadas. |
| 5. Documentación, API y soporte técnico | `15 %` | `4,6` | `4,0` | `4,4` | Amplia documentación para Docker/Nginx/FastAPI que acelera diagnóstico por el equipo ADSO. |
| **PUNTAJE PONDERADO (/100)** | **`100 %`** | **`92,1`** | **`88,2`** | **`85,5`** | **Ganador Categoría 1: DigitalOcean** |

### 1.3 TCO a 36 Meses (Recomendada vs. Mejor Descartada — COP sin IVA)

| Rubro TCO (36 Meses) | Periodicidad | DigitalOcean *(Recomendada)* | Vultr *(Mejor Descartada)* |
|---|---|---|---|
| Suscripción VPS (`4 vCPU / 8 GB / 160 GB + Backups`) | 36 meses | `$8.294.400` | `$6.912.000` |
| Almacenamiento externo Object Storage `N4` (`250 GB`, `$5 USD/m`) | 36 meses | `$720.000` | `$720.000` |
| Adquisición / Aprovisionamiento inicial Linux, Docker y TLS (`35 h`) | Único | `$1.575.000` | `$1.575.000` |
| Licencias SO/DB/Proxy (`Ubuntu`, `MariaDB`, `Nginx`) | 36 meses | `$0` | `$0` |
| Operación y monitoreo continuo (`30 %` cuota soporte `36 m`) | 36 meses | `$3.780.000` | `$3.780.000` |
| Capacitación operativa en administración nube (`10 h`) | Único | `$450.000` | `$450.000` |
| **TCO TOTAL A 36 MESES (COP sin IVA)** | **36 meses** | **`$14.819.400`** | **`$13.437.000`** |

**Justificación de descarte (Vultr y Linode):** Aunque **Vultr** resulta `$1.382.400` más económico en 36 meses (`$38.400/mes`), ofrece `1 TB` menos de transferencia mensual (`4 TB` vs. `5 TB`) y menor puntaje en madurez operativa/backups y soporte comunitario para el equipo; **Linode** iguala características pero eleva su plan de backups a `$20 USD/mes`, resultando más costoso sin beneficios adicionales. Se recomienda **DigitalOcean** dentro del presupuesto con holgura sobrada bajo el tope.

---

## 2. Categoría 2: Lectores Biométricos USB para Aulas (Comparado contra Ficha `FT-HW-02`)

**Especificación base normalizada:** `5` unidades físicas (`2` por cada una de las `2` sedes de Variante B + `1` unidad de contingencia), sensor óptico `>= 500 DPI`, captura `<= 1,5 s`, USB `2.0+`, compatible Windows/Linux sin atadura exclusiva de marca.

### 2.1 Alternativas Reales Evaluadas en Colombia (3 Proveedores)

| # | Dispositivo / Proveedor | Especificaciones Verificadas | Precio Unitario Referencia (Mercado CO) | Valor Unitario Base sin IVA | Total `5` Unidades (COP sin IVA) | Fuente / Enlace y Fecha de Consulta |
|---|---|---|---|---|---|---|
| **1** | **HID DigitalPersona U.are.U 4500 USB** *(Recomendada)* | Sensor óptico `512 DPI`, carcasa metálica pesada, USB 2.0, SDK multiplataforma | `$285.000 – $312.000 COP` (IVA incl.) | **`$260.000 COP`** | **`$1.300.000 COP`** | MercadoLibre Colombia ([mercadolibre.com.co](https://www.mercadolibre.com.co)) · Consultado: `2026-12-03` |
| **2** | **ZKTeco ZK4500 / Serie Enrolador USB** *(Mejor Descartada)* | Sensor óptico `500 DPI`, USB 2.0, LED indicativo, Windows/Linux | `$300.000 – $340.000 COP` (IVA incl.) | **`$280.000 COP`** | **`$1.400.000 COP`** | MercadoLibre Colombia ([mercadolibre.com.co](https://www.mercadolibre.com.co)) · Consultado: `2026-12-03` |
| **3** | **SecuGen Hamster Pro 20 (HU20)** | Sensor óptico FAP 20 certificado FBI, IP54, USB 2.0 | `$650.000 – $790.000 COP` | **`$580.000 COP`** | **`$2.900.000 COP`** | MercadoLibre Colombia ([mercadolibre.com.co](https://www.mercadolibre.com.co)) · Consultado: `2026-12-03` |

### 2.2 Matriz de Criterios Ponderados (Suma = `100 %`, Escala `1` a `5`)

| Criterio de Evaluación | Peso (%) | HID DigitalPersona 4500 | ZKTeco ZK4500/9500 | SecuGen Hamster Pro 20 |
|---|---|---|---|---|
| 1. Costo adquisición unitario y TCO 36 meses | `25 %` | `4,9` | `4,6` | `2,2` |
| 2. Compatibilidad de SDK en Linux / Windows y web | `25 %` | `4,8` | `4,0` | `4,7` |
| 3. Disponibilidad de stock inmediato en Colombia | `20 %` | `4,8` | `4,2` | `3,0` |
| 4. Durabilidad operativa del sensor (`>= 500k` lecturas) | `15 %` | `4,6` | `4,0` | `4,8` |
| 5. Garantía local y reposición rápida | `15 %` | `4,5` | `4,2` | `3,5` |
| **PUNTAJE PONDERADO (/100)** | **`100 %`** | **`95,0`** | **`84,4`** | **`71,4`** |

### 2.3 TCO a 36 Meses (Recomendada vs. Mejor Descartada — COP sin IVA)

| Rubro TCO (36 Meses) | Periodicidad | HID DigitalPersona 4500 *(Rec.)* | ZKTeco ZK4500 *(Desc.)* |
|---|---|---|---|
| Adquisición `5` lectores biométricos USB (`FT-HW-02`) | Único | `$1.300.000` | `$1.400.000` |
| Accesorios montaje USB y kit pruebas en `2` sedes | Único | `$180.000` | `$180.000` |
| Licencias SDK / driver básico de captura | 36 meses | `$0` | `$0` |
| Soporte físico preventivo (1 reemplazo estimado año 2–3) | 36 meses | `$260.000` | `$280.000` |
| Calibración y mantenimiento estaciones de aula (`36 m`) | 36 meses | `$180.000` | `$240.000` |
| Capacitación operativa en 2 sedes (`4 h`) | Único | `$180.000` | `$180.000` |
| **TCO TOTAL A 36 MESES (COP sin IVA)** | **36 meses** | **`$2.100.000`** | **`$2.280.000`** |

**Justificación de descarte (`ZKTeco` y `SecuGen`):** **SecuGen Hamster Pro 20** duplica más del `220 %` el costo unitario sin ventaja funcional necesaria para entornos de aula; **ZKTeco** tiene precio ligeramente superior y menor disponibilidad continua de SDK Linux frente al estándar ampliamente probado de **HID DigitalPersona 4500**, el cual además ofrece menor TCO total (`$2.100.000`) y reposición inmediata en Colombia.
