# A4 · Dimensionamiento de Licencias e Inventario de Dependencias (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 1 · Artefacto A4 (RAP 593060)  
**Variante aplicada:** **Variante B** (`120` usuarios totales, `30` concurrentes pico, `2` sedes, `99,5 %` disponibilidad, TRM `$4.000 COP/USD`)  
**Reutilización en el fork:** Base de dependencias consultada en `G2-P1/01-ficha-interpretacion-plataforma.md`, `G2-P1/03-arquitectura-decisiones.md`, `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-06`) y referencia de frontend en `03-execute/12-week/01-session/design-software/web/package.json`.

---

## 1. Dimensionamiento de Licencias por Componente Tecnológico (8 Componentes)

| # | Componente Tecnológico | Producto / Tecnología Seleccionada | Tipo de Licencia | Modelo de Cobro | Fórmula de Cálculo (Variante B) | Cantidad Calculada | Costo y Periodo (COP sin IVA) | Obligación de Cumplimiento Legal / Técnico |
|---|---|---|---|---|---|---|---|---|
| **1** | **Sistema Operativo Servidor** | Ubuntu Server 22.04 LTS | Código abierto (GPL / Ubuntu Main) | Gratuita por instancia (sin soporte comercial Ubuntu Pro) | `1` instancia productiva (`99,5 %` no exige clúster multi-región activo-activo) | `1` instancia servidor | `$0` / mes | Mantener avisos de licencia en imagen base del sistema; la aplicación web corre en espacio de usuario vía Python/Docker sin copyleft viral. |
| **2** | **Motor de Base de Datos** | MariaDB Community Server 10.4+ (InnoDB) | Código abierto Copyleft (**GNU GPL v2**) | Gratuita por instancia de servidor | `1` instancia lógica compartida para las `2` sedes (`120` usuarios) | `1` instancia BD | `$0` / mes | Se consume vía red TCP/`3306` con conector `PyMySQL` (MIT). No se distribuye empaquetado como software instalado en cliente. |
| **3** | **Runtime y Framework Backend** | Python 3.12 + FastAPI + Uvicorn | Código abierto permisivo (PSF / **MIT** / **BSD-3**) | Gratuita por despliegue | `workers = max(2, ceil(30 / 15) + 1) = 4` procesos ASGI en `1` entorno API | `1` entorno (`4` workers) | `$0` / mes | Conservar avisos de copyright y textos MIT/BSD en carpeta `LICENSES/` del proyecto. |
| **4** | **Proxy Inverso y Certificados TLS** | Nginx + Certbot (Let's Encrypt) | Código abierto permisivo (**2-Clause BSD** / Apache-2.0) | Gratuita por nodo + renovación TLS ACME | `1` proxy por nodo de entrada pública (`N2`) | `1` nodo proxy TLS | `$0` / mes | Conservar texto BSD de Nginx; renovar certificado Let's Encrypt automáticamente cada 90 días sin caída del puerto `443`. |
| **5** | **Infraestructura Hosting / Nube (IaaS)** | VPS Cloud Linux (`4 vCPU`, `8 GB RAM`, `160 GB SSD`, backups `+20 %`) | Suscripción de servicio gestionado (Comercial) | **Suscripción mensual** por capacidad asignada | `1` instancia escalada para `30` concurrentes pico (`$57,60 USD/mes × $4.000 TRM`) | `1` VPS Cloud (+ `1` volumen backup `250 GB`) | `$230.400 / mes` (VPS) + `$20.000 / mes` (Storage `N4`) = `$250.400 / mes` (`$3.004.800 / año`) | Cumplir Términos de Servicio del proveedor y suscribir contrato de **transmisión de datos personales** (Decreto 1074 de 2015, art. 2.2.2.25.5.2). |
| **6** | **Dominio Institucional y DNS** | Dominio `.com.co` / TLS DNS gestionado | Suscripción anual por nombre de dominio | **Suscripción anual** | `1` dominio productivo unificado para las `2` sedes | `1` dominio / año | `$120.000 / año` (`$360.000` en 36 m) | Mantener titularidad del dominio a nombre de la entidad contratante y registros DNS CAA/SPF activos. |
| **7** | **Control de Versiones y CI/CD** | Git + GitHub (Plan Free / GitHub Actions) | Mixta: Git (**GPL v2**) / GitHub (**Suscripción SaaS**) | Gratuita (hasta 2.000 min/mes Actions privados) | `3` cuentas nominales desarrolladores + `1` repositorio institucional | `3` cuentas nominales | `$0 / mes` | Prohibido almacenar credenciales `.env`, llaves TLS privadas o datos personales reales en el repositorio (Ley 1581 de 2012). |
| **8** | **Herramienta de Modelado y Documentación** | Draw.io (diagrams.net) + LibreOffice / Suite abierta | **Apache-2.0** (Draw.io) / **MPL-2.0** (LibreOffice) | Gratuita comercialmente sin licencia por asiento | `3` estaciones de desarrollo/gestión | `3` estaciones | `$0` (licencia abierta libre) | Alternativa legalmente verificada para uso comercial sin pago de licencias ofimáticas propietarias. |

> **Nota sobre costo de reemplazo de librería (`Anexo D`):** En caso de requerir reemplazar una librería (por ejemplo cambiar `reportlab` por otro generador PDF), el costo estimado de refactorización se calcula como `horas_desarrollo × tarifa_hora` (`12 h × $45.000 = $540.000 COP`), valor menor a adquirir licencias PDF comerciales propietarias (`>$2.000.000/año`).

---

## 2. Inventario de Dependencias del Código y Compatibilidad de Licencias (9 Dependencias)

Inventario de librerías reales de la pila backend (`Python/FastAPI`) y referencia de interfaz (`web/package.json` del fork `12-week`), verificadas en PyPI/npm a fecha `2026-12-01`:

| # | Dependencia / Paquete | Rol en BioSENA / SAB | Licencia Verificada | Clasificación | Alerta de Compatibilidad / Restricciones |
|---|---|---|---|---|---|
| **1** | `fastapi` | Framework principal de API REST y enrutamiento (`COMP-01`..`06`) | **MIT License** | Permisiva | Sin conflicto; compatible con software propietario o institucional cerrado. Exige conservar aviso de copyright. |
| **2** | `uvicorn` | Servidor ASGI de alto rendimiento asíncrono | **BSD-3-Clause** | Permisiva | Sin conflicto; permite uso comercial y cerrado conservando texto BSD y cláusula de no endoso. |
| **3** | `pydantic` | Validación tipada de contratos JSON (`/api/v1/`) | **MIT License** | Permisiva | Sin conflicto; compatible con código propietario. |
| **4** | `sqlalchemy` | ORM y capa de acceso a datos / pool de conexiones | **MIT License** | Permisiva | Sin conflicto; permite distribuir modelo de datos propietario sin liberar código fuente. |
| **5** | `PyMySQL` | Conector puro en Python hacia MariaDB por TCP `3306` | **MIT License** | Permisiva | **Decisión clave de compatibilidad:** Se elige `PyMySQL` (**MIT**) en lugar del conector C `MySQLdb`/`mariadb` (**LGPL-2.1+ / GPL**) para evitar vinculación directa con librerías copyleft. |
| **6** | `argon2-cffi` | Hashing robusto con sal individual para contraseñas (`RNF-SAB-003`) | **MIT License** | Permisiva | Sin conflicto; `argon2-cffi-bindings` subyacente también usa licencia **MIT**. |
| **7** | `reportlab` | Generación de reportes oficiales de sesión en PDF (`RF-SAB-045`) | **BSD License** | Permisiva | Sin conflicto; habilita generación PDF comercial conservando créditos BSD en documentación técnica. |
| **8** | `openpyxl` | Exportación de actas y consolidados en Excel XLSX (`RF-SAB-046`) | **MIT License** | Permisiva | Sin conflicto; incluye helpers menores bajo licencia PSF-2.0, totalmente compatible. |
| **9** | `lucide-react` / `react` *(ref. fork `12-week/web`)* | Iconografía accesible y componentes base de interfaz web | **ISC** / **MIT License** | Permisivas | Ambas son altamente permisivas y 100 % compatibles con software propietario o código abierto. |

### Conclusión del Análisis de Compatibilidad
**Cero conflictos copyleft:** el `100 %` de las dependencias enlazadas al código de aplicación usan licencias permisivas (`MIT`, `BSD`, `ISC`). El motor `MariaDB` (`GPL v2`) opera como servicio aislado por red TCP/`3306` a través de `PyMySQL` (`MIT`), eliminando cualquier obligación de liberar el código propio de BioSENA bajo GPL.

---

## 3. Decisión y Justificación de la Licencia del Software Propio (BioSENA / SAB)

* **Licencia seleccionada:** **Licencia Institucional Propietaria / Cesión Patrimonial Escrita al Contratante** (regida por la **Ley 23 de 1982** y la **Decisión Andina 351 de 1993**).
* **Justificación en 3 pilares:**
  1. **Compatibilidad jurídica verificada:** Ninguna dependencia vinculada impone *copyleft* (MIT/BSD/ISC únicamente), habilitando legalmente la comercialización o entrega cerrada de BioSENA.
  2. **Protección de controles de seguridad:** Mantener cerrado el código fuente productivo resguarda las validaciones anti-suplantación y lógica de tokens QR/OTP frente a ingeniería inversa maliciosa (alineado con Ley 1273 de 2009).
  3. **Sostenibilidad del modelo contratado:** Protege los derechos morales perpetuos de los autores (`@pascuasjhorman-rgb` y equipo) y entrega al cliente derecho de uso exclusivo o propiedad patrimonial escrita sobre las `2` sedes y `120` usuarios con soporte a `36` meses.
