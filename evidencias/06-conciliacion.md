# Conciliación de cambios — LAB-01

## Tabla de conciliación

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
|---|---|---|---|---|---|
| No disponible en la evidencia proporcionada | `postgres` | `ALTER TABLE clientes ADD COLUMN canal_alta ...` | CAM-2026-014 | Sí | — |
| No disponible en la evidencia proporcionada | `postgres` | `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes` | No identificado | No acreditado | Desactivación del mecanismo de auditoría sin folio de autorización identificado. |
| No disponible en la evidencia proporcionada | No confirmado | `GRANT UPDATE ON clientes TO app_ventas` | No identificado | No acreditado | No se dispone de evidencia suficiente de su autorización ni de la línea exacta de bitácora. |
| No disponible en la evidencia proporcionada | `postgres` | `UPDATE clientes SET rfc = 'GAMA780912GHI' WHERE id = 3` | No identificado | No acreditado | Modificación del RFC realizada con el disparador de auditoría desactivado; el cambio no quedó reflejado en la tabla de auditoría. |
| No disponible en la evidencia proporcionada | `postgres` | `ALTER TABLE clientes ENABLE TRIGGER trg_auditoria_clientes` | No identificado | No acreditado | Reactivación del disparador; no se identifica folio de autorización de la intervención completa. |

<text color="secondary" weight="medium">Nota: Los momentos exactos no se completan porque no se dispone de las líneas originales con timestamps. Las sentencias y acciones de la Actividad 14 se basan en la evidencia previamente compartida; el `GRANT UPDATE` no cuenta aquí con una línea de bitácora verificable.</text>

---

## Preguntas

### 1. ¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?

Los cambios para los cuales no se identifica un folio de autorización son:

- `ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes`.
- `GRANT UPDATE ON clientes TO app_ventas`, cuya ejecución y autorización no se acreditan con la línea de bitácora disponible.
- `UPDATE clientes SET rfc = 'GAMA780912GHI' WHERE id = 3`.
- `ALTER TABLE clientes ENABLE TRIGGER trg_auditoria_clientes`.

La clasificación debe considerar el contexto y el propósito de cada acción:

| Cambio | Clasificación | Justificación |
|---|---|---|
| Desactivar el disparador de auditoría | Hallazgo de seguridad, dentro del ejercicio de laboratorio | Permitió realizar una modificación que no quedó registrada en la tabla de auditoría. |
| Otorgar `UPDATE` a `app_ventas` | Cambio de privilegios que requiere validación | Debe verificarse si el permiso fue solicitado, aprobado y si responde a la necesidad de la aplicación. |
| Modificar el RFC con el disparador desactivado | Hallazgo de integridad y trazabilidad | La modificación no quedó registrada en la tabla `auditoria.cambios_clientes`. |
| Reactivar el disparador | Preparación o cierre de la prueba, pero requiere trazabilidad | Restaurar el mecanismo de auditoría es necesario para recuperar el control, aunque la intervención completa debe documentarse. |

No todos los cambios sin folio son automáticamente incidentes. Algunos pueden formar parte de una preparación de laboratorio, pero deben documentarse. Sin embargo, la desactivación del disparador y la modificación de datos sin trazabilidad constituyen hallazgos que deben analizarse y documentarse.

### 2. La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea 163 de la 169?

La desactivación del disparador es un hallazgo de gravedad alta porque compromete la trazabilidad de las modificaciones efectuadas sobre la tabla `clientes`. Durante el ejercicio se desactivó el disparador, se modificó el RFC del registro y posteriormente se reactivó el disparador. La modificación no quedó reflejada en la tabla de auditoría, cuyo conteo permaneció en tres registros.

Esto demuestra que la auditoría implementada mediante el disparador no es suficiente para protegerse contra intervenciones administrativas que pueden deshabilitar el propio mecanismo de registro.

Respecto a la diferencia entre las líneas 163 y 169, no tengo el contenido original de esas dos líneas exactas para afirmar qué muestran. La evidencia anteriormente compartida de la Actividad 14 sí distingue dos situaciones:

- **Intento de `app_ventas`:** la aplicación intentó desactivar el disparador, pero recibió un error de permisos.
- **Intervención de `postgres`:** el usuario administrativo sí ejecutó la desactivación, la modificación del RFC y la reactivación del disparador.

Si las líneas 163 y 169 corresponden a esas dos acciones, la diferencia es que una documenta un intento de operación rechazado por los permisos de la aplicación, mientras que la otra documenta una ejecución administrativa que sí pudo alterar el mecanismo de auditoría. Para asignar con certeza cada número de línea se necesita revisar el archivo original.

### 3. ¿Qué limitación tiene esta conciliación si `log_statement` estuvo en `none` durante algún periodo?

Si `log_statement` estuvo configurado en `none` durante algún periodo, la conciliación tiene una limitación importante: no todas las sentencias ejecutadas durante ese intervalo necesariamente quedaron registradas en la bitácora de PostgreSQL.

Esto significa que no se puede garantizar que la conciliación represente la totalidad de los cambios realizados. Pueden existir modificaciones, otorgamientos o revocaciones de privilegios y otras operaciones que no estén disponibles en la evidencia.

Por lo tanto, la conciliación depende de la cobertura de registro existente durante el periodo analizado. Si hubo un intervalo sin registro de sentencias, debe documentarse como una limitación y no interpretarse la ausencia de evidencia como prueba de que no ocurrieron cambios.

### 4. ¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?

La conciliación debería realizarla una persona distinta del DBA que ejecutó los cambios, preferentemente un auditor, responsable de seguridad o supervisor autorizado.

Esto permite mantener la separación de responsabilidades y reducir el riesgo de que quien ejecutó las modificaciones sea también quien valide su autorización y cumplimiento. Una revisión independiente facilita detectar cambios sin folio, modificaciones no autorizadas y posibles inconsistencias en la evidencia.

El DBA debe proporcionar los registros, las solicitudes y la información técnica necesaria, pero la validación final debe corresponder a un responsable independiente.

