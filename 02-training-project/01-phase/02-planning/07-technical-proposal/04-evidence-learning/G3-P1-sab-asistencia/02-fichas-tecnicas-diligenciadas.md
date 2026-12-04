# A2 · Fichas Técnicas Diligenciadas (SAB / BioSENA)

**Proyecto:** Sistema de Asistencia Biométrica (SAB / BioSENA) · **Referencia:** `SRS-SAB-001` (v2.3)  
**Autor:** `@pascuasjhorman-rgb` · **Ficha:** 3413974  
**Formato aplicado:** [`01-formato-ficha-tecnica.md`](./01-formato-ficha-tecnica.md) (`FT-BIO-STD-v1.0` — 15 campos)  
**Reutilización en el fork:** Insumos base tomados de `02-training-project/01-phase/02-planning/06-architecture/04-evidence-learning/G2-P1-sab-asistencia/01-ficha-interpretacion-plataforma.md`, `05-vista-despliegue.md` y `03-execute/24-week/02-optional-activity/gobernanza-asistencia.zip` (`GOB-06`).

> **Aplicación de la Variante del Escenario (Anexo A):** Se aplica la **Variante B** (`120` usuarios totales, `30` usuarios concurrentes pico, `2` sedes —Comercio e Industria—, `99,5 %` de disponibilidad mensual objetivo y tope primer año de `$70.000.000 COP`), por ser la variante estructuralmente compatible con el piloto bi-sede definido en el `SRS-SAB-001` v2.3. Conforme al Anexo A de `Rubricas_G3.md`, el ajuste de disponibilidad (`99,0 %` $\to$ `99,5 %`) y de concurrencia (`100` prueba límite $\to$ `30` pico nominal en ficha) se declara explícitamente como supuesto del ejercicio contratado.

---

