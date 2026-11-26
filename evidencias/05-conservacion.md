# Conservación y retención de registros de auditoría

Con base en lo observado en los LAB-01 y LAB-02, se propone una estrategia de conservación de registros que considere la trazabilidad, la integridad, la confidencialidad, los riesgos de pérdida y la necesidad de limitar la conservación de datos personales. Se toma como referencia el enfoque de planeación de gestión de bitácoras de NIST SP 800-92 (REF-U3-03).

## Tabla de conservación de registros

| Registro | Ubicación actual | Riesgo de pérdida observado | Sensibilidad | Periodo propuesto | Justificación | Dónde se conserva | Quién puede leerlo | Acción al vencer |
|---|---|---|---|---|---|---|---|---|
| Accesos de PostgreSQL | Archivo del colector (`pg_current_logfile()`) | Rotación del archivo; reinstalación o recreación del servidor | Alta | 6 meses, sujeto a revisión | Permite investigar accesos exitosos, fallidos y posibles incidentes de autenticación. | Repositorio central de bitácoras y respaldo cifrado | DBA y personal de seguridad autorizado | Eliminación segura, verificando que no existan investigaciones pendientes. |
| Cambios de privilegios y estructura | Archivo del colector | Rotación, eliminación o pérdida del archivo; falla del servidor | Alta | 12 meses, sujeto a revisión | Permite investigar cambios en roles, permisos y estructuras que podrían comprometer la seguridad. | Repositorio central de auditoría con almacenamiento protegido e inmutable cuando sea posible | DBA y auditoría o seguridad autorizada | Eliminación segura o archivado controlado, previa revisión de investigaciones y obligaciones aplicables. |
| Modificaciones de datos (`log_statement = 'mod'`) | Archivo del colector | Rotación o pérdida del archivo; reinstalación del servidor | Alta | 6 meses, sujeto a revisión | Permite investigar operaciones de modificación y posibles alteraciones no autorizadas. | Repositorio central de registros y respaldo cifrado | DBA y auditoría autorizada | Eliminación segura una vez cumplido el periodo y revisadas las necesidades de conservación. |
| `auditoria.cambios_clientes` | Tabla en `comercial` | Fallo del servidor, eliminación accidental, alteración o pérdida de respaldos | Alta. Contiene datos personales y valores asociados a cambios de clientes. | 12 meses, sujeto a revisión y política de privacidad | Proporciona trazabilidad de modificaciones sobre clientes, incluyendo valores anteriores y posteriores según la implementación. | Base de datos y exportaciones cifradas en repositorio protegido | Auditoría, seguridad y DBA autorizado | Anonimización o eliminación controlada de datos personales, conservando únicamente lo estrictamente necesario si existe justificación válida. |
| Bitácora de `mongod` | `systemLog.path` o salida estándar; `getLog` solo en memoria | Rotación, reinicio, eliminación del archivo o pérdida de información en memoria | Alta | 6 meses, sujeto a revisión | Permite revisar conexiones, autenticaciones, eventos del servidor y actividad administrativa registrada. | Archivos del servidor y repositorio central con respaldo | DBA y seguridad autorizada | Eliminación segura de archivos y copias vencidas, verificando que no existan investigaciones pendientes. |
| `system.profile` | Colección limitada de 1 MB | Se sobrescribe sola | Alta. Puede contener consultas, filtros, valores y datos personales | 30 días | Facilita el diagnóstico de consultas y operaciones, pero puede exponer información sensible y su almacenamiento es limitado. | Colección local y exportación controlada únicamente cuando sea necesaria | DBA autorizado | Eliminación de registros y exportaciones vencidas; desactivar o reducir el perfilado según necesidad. |
| Instantáneas de privilegios (MongoDB) | `auditoria.instantaneas_privilegios` | Eliminación accidental, alteración de registros o pérdida del servidor y respaldos | Alta | 12 meses, sujeto a revisión | Permite comparar los privilegios de usuarios y roles en diferentes momentos, identificando modificaciones de autorizaciones. | Colección de auditoría y exportación externa protegida | DBA y auditoría o seguridad autorizada | Archivado o eliminación controlada tras revisar investigaciones y necesidades de auditoría. |

