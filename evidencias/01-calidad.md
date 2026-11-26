# Registro de hallazgos de calidad de datos

## Tabla de hallazgos

| # | Hallazgo | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
|---|---|---|---|---|---|
| C1 | Posible cliente duplicado | 1, 7 | Unicidad del correo | Área comercial o responsable de los datos del cliente | Verificar si se trata de la misma persona y, de ser así, determinar cuál registro conservar y cómo consolidar la información. |
| C2 | RFC incompleto | 7 | Formato del RFC | Cliente o responsable de validación fiscal | Confirmar el RFC correcto mediante documentación oficial o con el cliente antes de modificarlo. |
| C3 | Correo inválido | 2 | Formato del correo electrónico | Cliente o área comercial | Solicitar y verificar un correo electrónico válido antes de sustituir el dato. |
| C4 | Edad fuera de rango | 2 | Rango válido de edad (18 a 120) | Cliente o responsable de los datos | Verificar la edad real del cliente y corregir el dato con información confirmada. |

---

## Preguntas

### 1. ¿Por qué el DBA no debe corregir por su cuenta el RFC del registro 7?

El DBA no debe corregir el RFC por su cuenta porque su función es administrar, proteger y garantizar la integridad de la base de datos, no determinar la veracidad de los datos fiscales de los clientes.

Un RFC incompleto no permite conocer con certeza cuál es el valor correcto. Si el DBA inventa, modifica o completa el RFC sin una fuente confiable, podría introducir información incorrecta y afectar la integridad de los registros.

La corrección debe ser aprobada por el responsable de los datos o confirmada con el cliente mediante documentación válida. El DBA únicamente debe ejecutar la modificación autorizada y garantizar que quede registrada.

### 2. ¿Qué restricción (`CHECK`, `UNIQUE`) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?

| Hallazgo | Restricción propuesta | ¿Quién debe aprobarla? |
|---|---|---|
| C1: Posible cliente duplicado | `UNIQUE` sobre el correo normalizado, por ejemplo, mediante un índice único sobre `LOWER(correo)`. | Responsable del negocio o propietario de los datos, después de confirmar que el correo debe ser único. |
| C2: RFC incompleto | `CHECK` para validar el formato del RFC mediante una expresión regular. | Responsable fiscal o propietario de los datos. |
| C3: Correo inválido | `CHECK` para validar el formato del correo mediante una expresión regular. | Responsable del negocio o propietario de los datos. |
| C4: Edad fuera de rango | `CHECK (edad >= 18 AND edad <= 120)`. | Responsable del negocio, quien define las reglas de validación aplicables. |

Estas restricciones deben agregarse después de revisar y corregir los registros existentes, ya que PostgreSQL no permitirá aplicar determinadas restricciones si los datos actuales incumplen las reglas.

### 3. Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?

El mecanismo que dejará evidencia del cambio es el sistema de auditoría implementado en el LAB-01 (Parte B), mediante el trigger de auditoría asociado a la tabla `clientes` y la tabla de bitácora `auditoria.bitacora`.

Cuando el DBA ejecute un `UPDATE` sobre un registro, el trigger permitirá registrar información relacionada con la modificación, como la operación realizada, los datos afectados y los valores anteriores y posteriores, de acuerdo con la implementación de la bitácora.

Esto permite mantener trazabilidad de las correcciones, identificar qué cambios se realizaron y consultar posteriormente la evidencia de las modificaciones efectuadas en la base de datos.
