# Diccionario de datos y clasificación

## Tabla de clasificación

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
|---|---|---|---|---|---|
| `rfc` | Dato personal | Facturación | Vista enmascarada para soporte (U2) | Sí, LAB-01 Parte B | Formato RFC |
| `correo` | Dato personal | Contacto y notificaciones al cliente | Acceso restringido a usuarios autorizados | No confirmado con la evidencia disponible | Formato válido y unicidad |
| `telefono` | Dato personal | Contacto con el cliente | Acceso restringido a usuarios autorizados | No confirmado con la evidencia disponible | Formato y longitud válida |
| `nombre` | Dato personal identificador directo | Identificación del cliente | Acceso restringido a usuarios autorizados | No confirmado con la evidencia disponible | No vacío y longitud máxima de 120 caracteres |
| `edad` | Dato personal | Analítica agregada | Uso preferente en datos agregados | No confirmado con la evidencia disponible | Rango entre 18 y 120 |
| `ciudad` | Dato geográfico personal | Ubicación general del cliente | Acceso restringido según necesidad | No confirmado con la evidencia disponible | Longitud máxima de 80 caracteres |
| `codigo_postal` | Dato geográfico personal | Ubicación y segmentación geográfica | Acceso restringido según necesidad | No confirmado con la evidencia disponible | Formato y longitud válida |
| `fecha_alta` | Dato asociado al cliente | Registro y seguimiento de clientes | Acceso restringido según necesidad | No confirmado con la evidencia disponible | Fecha válida |
| `id` | Identificador interno | Identificación única del registro | Identificador generado por el sistema | No confirmado con la evidencia disponible | Unicidad y no nulo |

---

## Preguntas

### 1. ¿Qué ventaja tiene guardar el significado en `COMMENT` en lugar de solo en un documento aparte?

Guardar el significado de las columnas mediante `COMMENT` en PostgreSQL permite que la documentación permanezca directamente asociada a los objetos de la base de datos. Esto facilita que los administradores y desarrolladores consulten la finalidad, el significado y la clasificación de los datos sin depender exclusivamente de documentos externos.

Además, los comentarios pueden consultarse mediante herramientas del propio motor, lo que facilita el mantenimiento del diccionario de datos y reduce el riesgo de que la documentación se desactualice o se pierda.

### 2. ¿Quedaron registrados los `COMMENT` en la bitácora? ¿Con qué nivel de `log_statement`?

Los comandos `COMMENT ON` son comandos de tipo DDL (Data Definition Language), porque modifican metadatos de los objetos de la base de datos.

Con PostgreSQL, si `log_statement` está configurado en `ddl`, los comandos DDL como `COMMENT ON` pueden registrarse en los logs del servidor. Si se utiliza `all`, se registran todas las sentencias ejecutadas, incluyendo estos comandos.

Sin embargo, con la información proporcionada no se puede confirmar que los `COMMENT` hayan quedado registrados en la bitácora, ya que no se presentó evidencia del registro de los comandos ni del valor configurado de `log_statement`.

### 3. ¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?

La información que debe mantenerse fuera del motor, o en un repositorio documental protegido, incluye documentación organizacional, políticas de clasificación, responsables de los datos, autorizaciones, procedimientos de corrección, criterios de negocio y detalles de controles que no necesariamente corresponden a comentarios de columnas.

También deben evitarse comentarios que contengan secretos, contraseñas, tokens, información confidencial innecesaria o datos personales adicionales.

Esto se debe a que los `COMMENT` están destinados a documentar los objetos de la base de datos y no deben convertirse en un mecanismo para almacenar información sensible. La documentación externa permite mantener políticas, procedimientos y responsabilidades con mayor detalle, control de versiones y gestión de accesos.