<text color="secondary" weight="medium">Los periodos propuestos son criterios operativos para el laboratorio, no plazos legales. Si una obligación normativa, contractual o fiscal exige otro periodo, deberá confirmarse con el área jurídica.</text>

## Consideración sobre la eliminación de datos personales

En el LAB-01, Actividad 13, se observó el conflicto entre conservar evidencia de auditoría y cumplir con las políticas de eliminación de datos personales.

Las bitácoras pueden contener información identificable, como nombres, correos, RFC, teléfonos o valores anteriores de los registros. Por ello, conservar indiscriminadamente todos los datos de auditoría puede prolongar innecesariamente el almacenamiento de información personal.

Se propone:

- Aplicar periodos de conservación definidos y revisarlos periódicamente.
- Limitar el acceso a bitácoras mediante el principio de mínimo privilegio.
- Evitar registrar datos personales innecesarios en los logs.
- Cuando sea posible, utilizar identificadores internos en lugar de datos personales directos.
- Evaluar la anonimización o eliminación de datos personales cuando venza su periodo de conservación.
- Si existe una obligación de conservar evidencia, revisar con el área jurídica qué datos deben mantenerse y durante cuánto tiempo.
- Eliminar de manera segura las exportaciones y copias que también hayan cumplido su periodo de conservación.

---

## Preguntas

### 1. ¿Por qué la bitácora de cambios de privilegios merece más tiempo de conservación que la de consultas rutinarias?

La bitácora de cambios de privilegios merece un periodo de conservación mayor porque registra modificaciones relacionadas con los permisos, roles y autorizaciones de los usuarios, las cuales pueden representar riesgos importantes para la seguridad de la base de datos.

Un cambio de privilegios podría permitir que un usuario acceda a información confidencial, modifique registros, elimine datos o realice acciones administrativas que anteriormente no estaban autorizadas. Estos cambios pueden ser relevantes para investigaciones de incidentes que se detecten meses después de haber ocurrido.

En comparación, las consultas rutinarias generalmente tienen un propósito operativo o de diagnóstico y pueden contener información sensible que no es necesario conservar indefinidamente.

Por ello, se propone conservar los cambios de privilegios durante un periodo mayor que las consultas rutinarias, aplicando criterios de riesgo, trazabilidad y minimización de datos personales.

### 2. ¿Qué control de integridad aplicarás a las bitácoras exportadas?

Aplicaría un control de integridad mediante hashes criptográficos SHA-256 para cada archivo de bitácora exportado.

Al realizar la exportación, calcularía el hash del archivo y lo almacenaría junto con la fecha de exportación, el responsable, el origen del registro y el nombre del archivo. Posteriormente, al consultar o verificar la evidencia, calcularía nuevamente el hash y lo compararía con el original para detectar posibles alteraciones.

También conservaría los archivos en un repositorio con acceso restringido, respaldos y, cuando sea posible, almacenamiento inmutable o de solo lectura.

Este mecanismo permite detectar modificaciones posteriores y fortalecer la confiabilidad de las evidencias de auditoría, aunque el hash por sí solo no impide que alguien altere el archivo y su hash si ambos están bajo su control; por ello, también es importante proteger el manifiesto de hashes.

### 3. ¿Qué diferencia hay entre conservar una bitácora y respaldar una base de datos?

Conservar una bitácora consiste en mantener registros de eventos y actividades realizados en un sistema, como accesos, modificaciones, cambios de privilegios, errores y operaciones administrativas. Su finalidad es proporcionar trazabilidad, permitir investigaciones y comprobar qué acciones ocurrieron.

Respaldar una base de datos consiste en crear copias de los datos, estructuras y otros elementos necesarios para recuperar la base de datos ante fallos, corrupción, eliminación accidental o pérdida del servidor.

Aunque ambos mecanismos son importantes para la seguridad, no cumplen la misma función. La bitácora permite investigar y analizar eventos, mientras que el respaldo permite recuperar información y restablecer el servicio.

Por lo tanto, deben implementarse de manera complementaria, ya que conservar bitácoras no sustituye los respaldos y tener respaldos no garantiza la existencia de evidencias de auditoría.