## Ficha 1 (`FT-SW-01`): Aplicación Web BioSENA / SAB (Software Propio)

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-SW-01` |
| **2. Nombre del componente** | Sistema de Asistencia Biométrica Web — **BioSENA / SAB** *(Software Propio)* |
| **3. Categoría tecnológica** | Software propio (Aplicación Web SPA + API REST Backend) |
| **4. Versión / Edición de referencia** | Versión `1.0` (sobre Python `3.12+`, FastAPI `0.115+`, HTML5/CSS3/ES2022) |
| **5. Descripción funcional y rol en SAB** | Sistema central compuesto por capa de presentación SPA (Aprendiz, Instructor, Superadmin) y capa de negocio/servicios REST bajo arquitectura modular en 3 capas con patrones *Strategy* (verificación WebAuthn/Facial/Manual) y *Facade* (`AsistenciaFacade`). |
| **6. Requisitos y casos de uso atendidos** | `RF-SAB-001` a `RF-SAB-100`; `RNF-SAB-001` a `RNF-SAB-040`; `CU-01` a `CU-30`. |
| **8. Cantidad y unidad de medida** | `1` sistema integral desplegado en entorno productivo cubriendo **`2` sedes** (Comercio e Industria), **`120` usuarios totales** y **`30` concurrentes pico** (Variante B). |
| **9. Compatibilidad e integraciones** | Navegadores Chrome 110+, Edge 110+, Firefox 110+, Safari 16+ (móvil y escritorio desde 320 px); estándar W3C WebAuthn / FIDO2; exportación estándar PDF y XLSX; motor SQL compatible MariaDB/InnoDB. |
| **10. Normas y estándares aplicables** | Ley 1581 de 2012, Decreto 1074 de 2015, Ley 23 de 1982, Decisión Andina 351 de 1993, Ley 1273 de 2009, ISO/IEC 25010, WCAG 2.1/2.2 Nivel AA. |
| **11. Seguridad, privacidad y continuidad** | TLS 1.2+ obligatorio, contraseñas con Argon2id/bcrypt y sal única, JWT con expiración de 30 min, cero almacenamiento de huellas o rostros crudos en logs/BD, bitácora inmutable de auditoría y ruta alternativa sin biometría (`RN-015`). |
| **12. Garantía, soporte y ciclo de vida** | Garantía de corrección de defectos por `12` meses posterior a la entrega productiva; soporte técnico en horario hábil institucional y ciclo de mantenimiento evolutivo a `36` meses. |
| **13. Supuestos y dependencias** | Conectividad HTTP/HTTPS en red institucional o pública hacia el servidor de aplicaciones; sincronización horaria NTP en el servidor. |
| **14. Exclusiones y neutralidad** | Excluye licencias comerciales de suites ofimáticas en cliente y desarrollo de aplicaciones móviles nativas (iOS/Android compiladas); la SPA funciona en cualquier navegador estándar sin atarse a fabricante único. |
| **15. Control documental y fuente** | Autor: `@pascuasjhorman-rgb` · Fecha: `2026-12-01` · Fuente: `SRS-SAB-001` v2.3 y `G2-P1/03-arquitectura-decisiones.md`. |

### 7. Características Técnicas Medibles — `FT-SW-01`

| # | Parámetro técnico | Valor requerido | Unidad de medida | Método de verificación |
|---|---|---|---|---|
| 1 | Latencia de respuesta de consultas y marcación (percentil 95) | $\le 3{,}0$ | Segundos (s) | Prueba de carga automatizada (`k6` / `Locust`) sobre `/api/v1/attendance` con lectura en reporte p95. |
| 2 | Tiempo máximo del flujo completo de marcación de asistencia | $\le 30$ | Segundos (s) | Prueba cronometrada de extremo a extremo desde lectura QR hasta confirmación visual (`RNF-SAB-015`). |
| 3 | Vigencia de código QR rotativo y código manual de contingencia | `15` (QR) / `60` (manual) | Segundos (s) | Inspección de constantes del servidor NTP y prueba de rechazo HTTP 401 tras vencimiento (`RN-004`). |
| 4 | Capacidad de usuarios totales y concurrencia simultánea en pico | `120` totales / `30` concurrentes (soporta ráfaga $+25\% = 38$) | Usuarios totales / concurrentes | Prueba de estrés (`Locust`) con `38` usuarios virtuales concurrentes simulando inicio simultáneo de sesiones. |
| 5 | Disponibilidad mensual objetivo del servicio web | $\ge 99{,}5\%$ (máx. `3,6 h` de caída al mes) | Porcentaje mensual (%) | Monitoreo continuo `/api/salud` durante ventana de 30 días y cálculo de tiempo operativo efectivo. |
| 6 | Adaptabilidad visual mínima de interfaz web (*Responsive*) | $\ge 320$ sin scroll horizontal | Píxeles (px) de ancho | Inspección con DevTools en viewport `320x568` y auditoría automatizada WCAG 2.1 AA (contraste $\ge 4{,}5:1$). |
| 7 | Tasa de duplicidad de asistencia permitida por sesión y aprendiz | $0$ (máx. 1 registro válido) | Registros duplicados | Prueba de peticiones concurrentes idénticas verificando respuesta HTTP `409 Conflict` y `UNIQUE (id_sesion, id_aprendiz)`. |

---

## Ficha 2 (`FT-SW-02`): Sistema Gestor de Base de Datos Relacional (Software / Servicio)

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-SW-02` |
| **2. Nombre del componente** | Sistema Gestor de Base de Datos Relacional transaccional ACID (perfil **MariaDB 10.4+** o equivalente compatible SQL/InnoDB) |
| **3. Categoría tecnológica** | Software base de persistencia / Servicio de datos |
| **4. Versión / Edición de referencia** | `10.4` LTS o superior con motor transaccional `InnoDB` y juego de caracteres `utf8mb4` |
| **5. Descripción funcional y rol en SAB** | Aloja el esquema normalizado en 3FN `sab_asistencia` (`12` tablas), garantiza atomicidad transaccional en marcaciones concurrentes, aplica llaves foráneas y unicidad, y resguarda la bitácora inmutable de auditoría. |
| **6. Requisitos y casos de uso atendidos** | `RF-SAB-006` a `017`, `029`, `050` a `054`; `RNF-SAB-005`, `006`, `010`, `025`; `CU-02`, `08`, `17`, `18`. |
| **8. Cantidad y unidad de medida** | `1` instancia lógica primaria productiva (+ respaldo externo cifrado diario) dimensionada para **`120` usuarios** en **`2` sedes** (Variante B). |
| **9. Compatibilidad e integraciones** | Protocolo TCP/IP puerto `3306` en red privada interna; conector compatible Python SQLAlchemy / `PyMySQL` (licencia MIT); exportación estándar SQL (`mysqldump`) compatible con entornos Linux y XAMPP de formación. |
| **10. Normas y estándares aplicables** | SQL ANSI/ISO, Ley 1581 de 2012 (integridad, acceso restringido y supresión verificable), ISO/IEC 27001:2022 (controles de respaldo y bitácora). |
| **11. Seguridad, privacidad y continuidad** | Puerto `3306` cerrado a internet (acceso exclusivo desde subred privada de API), usuarios con privilegio mínimo por rol (sin `UPDATE`/`DELETE` sobre `bitacora_auditoria`), respaldos diarios cifrados GPG/AES-256. |
| **12. Garantía, soporte y ciclo de vida** | Soporte comunitario LTS o empresarial por ciclo mínimo de `36` meses; parches trimestrales de seguridad verificados en bitácora de mantenimiento. |
| **13. Supuestos y dependencias** | Almacenamiento SSD dedicado con permisos de lectura/escritura aislados y espacio libre mínimo de 30 % para archivos temporales de respaldo. |
| **14. Exclusiones y neutralidad** | Se especifica soporte completo ACID, `InnoDB`, `utf8mb4` y compatibilidad SQL estándar; puede ejecutarse sobre MariaDB Community o motor relacional equivalente sin modificar el esquema relacional DDL ni requerir licenciamiento privativo por núcleo salvo requerimiento expreso de soporte comercial. |
| **15. Control documental y fuente** | Autor: `@pascuasjhorman-rgb` · Fecha: `2026-12-01` · Fuente: `G2-P2/04-script-creacion-mariadb.sql` y `G2-P2/05-politicas-seguridad.md`. |

