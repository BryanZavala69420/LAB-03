# Retención y conservación de registros de auditoría

## Tabla de conservación

| Registro | Ubicación actual | Riesgo de pérdida observado | Sensibilidad | Periodo propuesto | Justificación | Dónde se conserva | Quién puede leerlo | Acción al vencer |
|---|---|---|---|---|---|---|---|---|
| Accesos de PostgreSQL | Archivo del colector (`pg_current_logfile()`) | Rotación del archivo; reinstalación o recreación del servidor | Alta | 6 meses | Permite investigar accesos exitosos, fallidos y posibles incidentes de autenticación. | Servidor central de registros y copia de respaldo cifrada | DBA y personal de seguridad autorizado | Eliminación segura tras verificar que no exista una investigación pendiente. |
| Cambios de privilegios y estructura | Archivo del colector | Rotación, eliminación o modificación del archivo; pérdida del servidor | Muy alta | 12 meses | Permite investigar cambios de permisos, roles, estructuras y posibles acciones administrativas no autorizadas. | Repositorio central de auditoría, con exportación protegida y respaldo | DBA y auditoría o seguridad autorizada | Eliminación segura después de validar la retención y que no existan investigaciones pendientes. |
| Modificaciones de datos (`log_statement = 'mod'`) | Archivo del colector | Rotación o pérdida del archivo; reinstalación del servidor | Alta | 6 meses | Permite investigar operaciones de modificación de datos y reconstruir parte de la actividad operativa. | Repositorio central de registros y copia de respaldo cifrada | DBA y auditoría autorizada | Eliminación segura tras cumplir el periodo y verificar que no exista necesidad de conservación adicional. |
| `auditoria.cambios_clientes` | Tabla en `comercial` | Fallo del servidor, eliminación accidental, alteración de registros o pérdida de respaldos | Alta. Contiene datos personales | 12 meses | Mantiene trazabilidad de cambios sobre clientes y permite revisar valores anteriores y posteriores, según la implementación de auditoría. | Base de datos y exportaciones protegidas en almacenamiento externo | Auditoría, seguridad y DBA autorizado | Archivado o eliminación controlada, previa revisión de obligaciones y casos pendientes. |
| Bitácora de `mongod` | `systemLog.path` o salida estándar; `getLog` solo en memoria | Rotación, reinicio, eliminación del archivo o pérdida de la memoria del servidor | Alta | 6 meses | Permite revisar conexiones, autenticaciones, eventos del servidor y actividad administrativa disponible en los logs. | Archivo del servidor y repositorio central de registros con respaldo | DBA y seguridad autorizada | Eliminación segura de archivos y copias que hayan cumplido la retención. |
| `system.profile` | Colección limitada de 1 MB | Se sobrescribe sola | Alta. Puede incluir consultas, filtros y datos sensibles | 30 días | Facilita el diagnóstico de consultas y operaciones lentas, pero no debe conservarse indefinidamente debido a su contenido y naturaleza operativa. | Exportación controlada a almacenamiento protegido cuando sea necesaria | DBA autorizado | Eliminación de registros y exportaciones vencidas; desactivar o reducir el perfilado según necesidad. |
| Instantáneas de privilegios (MongoDB) | `auditoria.instantaneas_privilegios` | Eliminación accidental, alteración de la colección o pérdida de respaldos | Muy alta | 12 meses | Permite comparar privilegios en distintos momentos, identificar cambios y mantener evidencia del estado de las autorizaciones. | Colección de auditoría y exportación externa protegida | DBA y auditoría o seguridad autorizada | Archivado o eliminación controlada después de revisar investigaciones y necesidades de auditoría. |

---

## Preguntas

### 1. ¿Por qué la bitácora de cambios de privilegios merece más tiempo de conservación que la de consultas rutinarias?

La bitácora de cambios de privilegios merece un mayor periodo de conservación porque registra modificaciones relacionadas con permisos, roles y accesos, las cuales pueden representar un riesgo importante para la seguridad de la base de datos.

Un cambio de privilegios puede permitir que un usuario acceda a información confidencial, modifique registros, elimine datos o realice acciones administrativas que anteriormente no estaban autorizadas. Estos cambios también pueden ser relevantes en investigaciones de incidentes que se detecten meses después.

En comparación, las consultas rutinarias generalmente tienen un propósito operativo o de diagnóstico y pueden contener información sensible innecesaria, por lo que su conservación debe limitarse al tiempo que realmente se requiera.

Por ello, se propone conservar las bitácoras de cambios de privilegios durante 12 meses y las consultas rutinarias durante un periodo más limitado, aplicando el principio de retención mínima necesaria.

### 2. ¿Qué control de integridad aplicarás a las bitácoras exportadas?

Aplicaría un control de integridad mediante la generación de hashes criptográficos, como SHA-256, para cada archivo de bitácora exportado.

Al realizar la exportación, se calcularía el hash del archivo y se conservaría junto con la fecha de exportación, el responsable, el origen del archivo y el nombre del archivo. Posteriormente, al verificar o consultar la evidencia, se volvería a calcular el hash y se compararía con el original para detectar posibles alteraciones.

Además, los archivos exportados se conservarían en un repositorio con acceso restringido, respaldos y, de ser posible, almacenamiento inmutable o de solo lectura.

Esto permite detectar modificaciones posteriores y fortalecer la confiabilidad de las evidencias de auditoría.

### 3. ¿Qué diferencia hay entre conservar una bitácora y respaldar una base de datos?

Conservar una bitácora consiste en mantener registros de eventos y actividades realizadas en el sistema, como accesos, modificaciones, cambios de privilegios, errores y operaciones administrativas. Su finalidad principal es proporcionar trazabilidad, permitir investigaciones y comprobar qué acciones ocurrieron.

Respaldar una base de datos consiste en crear copias de los datos, estructuras y otros elementos necesarios para recuperar la base de datos ante fallos, corrupción, eliminación accidental o pérdida del servidor.

Aunque ambos mecanismos son importantes para la seguridad, no cumplen la misma función. Una bitácora permite investigar y analizar eventos, mientras que un respaldo permite recuperar información y restablecer el servicio.

Por lo tanto, deben implementarse de manera complementaria, ya que conservar bitácoras no sustituye los respaldos y tener respaldos no garantiza la existencia de evidencias de auditoría.
