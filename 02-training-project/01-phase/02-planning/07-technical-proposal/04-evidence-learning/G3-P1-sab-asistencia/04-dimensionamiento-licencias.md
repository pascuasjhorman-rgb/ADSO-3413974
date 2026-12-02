# A4 · Dimensionamiento de Licencias e Inventario de Dependencias (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Entregable:** Guía 3 · Producto 1 · Artefacto A4 (RAP 593060)  
**Reutilización en el fork:** Base de dependencias consultada en `G2-P1/01-ficha-interpretacion-plataforma.md`, `G2-P1/03-arquitectura-decisiones.md`, `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-06`) y referencia de frontend en `03-execute/12-week/01-session/design-software/web/package.json`.

> **Estado respecto a la Variante del Escenario:** Las tipologías de licencia, modelos de cobro, inventario real de paquetes del código, alertas de compatibilidad y decisión de licencia del software propio están cerrados. Las celdas de **cantidad calculada exacta y costo resultante por periodo** marcadas con **`[PENDIENTE_VARIANTE]`** se calcularán con fórmula viva en la hoja de cálculo y en la tabla final apenas se confirme la variante asignada (A, B, C o D).

---

## 1. Dimensionamiento de Licencias por Componente Tecnológico (7 Componentes)

| # | Componente Tecnológico | Producto / Tecnología Seleccionada | Tipo de Licencia | Modelo de Cobro | Fórmula de Cálculo (según Variante) | Cantidad Calculada | Costo y Periodo (COP sin IVA) | Obligación de Cumplimiento Legal / Técnico |
|---|---|---|---|---|---|---|---|---|
| **1** | **Sistema Operativo Servidor** | Ubuntu Server 22.04 LTS | Código abierto (GPL / Ubuntu Main) | Gratuita por instancia (o suscripción Ubuntu Pro opcional) | `1` instancia productiva (+ `1` respaldo/staging si `disponibilidad >= 99,9%`) | **`[PENDIENTE_VARIANTE]`** | `$0` (edición estándar comunitaria LTS) | Mantener avisos de licencia en imagen del sistema; no requiere redistribuir aplicación web que corre en espacio de usuario. |
| **2** | **Motor de Base de Datos** | MariaDB Community Server 10.4+ (InnoDB) | Código abierto Copyleft (**GNU GPL v2**) | Gratuita por instancia de servidor | `1` instancia primaria compartida para todas las sedes (`N_sedes`) | `1` instancia lógica | `$0` (edición Community) | Se consume exclusivamente vía red TCP/3306 por el backend. Si se distribuyera empaquetado *on-premise* dentro de un instalador binario, aplicaría obligación de entregar código de MariaDB bajo GPL v2. |
| **3** | **Runtime y Framework Backend** | Python 3.12 + FastAPI + Uvicorn | Código abierto permisivo (PSF / **MIT** / **BSD-3**) | Gratuita por uso/despliegue | `1` entorno API (workers = `max(2, ceil(concurrentes / 30))`) | **`[PENDIENTE_VARIANTE]`** | `$0` | Conservar avisos de copyright y textos de licencia MIT/BSD en carpeta `LICENSES/` o metadatos de despliegue. |
| **4** | **Proxy Inverso y Certificados TLS** | Nginx + Certbot (Let's Encrypt) | Código abierto permisivo (**2-Clause BSD** / Apache-2.0) | Gratuita por nodo + renovación TLS automática cada 90 días | `1` proxy por nodo de entrada pública | **`[PENDIENTE_VARIANTE]`** | `$0` | Conservar aviso de licencia BSD de Nginx; automatizar renovación ACME sin interrupción del puerto `443`. |
| **5** | **Infraestructura Hosting / Nube (IaaS)** | VPS Linux / Instancia Cloud + Almacenamiento Backup | Suscripción de servicio gestionado (Comercial) | **Suscripción mensual** por recurso asignado (vCPU, RAM, SSD) | Escalado según `usuarios_concurrentes` y `disponibilidad_objetivo` de la variante | **`[PENDIENTE_VARIANTE]`** | **`[PENDIENTE_VARIANTE]`** / mes | Cumplir Términos de Servicio del proveedor y formalizar contrato de **transmisión de datos** (Decreto 1074 de 2015) con respaldo SLA acordado. |
| **6** | **Control de Versiones y CI/CD** | Git + GitHub (Organización / Free o Team) | Mixta: Git (**GPL v2**) / GitHub (**Suscripción SaaS**) | Gratuita (repositorios estándar / límite 2.000 min Actions) o **Nominal** por desarrollador | `3` cuentas nominales del equipo de desarrollo + `1` repositorio del sistema | `3` cuentas nominales | `$0` (plan Free) o tarifa nominal si pasa a privado corporativo | No publicar secretos, credenciales `.env`, ni datos reales de titulares en el repositorio (Ley 1581 de 2012). |
| **7** | **Herramienta de Modelado y Gestión** | Draw.io (diagrams.net) / Suite Ofimática | **Apache-2.0** (Draw.io) / Suscripción o LibreOffice (MPL-2.0) | Gratuita (Draw.io / LibreOffice) o suscripción nominal por puesto | `3` estaciones de ingeniería/soporte | `3` estaciones | `$0` (alternativa abierta verificada) | Uso autorizado comercialmente sin restricciones académicas ni marcas de agua propietarias. |

---

## 2. Inventario de Dependencias del Código y Compatibilidad de Licencias (9 Dependencias)

Inventario de librerías reales de la pila backend (`Python/FastAPI`) y referencia de interfaz (`web/package.json` del fork `12-week`), verificadas en registros oficiales PyPI/npm a fecha `2026-12-01`:

| # | Dependencia / Paquete | Rol en BioSENA / SAB | Licencia Verificada | Clasificación | Alerta de Compatibilidad / Restricciones |
|---|---|---|---|---|---|
| **1** | `fastapi` | Framework principal de API REST y enrutamiento (`COMP-01`..`06`) | **MIT License** | Permisiva | Sin conflicto; compatible con software propietario o institucional cerrado. Solo exige conservar nota de copyright. |
| **2** | `uvicorn` | Servidor ASGI de alto rendimiento asíncrono | **BSD-3-Clause** | Permisiva | Sin conflicto; permite uso comercial y cerrado conservando texto BSD y cláusula de no endoso. |
| **3** | `pydantic` | Validación tipada de contratos JSON (`/api/v1/`) | **MIT License** | Permisiva | Sin conflicto; compatible con código propietario. |
| **4** | `sqlalchemy` | ORM y capa de acceso a datos / pool de conexiones | **MIT License** | Permisiva | Sin conflicto; permite distribuir modelo de datos propietario sin liberar código fuente. |
| **5** | `PyMySQL` | Conector puro en Python hacia MariaDB por TCP `3306` | **MIT License** | Permisiva | **Decisión clave de compatibilidad:** Se elige `PyMySQL` (MIT) en lugar del conector C `MySQLdb`/`mariadb` (**LGPL-2.1+ / GPL**) para evitar vinculación directa con librerías copyleft en compilación. |
| **6** | `argon2-cffi` | Hashing robusto con sal individual para contraseñas (`RNF-SAB-003`) | **MIT License** | Permisiva | Sin conflicto; `argon2-cffi-bindings` subyacente también usa licencia **MIT**. |
| **7** | `reportlab` | Generación de reportes oficiales de sesión en PDF (`RF-SAB-045`) | **BSD License** | Permisiva | Sin conflicto; habilita generación PDF comercial conservando créditos BSD en documentación técnica. |
| **8** | `openpyxl` | Exportación de actas y consolidados en Excel XLSX (`RF-SAB-046`) | **MIT License** | Permisiva | Sin conflicto; incluye helpers menores bajo licencia PSF-2.0, totalmente compatible. |
| **9** | `lucide-react` / `react` *(ref. fork `12-week/web`)* | Iconografía accesible y componentes base de interfaz web | **ISC** / **MIT License** | Permisivas | Ambas son altamente permisivas y 100 % compatibles con software propietario o código abierto. |

### Conclusión del Análisis de Compatibilidad
No existen incompatibilidades legales ni riesgos de *copyleft viral* (como AGPL o GPL enlazada en tiempo de ejecución) dentro del código de BioSENA: **el 100 % de las librerías enlazadas directamente al código backend y frontend utilizan licencias permisivas (MIT, BSD, ISC)**. El motor MariaDB (GPL v2) opera desacoplado como proceso de red independiente a través de `PyMySQL` (MIT).

---

## 3. Decisión y Justificación de la Licencia del Software Propio (BioSENA / SAB)

* **Modelo seleccionado:** **Software Propietario con Licenciamiento Institucional / Comercial Cerrado (Modelo de Suscripción SaaS por Sede o Cesión Patrimonial Escrita al Cliente SENA/Institución).**
* **Justificación técnica y jurídica:**
  1. **Compatibilidad legal con las dependencias:** Al utilizar exclusivamente dependencias permisivas (MIT/BSD/ISC), el equipo autor conserva plena libertad jurídica (Ley 23 de 1982 y Decisión Andina 351 de 1993) para licenciar el código original bajo términos propietarios o cederlo patrimonialmente por escrito al contratante, sin violar ninguna licencia de terceros.
  2. **Protección de seguridad y lógica biométrica:** Mantener cerrado el código fuente de producción impide la exposición pública de reglas antifraude, validación de tokens QR/OTP e integración de biometría ante posibles atacantes (mitigando acceso abusivo tipificado en la Ley 1273 de 2009).
  3. **Viabilidad comercial y mantenimiento:** Permite ofrecer a la institución un modelo de uso exclusivo o suscripción con soporte, garantía de `12` meses y evolución controlada, manteniendo la protección de los derechos morales de los autores y transfiriendo o licenciando los derechos patrimoniales según lo pactado en el contrato.