### 7. Características Técnicas Medibles — `FT-SW-02`

| # | Parámetro técnico | Valor requerido | Unidad de medida | Método de verificación |
|---|---|---|---|---|
| 1 | Cumplimiento transaccional e integridad referencial | $100\%$ ACID (`InnoDB` con FK activas) | Porcentaje de tablas transaccionales | Ejecución del script DDL verificando `ENGINE=InnoDB`, 12 tablas en 3FN y rechazo de inserciones huérfanas. |
| 2 | Capacidad mínima de conexiones simultáneas en pool | $\ge 150$ conexiones (`30` concurrentes $\times 3$ + reserva) | Conexiones TCP activas | Consulta `SHOW VARIABLES LIKE 'max_connections';` y prueba de concurrencia desde Uvicorn/SQLAlchemy. |
| 3 | Latencia de consultas indexadas simples (p95) | $\le 50$ | Milisegundos (ms) | Medición con `EXPLAIN ANALYZE` y profiling sobre índices B-Tree de `asistencia` y `sesion_formacion`. |
| 4 | Objetivo de Punto de Recuperación (**RPO**) | $\le 24$ | Horas (h) | Verificación de registro cron de `mysqldump --single-transaction` ejecutado cada 24 horas a las 23:00. |
| 5 | Objetivo de Tiempo de Recuperación (**RTO**) | $\le 4$ | Horas (h) | Simulacro trimestral cronometrado de restauración completa de volcado cifrado en instancia de prueba. |
| 6 | Codificación de caracteres soportada | `utf8mb4` (`utf8mb4_unicode_ci`) | Juego de caracteres | Inspección de metadatos `information_schema.SCHEMATA` verificando tildes, `ñ` y emojis sin truncamiento. |
| 7 | Exposición pública directa de puerto `3306` | $0$ (bloqueado en red externa) | Puertos expuestos públicamente | Escaneo externo (`nmap` desde fuera de la LAN/VPC) confirmando puerto `3306` cerrado/filtrado. |

---

