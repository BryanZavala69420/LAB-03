# 8. Actividad 2 — Propietarios, custodios y usuarios

## Matriz de gobierno de datos

| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos |
|---|---|---|---|---|
| `comercial.public.clientes` (PostgreSQL) | Responsable del área comercial | DBA | Aplicación de ventas y personal autorizado de ventas | Responsable comercial |
| `auditoria.cambios_clientes` (PostgreSQL) | Responsable de seguridad o auditoría | DBA | Auditor, responsable de seguridad y personal autorizado para revisión | Responsable de seguridad o auditoría |
| Bitácora de PostgreSQL | Responsable de seguridad o auditoría | DBA / administrador del servidor | Auditoría, seguridad y administradores autorizados bajo necesidad operativa | Responsable de seguridad |
| `comercial.clientes` (MongoDB) | Responsable del área comercial | DBA | Aplicación de ventas y personal autorizado de ventas | Responsable comercial |
| `comercial.system.profile` (MongoDB) | Responsable de seguridad o auditoría | DBA | DBA y personal autorizado para análisis y diagnóstico | Responsable de seguridad o administración autorizada |

---

## Preguntas

### 1. ¿Por qué el propietario de `auditoria.cambios_clientes` no debería ser el mismo que opera `clientes`?

El propietario de `auditoria.cambios_clientes` no debería ser el mismo que opera la tabla `clientes` porque se debe mantener una separación de responsabilidades entre quienes modifican los datos operativos y quienes supervisan o revisan las modificaciones.



Separar estas responsabilidades permite reducir el riesgo de manipulación de evidencias, facilita las revisiones independientes y fortalece la rendición de cuentas.

### 2. ¿Quién debería poder leer las bitácoras y la vista `dba.bitacora`? Relaciónalo con lo observado en el LAB-01 (secretos en la bitácora).

Las bitácoras y la vista `dba.bitacora` deberían ser accesibles únicamente para el DBA cuando sea necesario realizar tareas de administración, así como para auditores y responsables de seguridad autorizados que requieran revisar los registros.

En el LAB-01 se observó que las bitácoras pueden contener información sensible, por lo que permitir el acceso indiscriminado puede exponer datos que no deberían estar disponibles para todos los usuarios.

Por esta razón, se debe aplicar el principio de mínimo privilegio, limitando el acceso a las bitácoras, protegiendo su contenido y evitando que usuarios de la aplicación o personas sin autorización puedan consultarlas.

### 3. ¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada? Relaciónalo con el problema inicial de la unidad.

Cuando un dato no tiene un propietario asignado, no existe una persona o área claramente responsable de definir su calidad, validar su contenido, autorizar correcciones o establecer las reglas de uso.

Esto provoca que los errores puedan permanecer sin corregirse, que las modificaciones se realicen sin autorización clara y que no exista una rendición de cuentas adecuada.

Relacionado con el problema inicial de la unidad, la ausencia de responsables dificulta garantizar la calidad, seguridad e integridad de los datos. Por ello, el gobierno de datos requiere asignar propietarios, custodios y usuarios autorizados, estableciendo claramente las responsabilidades de cada uno.