## Ficha 3 (`FT-HW-01`): Servidor de Aplicaciones y Persistencia (Infraestructura / Nube)

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-HW-01` |
| **2. Nombre del componente** | Servidor Virtual Privado (VPS / Instancia Cloud Linux 64 bits) para capa API, Proxy Inverso y BD |
| **3. Categoría tecnológica** | Infraestructura / Hardware en nube (o servidor físico local equivalente) |
| **4. Versión / Edición de referencia** | Arquitectura `x86_64` con SO Linux LTS (`Ubuntu Server 22.04 LTS` o distribución empresarial equivalente) |
| **5. Descripción funcional y rol en SAB** | Provee el cómputo, memoria RAM, almacenamiento SSD NVMe y conectividad de red TLS donde operan los contenedores/servicios Nginx, FastAPI/Uvicorn y MariaDB durante los 36 meses del proyecto. |
| **6. Requisitos y casos de uso atendidos** | `RNF-SAB-002`, `RNF-SAB-007`, `RNF-SAB-008`, `RNF-SAB-009`, `RNF-SAB-010`, `RNF-SAB-011`. |
| **8. Cantidad y unidad de medida** | `1` instancia VPS productiva (`4` vCPU / `8` GiB RAM / `160` GB SSD) + `1` volumen Object Storage externo (`250` GB para backups `N4`) dimensionados para **Variante B** (`30` concurrentes, `2` sedes). |
| **9. Compatibilidad e integraciones** | Soporte nativo para Docker Engine / Docker Compose, `systemd-timesyncd` (NTP), Certbot/TLS 1.2+ y firewall `ufw`/`iptables`. |
| **10. Normas y estándares aplicables** | ISO/IEC 27001:2022 (seguridad física/lógica del centro de datos), Tier III o SLA equivalente del proveedor, Ley 1581 de 2012 (transmisión segura y acuerdos de procesamiento). |
| **11. Seguridad, privacidad y continuidad** | Firewall perimetral permitiendo únicamente TCP `443` (HTTPS), `80` (redirección a HTTPS) y SSH `22` restringido por llave pública; volúmenes cifrados en reposo y backups externos automáticos. |
| **12. Garantía, soporte y ciclo de vida** | Acuerdos de nivel de servicio (SLA) de infraestructura acorde con la disponibilidad objetivo de la variante; soporte 24/7 por mesa de ayuda del proveedor durante `36` meses de suscripción. |
| **13. Supuestos y dependencias** | Dirección IPv4 pública estática (o DNS institucional), dominio TLS válido y enlace a internet institucional estable en las sedes. |
| **14. Exclusiones y neutralidad** | No exige un proveedor específico (válido en AWS, DigitalOcean, GCP, Azure, Contabo o servidor local institucional); excluye enlaces dedicados de fibra óptica de última milla del cliente. |
| **15. Control documental y fuente** | Autor: `@pascuasjhorman-rgb` · Fecha: `2026-12-01` · Fuente: `G2-P1/05-vista-despliegue.md`. |

### 7. Características Técnicas Medibles — `FT-HW-01`

| # | Parámetro técnico | Valor requerido | Unidad de medida | Método de verificación |
|---|---|---|---|---|
| 1 | Capacidad de procesamiento (núcleos virtuales) | `4` vCPU dedicados/compartidos equilibrados (`x86_64`) | vCPU (`x86_64`) | Comando `nproc` / `lscpu` en consola Linux y verificación de no saturación (< 70 % CPU con `38` concurrentes). |
| 2 | Memoria RAM dedicada mínima | `8` GiB RAM ECC | GiB de RAM | Comando `free -h` y monitorización de uso sin intercambio (*swap*) bajo carga concurrente. |
| 3 | Almacenamiento primario de estado sólido | `160` GB SSD NVMe (requerido $\ge 65$ GB proyectados a 36 m) | GB SSD NVMe | Comando `df -h` y verificación de lectura/escritura aleatoria SSD del proveedor. |
| 4 | Transferencia mensual / Ancho de banda garantizado | `5` TB/mes de transferencia · enlace $\ge 100$ Mbps | TB/mes y Mbps | Ficha técnica del proveedor cloud y prueba `iperf3` / cálculo de pico (`17,3 Mbps` requeridos). |
| 5 | SLA de disponibilidad de infraestructura del proveedor | $\ge 99{,}99\%$ (supera meta servicio $99{,}5\%$) | Porcentaje mensual (%) | Contrato público SLA del proveedor y verificación mensual de uptime. |
| 6 | Desviación máxima de reloj sincronizado (NTP) | $\le 2{,}0$ | Segundos (s) | Comando `timedatectl status` verificando sincronización activa contra `co.pool.ntp.org`. |

---

## Ficha 4 (`FT-HW-02`): Lector Biométrico / Dispositivo de Verificación en Aula (Hardware / Periférico)

| Campo | Especificación |
|---|---|
| **1. Código de ficha** | `FT-HW-02` |
| **2. Nombre del componente** | Lector Biométrico de Escritorio USB estándar FIDO2 / WebAuthn o Sensor Óptico Compatible para Estación de Aula |
| **3. Categoría tecnológica** | Hardware / Periférico biométrico de verificación local |
| **4. Versión / Edición de referencia** | Interfaz USB 2.0 / USB-C con compatibilidad estándar **W3C WebAuthn Level 2 / FIDO2 CTAP2** o SDK estándar de cotejo sin exportación de imagen cruda |
| **5. Descripción funcional y rol en SAB** | Permite el enrolamiento y la verificación biométrica en los equipos de ambiente donde el aprendiz no utilice biometría propia en su dispositivo móvil, garantizando la captura segura del desafío criptográfico WebAuthn o plantilla protegida. |
| **6. Requisitos y casos de uso atendidos** | `RF-SAB-017`, `RF-SAB-024`, `RF-SAB-025`, `RF-SAB-057`, `RN-014`, `RN-021`; `CU-04`, `CU-06`. |
| **8. Cantidad y unidad de medida** | **`5` unidades físicas** (`2` sedes × `2` estaciones activas por sede + `1` unidad de respaldo operativo — Variante B). |
| **9. Compatibilidad e integraciones** | Compatibilidad *Plug & Play* o estándar HID/CCID en Windows 10/11 y Linux Ubuntu 22.04+, operable desde navegadores Chrome/Edge/Firefox sin exponer plantillas crudas por red. |
| **10. Normas y estándares aplicables** | Ley 1581 de 2012 (art. 5 y 6 datos sensibles), W3C WebAuthn / FIDO2 CTAP2, ISO/IEC 19794-2 (interoperabilidad de minutiae biométrica si aplica lector óptico) y certificaciones eléctricas CE / FCC. |
| **11. Seguridad, privacidad y continuidad** | Almacenamiento/proceso criptográfico en elemento seguro del dispositivo o envío exclusivo de aserción firmada al servidor; nunca transmite ni persiste imagen BMP/PNG cruda de la huella en bitácoras. |
| **12. Garantía, soporte y ciclo de vida** | Garantía comercial mínima de `12` meses por defectos de fabricación con reemplazo físico en caso de falla en ambiente. |
| **13. Supuestos y dependencias** | Equipo de cómputo de aula con puerto USB operativo, navegador moderno actualizado y conectividad hacia BioSENA sobre HTTPS (WebAuthn exige contexto seguro `https://`). |
| **14. Exclusiones y neutralidad** | No se exige ninguna marca específica (como DigitalPersona, SecuGen o Yubico como marca obligatoria única); cualquier lector/llave FIDO2 o óptico compatible con W3C WebAuthn / USB estándar que cumpla las métricas de resolución y tiempo es válido. Excluye estaciones PC de aula existentes. |
| **15. Control documental y fuente** | Autor: `@pascuasjhorman-rgb` · Fecha: `2026-12-01` · Fuente: `SRS-SAB-001` sec. 2.3 y `G2-P1/01-ficha-interpretacion-plataforma.md`. |

### 7. Características Técnicas Medibles — `FT-HW-02`

| # | Parámetro técnico | Valor requerido | Unidad de medida | Método de verificación |
|---|---|---|---|---|
| 1 | Resolución mínima de captura (modo óptico) / Criptografía (FIDO2) | $\ge 500$ DPI (óptico) / ECDSA P-256 (FIDO2) | Puntos por pulgada (DPI) / Algoritmo estándar | Ficha técnica del fabricante y prueba funcional de enrolamiento en navegador Chrome sobre HTTPS. |
| 2 | Tiempo máximo de captura y respuesta de verificación | $\le 1{,}5$ | Segundos (s) | Prueba cronometrada de 10 lecturas consecutivas desde el toque del sensor hasta la respuesta WebAuthn. |
| 3 | Tasa de Falsa Aceptación (FAR) / Falso Rechazo (FRR) | $\text{FAR} \le 0{,}001\%$ / $\text{FRR} \le 1{,}5\%$ | Porcentaje (%) | Especificación técnica oficial del dispositivo y pruebas piloto controladas con muestra de usuarios. |
| 4 | Interfaz física de conexión y alimentación | USB `2.0` o superior (`5 V` DC vía bus) | Estándar USB / Voltios (V) | Inspección física del conector y reconocimiento inmediato en administrador de dispositivos / `lsusb`. |
| 5 | Durabilidad operativa de sensor / ciclos de uso | $\ge 500.000$ | Lecturas / toques certificados | Hoja de especificaciones de durabilidad emitida por el fabricante del componente. |
| 6 | Protección física superficial frente a polvo y humedad de aula | $\ge \text{IP54}$ (superficie lectora) o sellado equivalente | Grado de protección IP | Ficha técnica del dispositivo verificando resistencia a uso intensivo diario en ambiente de formación. |
