# Expediente de auditoría interna — Base comercial

**Proyecto:** Auditoría, gobierno y conservación de datos  
**Base de datos:** `comercial`  
**Sistemas revisados:** PostgreSQL (LAB-01) y MongoDB (LAB-02)  
**Periodo de revisión:** Noviembre de 2026  
**Responsable del expediente:** [Nombre del responsable]  
**Fecha de elaboración:** 26 de noviembre de 2026  
**Clasificación del expediente:** Confidencial  

---

## 1. Alcance

El presente expediente documenta la revisión de los mecanismos de auditoría, control de acceso, gobierno, conservación y conciliación de cambios sobre la base de datos comercial, mediante los ejercicios de laboratorio LAB-01 (PostgreSQL) y LAB-02 (MongoDB).

El propósito de la auditoría es verificar los mecanismos de trazabilidad implementados, identificar riesgos relacionados con la modificación y consulta de datos, evaluar la conservación de evidencias y establecer recomendaciones para mejorar el control sobre la información de clientes.

### Sistemas revisados

| Sistema | Motor | Base de datos | Despliegue | Alcance |
|---|---|---|---|---|
| LAB-01 | PostgreSQL | `comercial` | Servidor local de laboratorio en Fedora | Auditoría mediante triggers, registros del servidor, privilegios y conciliación. |
| LAB-02 | MongoDB Community | `comercial` | Servidor local de laboratorio en Fedora | Revisión de registros del servidor, autenticación, profiler y privilegios. |

### Periodo revisado

Se revisaron las actividades, configuraciones, evidencias y operaciones realizadas durante las prácticas de auditoría y gobierno de datos correspondientes a noviembre de 2026.

### Objetivos

- Identificar los mecanismos de auditoría disponibles en ambos motores.
- Verificar la trazabilidad de modificaciones sobre la información de clientes.
- Evaluar los controles de acceso y privilegios.
- Identificar cambios no autorizados o que no cuentan con evidencia suficiente de autorización.
- Documentar las políticas de gobierno, conservación y gestión de cambios.
- Establecer los riesgos y las limitaciones de los mecanismos implementados.

---

## 2. Configuración de auditoría (A3)

Se revisaron los mecanismos de registro y trazabilidad utilizados en LAB-01 y LAB-02.

### 2.1 LAB-01 — PostgreSQL

PostgreSQL dispone de mecanismos de registro del servidor y mecanismos adicionales de auditoría mediante objetos de base de datos, como triggers.

Durante el laboratorio se implementó un mecanismo de auditoría sobre la tabla `public.clientes`, mediante un trigger que registra las modificaciones en la tabla `auditoria.cambios_clientes`.

| Mecanismo | Función | Evidencia |
|---|---|---|
| Trigger de auditoría | Registra cambios realizados sobre los clientes. | `E3-disparadores.txt` |
| Tabla de auditoría | Conserva los eventos registrados por el trigger. | `E4-muestra-auditoria.txt` |
| Registro del servidor | Permite identificar eventos de conexión y operaciones registradas por PostgreSQL. | `E5-bitacora-postgresql.log` |
| Configuración del registro | Permite conocer parámetros de registro del servidor. | `E1-configuracion-registro.txt` |

El trigger de auditoría permite conservar información relacionada con modificaciones sobre los registros de clientes. Sin embargo, su funcionamiento depende de que el trigger permanezca habilitado y de que las operaciones se ejecuten bajo condiciones en las que el mecanismo pueda registrar el evento.

**Evidencias:**

- `evidencias/E1-configuracion-registro.txt`
- `evidencias/E3-disparadores.txt`
- `evidencias/E4-muestra-auditoria.txt`
- `evidencias/E5-bitacora-postgresql.log`

### 2.2 LAB-02 — MongoDB Community

En MongoDB Community se utilizaron los registros del servidor y el profiler como mecanismos de observación de las operaciones.

| Mecanismo | Función | Evidencia |
|---|---|---|
| Registro del servidor `mongod` | Registra eventos de conexión, autenticación y otros eventos disponibles en el log. | Evidencias de log de MongoDB. |
| Profiler | Registra operaciones de base de datos de acuerdo con el nivel configurado. | Evidencias de `system.profile`. |
| Instantáneas de privilegios | Permiten conservar una referencia de usuarios y roles en un momento determinado. | `auditoria.instantaneas_privilegios`. |
| Autenticación | Permite verificar los eventos de autenticación registrados por el servidor. | Evidencias de log. |

En el laboratorio se verificó el uso del profiler mediante `db.setProfilingLevel(2)`, que permite registrar operaciones de la base de datos en el perfilador.

El profiler no constituye un sistema completo de auditoría de seguridad. Su finalidad es registrar información de operaciones y rendimiento, y no reemplaza un sistema de auditoría de seguridad dedicado.

La edición Community utilizada en el laboratorio no dispone del sistema de auditoría nativa de MongoDB Enterprise.

**Evidencias:**

- Evidencias de configuración del profiler.
- Evidencias de consultas a `system.profile`.
- Evidencias de autenticación de `app_ventas`.
- Evidencias de instantáneas de privilegios.
- Evidencias de registros del servidor MongoDB.

---

## 3. Bitácora interpretada (A3, A5)

Se analizaron eventos relacionados con autenticación, modificaciones sobre datos, controles de auditoría y operaciones de administración.

Cada evento debe interpretarse considerando la fuente de registro, el contexto, el actor identificado y las limitaciones del mecanismo que lo generó.

### 3.1 Evento 1 — Modificación del RFC de María García

| Campo | Descripción |
|---|---|
| Evento | Modificación del RFC de María García. |
| Usuario | [Usuario registrado en la evidencia.] |
| Fecha y hora | [Fecha y hora de la evidencia.] |
| Desde dónde | [IP, conexión o aplicación, si está disponible.] |
| Qué ocurrió | Se identificó una modificación del RFC correspondiente a María García. |
| Tipo de evento | Modificación de información personal y fiscal. |
| Fuente | LAB-01, Actividad 17 y evidencia de conciliación. |
| Evidencia | [Archivo y línea de la bitácora o registro de auditoría.] |
| Resultado de revisión | [Autorizado, no autorizado o autorización no comprobada.] |

La modificación del RFC representa un evento relevante debido a que este dato puede utilizarse en procesos fiscales, de identificación y facturación.

La revisión debe determinar quién realizó el cambio, cuál era el valor anterior, cuál fue el valor nuevo y si la modificación contaba con autorización del responsable del dato.

Si no existe evidencia de autorización, el cambio debe clasificarse como un cambio no autorizado comprobado o como un cambio cuya autorización no pudo comprobarse, según los registros disponibles.

No debe considerarse autorizado únicamente porque el usuario tuviera permisos de actualización sobre la tabla.

### 3.2 Evento 2 — Deshabilitación del trigger de auditoría

| Campo | Descripción |
|---|---|
| Evento | Deshabilitación del trigger de auditoría. |
| Usuario | [Usuario que ejecutó la operación, si se encuentra registrado.] |
| Fecha y hora | [Fecha y hora de la evidencia.] |
| Desde dónde | [Terminal, conexión, IP o aplicación, si está disponible.] |
| Qué ocurrió | Se deshabilitó temporalmente el trigger de auditoría de clientes. |
| Tipo de evento | Cambio de configuración de control y posible evasión de auditoría. |
| Fuente | LAB-01, Actividad 14. |
| Evidencia | [Archivo de registro y línea.] |
| Resultado de revisión | Se verificó que el trigger estuvo deshabilitado durante una operación de modificación. |

Durante la Actividad 14 se realizó una modificación de información mientras el trigger de auditoría estaba deshabilitado. Posteriormente, el trigger fue habilitado nuevamente.

La evidencia del ejercicio mostró que el mecanismo de auditoría no registró la modificación ejecutada durante el periodo en que el trigger permaneció deshabilitado.

Este comportamiento demuestra que la auditoría mediante triggers puede ser vulnerable ante acciones administrativas que alteren su funcionamiento.

El evento debe considerarse relevante para la seguridad porque la deshabilitación temporal de un mecanismo de trazabilidad puede impedir que se reconstruyan determinadas operaciones.

La evidencia de la actividad debe distinguir entre la ejecución controlada del ejercicio y un incidente real de producción. La ejecución en laboratorio no demuestra por sí sola que se haya producido un incidente en un sistema productivo.

### 3.3 Evento 3 — Autenticación de `app_ventas` en MongoDB

| Campo | Descripción |
|---|---|
| Evento | Autenticación exitosa de la cuenta de aplicación. |
| Usuario | `app_ventas`. |
| Fecha y hora | 16 de noviembre de 2026, 15:27:14.223 (según la evidencia disponible). |
| Desde dónde | `127.0.0.1:44872`. |
| Aplicación | `app-ventas-web`. |
| Qué ocurrió | El servidor registró una autenticación exitosa. |
| Tipo de evento | Autenticación. |
| Fuente | LAB-02, registro del servidor MongoDB. |
| Evidencia | Registro con `msg: Successfully authenticated`, `ctx: conn34`, `result: 0`. |
| Resultado | Autenticación exitosa. |

El registro confirma que la cuenta `app_ventas` se autenticó correctamente en MongoDB mediante la conexión identificada en la evidencia.

La autenticación exitosa demuestra que las credenciales fueron aceptadas por el servidor, pero no demuestra que todas las operaciones realizadas posteriormente por la aplicación fueran autorizadas desde el punto de vista del negocio.

### 3.4 Evento 4 — Cambio del nivel del profiler en MongoDB

| Campo | Descripción |
|---|---|
| Evento | Cambio del nivel de profiling. |
| Usuario | [Usuario registrado, si está disponible.] |
| Fecha y hora | 16 de noviembre de 2026, 15:02:01.333 (según la evidencia disponible). |
| Desde dónde | [Conexión, IP o aplicación, si está disponible.] |
| Qué ocurrió | El nivel del profiler cambió de 0 a 2. |
| Tipo de evento | Cambio de configuración y monitoreo. |
| Fuente | LAB-02, registro del servidor MongoDB. |
| Evidencia | Registro `Profiler settings changed`. |
| Resultado | El profiler quedó configurado en nivel 2. |

El cambio de nivel 0 a nivel 2 habilita el registro de operaciones en el profiler de acuerdo con la configuración del servidor.

La evidencia permite identificar el cambio de configuración, pero no debe interpretarse como prueba de que el profiler constituye una auditoría de seguridad completa.

---

## 4. Elementos de gobierno (A1, A2)

### 4.1 Responsables

La gestión de la información comercial requiere separación de responsabilidades entre el propietario de los datos, el custodio técnico y los usuarios operativos.

| Responsable | Función | Responsabilidad |
|---|---|---|
| Gerencia Comercial | Propietario de los datos. | Define el uso de la información, autoriza cambios de negocio y establece las necesidades de acceso. |
| DBA | Custodio técnico. | Administra bases de datos, permisos, configuración, respaldos y controles técnicos. |
| Auditor interno | Revisor independiente. | Revisa evidencias, identifica desviaciones y verifica la conciliación. |
| Seguridad de la información | Responsable de controles de seguridad. | Evalúa riesgos, controles de acceso y mecanismos de trazabilidad. |
| Aplicación comercial | Usuario operativo. | Accede a los datos únicamente mediante los permisos necesarios para su funcionamiento. |
| Área Jurídica | Asesor y responsable de revisión legal. | Evalúa obligaciones legales, privacidad, retención y eliminación de datos. |

**Evidencia:** Actividad 2, archivo [nombre del archivo de evidencia de responsables].

### 4.2 Catálogo de datos

La base de datos comercial contiene información relacionada con clientes, utilizada para operaciones comerciales, administración, facturación y análisis.

| Elemento | Descripción |
|---|---|
| Sistema | Base comercial. |
| Base de datos | `comercial`. |
| Tabla | `public.clientes`. |
| Propietario | Gerencia Comercial. |
| Custodio | DBA. |
| Clasificación | Confidencial. |
| Contenido | Datos personales y datos relacionados con clientes. |
| Uso | Procesos comerciales, administración, facturación y análisis. |
| Evidencia | Actividad 4, [archivo de catálogo]. |

La clasificación confidencial se justifica por la presencia de información personal identificable y datos que pueden utilizarse en procesos de facturación o contacto con clientes.

**Evidencia:** Actividad 4, archivo [nombre del archivo de catálogo].

### 4.3 Diccionario de datos

El diccionario de datos documenta los campos de la tabla `public.clientes`, su tipo, obligatoriedad, uso y clasificación.

| Campo | Tipo | Clasificación | Uso |
|---|---|---|---|
| `id` | `bigint` | Interno | Identificador del cliente. |
| `nombre` | `varchar(120)` | Confidencial | Identificación del cliente. |
| `correo` | `varchar(150)` | Confidencial | Contacto y comunicación. |
| `telefono` | `varchar(20)` | Confidencial | Contacto del cliente. |
| `rfc` | `varchar(13)` | Confidencial | Identificación fiscal y facturación. |
| `edad` | `integer` | Confidencial | Análisis demográfico. |
| `ciudad` | `varchar(80)` | Confidencial | Información geográfica. |
| `codigo_postal` | `varchar(10)` | Confidencial | Información geográfica y administrativa. |
| `fecha_alta` | `date` | Interno/Confidencial | Registro de incorporación del cliente. |

El diccionario establece el propósito de los campos y permite identificar los datos que requieren controles de acceso, protección y trazabilidad.

**Evidencia:** Actividad 3, archivo [nombre del archivo del diccionario].

---

## 5. Conservación (A3)

La conservación de registros de auditoría debe garantizar disponibilidad, integridad, trazabilidad y protección contra modificaciones o eliminaciones no autorizadas.

Los periodos propuestos en la práctica representan criterios operativos de conservación y no necesariamente obligaciones legales. Deben ser revisados y aprobados por las áreas responsables.

| Tipo de evidencia | Periodo propuesto | Justificación |
|---|---|---|
| Registros de conexiones y accesos | 6 meses | Permiten investigar accesos y actividad de usuarios. |
| Registros de modificaciones de datos | 12 meses | Permiten reconstruir cambios sobre información comercial. |
| Cambios de privilegios y estructura | 12 meses | Permiten revisar modificaciones administrativas. |
| Registros de servidor PostgreSQL | 6 meses | Permiten investigar eventos operativos y de seguridad. |
| Registros de servidor MongoDB | 6 meses | Permiten investigar conexiones, autenticación y eventos registrados. |
| PostgreSQL `auditoria.cambios_clientes` | 12 meses | Permite conservar trazabilidad de modificaciones sobre clientes. |
| MongoDB `system.profile` | 30 días como criterio operativo | Registro orientado a operaciones y rendimiento; sujeto a capacidad, configuración y sobrescritura. |
| Instantáneas de privilegios | 12 meses | Permiten comparar permisos en distintos momentos. |

Los periodos anteriores deben considerarse criterios propuestos para la práctica y no periodos de conservación verificados automáticamente por ambos motores.

### Criterios de conservación

- Los registros deben almacenarse en una ubicación controlada.
- Debe restringirse el acceso a los archivos de auditoría.
- Los registros deben protegerse contra modificaciones y eliminaciones no autorizadas.
- Los respaldos deben permitir recuperar las evidencias necesarias.
- Debe documentarse el proceso de eliminación cuando concluya el periodo de conservación.
- Los eventos relevantes para una investigación deben conservarse mediante una excepción de retención o bloqueo de eliminación, cuando corresponda.
- Los registros exportados deben verificarse mediante hashes criptográficos, cuando aplique.
- La retención debe revisarse con Jurídico y con los responsables de los datos.

**Evidencia:** Actividad 5, archivo [nombre del archivo de conservación].

---

## 6. Políticas (A4)

Se documentaron seis políticas relacionadas con la gestión de la información, la seguridad, la conservación y los cambios.

| Política | Nombre | Propósito | Evidencia |
|---|---|---|---|
| POL-01 | Control de acceso | Establecer principios de acceso mínimo necesario, revisión de permisos y responsabilidades. | `politicas/POL-01-acceso.md` |
| POL-02 | Respaldo | Establecer criterios de respaldo, protección y disponibilidad de la información. | `politicas/POL-02-respaldo.md` |
| POL-03 | Retención | Establecer criterios de conservación y eliminación de registros y datos. | `politicas/POL-03-retencion.md` |
| POL-04 | Restauración | Definir procedimientos de recuperación y verificación de respaldos. | `politicas/POL-04-restauracion.md` |
| POL-05 | Datos sensibles | Establecer medidas de protección para datos personales y confidenciales. | `politicas/POL-05-datos-sensibles.md` |
| POL-06 | Cambios en producción | Establecer autorización, revisión, ejecución y documentación de cambios. | `politicas/POL-06-cambios-produccion.md` |

Las políticas constituyen el marco documental de referencia para las actividades de administración y control de la base comercial.

La existencia de una política documentada no demuestra automáticamente su cumplimiento operativo. Para acreditar su aplicación se requiere evidencia de ejecución, revisión, aprobación y seguimiento.

**Evidencia:** Archivos POL-01 a POL-06 ubicados en la carpeta `politicas/`.

---

## 7. Conciliación de cambios (A5)

La conciliación tiene como propósito comparar los cambios observados en los registros de auditoría con las modificaciones esperadas, autorizadas y documentadas.

La revisión debe identificar diferencias entre el estado de la información, los registros disponibles, los cambios autorizados y las operaciones observadas.

| Elemento revisado | Resultado | Evidencia |
|---|---|---|
| Modificaciones de datos | Se revisaron los eventos de modificación registrados. | Actividad 7, [archivo]. |
| Cambios de RFC | Se revisó el incidente relacionado con el RFC de María García. | Actividad 7, [archivo]. |
| Cambios autorizados | [Indicar cuáles fueron respaldados por autorización.] | [Archivo de autorización.] |
| Cambios no autorizados | [Indicar los cambios identificados.] | [Archivo de conciliación.] |
| Cambios sin autorización comprobable | [Indicar los cambios que carecen de evidencia suficiente.] | [Archivo de conciliación.] |
| Modificaciones sin registro | [Indicar si se identificaron.] | [Comparación entre registros y estado de los datos.] |
| Controles de auditoría deshabilitados | Se identificó el ejercicio de deshabilitación temporal del trigger. | Actividad 14, [archivo]. |

### Resultado de la conciliación

La conciliación permite identificar diferencias entre los registros disponibles y las modificaciones que deberían estar respaldadas por autorizaciones o solicitudes de cambio.

El incidente del RFC de María García debe mantenerse como un hallazgo hasta que se determine su autorización, el responsable, los valores afectados y la evidencia que respalde la operación.

No debe corregirse silenciosamente un dato ni eliminarse un evento de la conciliación. Cualquier corrección debe generar un nuevo registro, una autorización y una evidencia que permita reconstruir el cambio.

**Evidencia:** Actividad 7, archivo [nombre del archivo de conciliación].

---

## 8. Hallazgos

| ID | Hallazgo | Fuente | Severidad | Impacto | Recomendación | Decisión requerida de |
|---|---|---|---|---|---|---|
| H-01 | Se identificaron problemas de calidad de datos, incluyendo posibles duplicados, formatos incorrectos o valores fuera de rango. | Actividad 1, [archivo]. | Media | Puede afectar la confiabilidad de la información, los procesos comerciales y los análisis. | Implementar restricciones, validaciones y un proceso de corrección autorizado por el propietario del dato. | Gerencia Comercial. |
| H-02 | Se identificó una modificación del RFC de María García cuya autorización debe comprobarse con la evidencia de conciliación. | Actividad 7, [archivo]. | Alta | Puede afectar la integridad de datos fiscales y la confiabilidad de la trazabilidad. | Investigar el cambio, comprobar la autorización, documentar valores anteriores y posteriores y realizar una corrección controlada si corresponde. | Gerencia Comercial, Auditoría y Jurídico. |
| H-03 | El mecanismo de auditoría basado en triggers puede quedar deshabilitado por usuarios con privilegios administrativos. | Actividad 14, LAB-01. | Alta | Puede impedir registrar modificaciones y reducir la capacidad de reconstruir eventos. | Separar privilegios, registrar cambios administrativos y revisar periódicamente el estado de los triggers. | DBA y Seguridad de la Información. |
| H-04 | MongoDB Community no dispone de auditoría nativa equivalente a la de MongoDB Enterprise. | LAB-02, revisión de edición. | Media | Limita la capacidad de obtener registros de auditoría de seguridad integrales. | Evaluar Enterprise, Atlas u otra solución de registro externo y compensatorio. | Seguridad de la Información y Dirección. |
| H-05 | El profiler de MongoDB no sustituye un sistema de auditoría de seguridad. | LAB-02, evidencia de profiler. | Media | Las operaciones registradas no constituyen una cobertura completa de eventos de seguridad. | Complementar el profiler con registros externos, controles de acceso y monitoreo. | DBA y Seguridad de la Información. |
| H-06 | Los registros del servidor pueden estar sujetos a permisos, configuración, rotación y disponibilidad del almacenamiento. | LAB-01 y LAB-02. | Media | La falta de registros puede dificultar o impedir una investigación. | Establecer exportación, respaldos, verificación de integridad y monitoreo de disponibilidad. | DBA. |
| H-07 | La administración de privilegios requiere revisión periódica y evidencia de autorización. | Actividades 2, 7 y evidencias de privilegios. | Media | Privilegios excesivos pueden permitir modificaciones no autorizadas o acciones administrativas indebidas. | Implementar revisiones periódicas de usuarios y roles, separación de funciones y evidencia de aprobación. | Gerencia Comercial y DBA. |
| H-08 | Los periodos de conservación propuestos no deben considerarse obligaciones legales verificadas. | Actividad 5 y POL-03. | Media | Una retención inadecuada puede provocar pérdida de evidencia o conservación excesiva de datos personales. | Validar los periodos con Jurídico, Seguridad y los responsables de datos. | Jurídico y Dirección. |

### Interpretación de severidades

- **Alta:** Riesgo que puede comprometer la integridad, trazabilidad, confidencialidad o confiabilidad de la información y requiere atención prioritaria.
- **Media:** Riesgo que requiere medidas correctivas o compensatorias y seguimiento.
- **Baja:** Riesgo de impacto limitado que debe documentarse y atenderse conforme a prioridades.

Las severidades deben revisarse en función del impacto real, las evidencias y el contexto operativo.

---

## 9. Limitaciones conocidas y riesgos aceptados (A6)

En esta sección se distinguen los controles verificados durante los laboratorios de las características documentadas que no fueron practicadas directamente.

### 9.1 Controles verificados

| Control o limitación | Estado | Evidencia |
|---|---|---|
| PostgreSQL registra modificaciones mediante triggers. | Verificado en LAB-01. | E3 y E4. |
| El trigger puede deshabilitarse mediante acciones administrativas. | Verificado en el ejercicio de LAB-01. | Actividad 14. |
| Una modificación ejecutada mientras el trigger está deshabilitado puede no quedar registrada por ese mecanismo. | Verificado en LAB-01. | Actividad 14. |
| MongoDB registra eventos de autenticación en sus logs. | Verificado en LAB-02. | Registro de autenticación exitosa de `app_ventas`. |
| MongoDB permite configurar el profiler. | Verificado en LAB-02. | Evidencia del cambio de nivel del profiler. |
| MongoDB Community carece de auditoría nativa de seguridad equivalente a Enterprise. | Verificado mediante la revisión de la edición utilizada y sus capacidades. | Evidencia de edición y documentación de la práctica. |
| La autenticación Peer requiere que el usuario del sistema coincida con el usuario PostgreSQL para la conexión local configurada. | Verificado durante el laboratorio. | Evidencias de comandos y corrección de acceso. |

### 9.2 Controles documentados pero no practicados

| Control | Estado | Limitación |
|---|---|---|
| Auditoría nativa de MongoDB Enterprise. | Documentado, no practicado. | No se configuró ni se verificó su funcionamiento en una instancia Enterprise. |
| Auditoría nativa en MongoDB Atlas. | Documentado, no practicado. | No se verificaron las configuraciones ni registros de un despliegue real de Atlas. |
| Almacenamiento inmutable de evidencias. | Recomendado, no verificado. | No se implementó un repositorio WORM ni un almacenamiento inmutable en los laboratorios. |
| Integración con SIEM. | Recomendado, no practicado. | No se verificó el envío, correlación ni alertamiento de eventos en un SIEM. |
| Automatización de conciliaciones. | Parcial o documentada, según la evidencia. | No debe considerarse automatizada si no existe evidencia de ejecución. |
| Restauración de respaldos en un entorno independiente. | [Indicar si se practicó.] | [Documentar el resultado real de las pruebas.] |

### 9.3 Riesgos aceptados o pendientes de aceptación

| ID | Riesgo | Estado | Responsable de aceptación formal |
|---|---|---|---|
| R-01 | Limitaciones de auditoría de seguridad en MongoDB Community. | Pendiente de aceptación formal. | Dirección y Seguridad de la Información. |
| R-02 | Posibilidad de que un administrador deshabilite o altere mecanismos de auditoría. | Pendiente de aceptación formal o mitigación. | Dirección, DBA y Seguridad de la Información. |
| R-03 | Falta de auditoría completa de lecturas en PostgreSQL sin un mecanismo adicional como `pgaudit`, según la configuración implementada. | Pendiente de aceptación formal o mitigación. | Seguridad de la Información y Dirección. |
| R-04 | Dependencia de logs locales y de sus condiciones de almacenamiento. | Pendiente de aceptación formal o mitigación. | DBA y Seguridad de la Información. |
| R-05 | Retención propuesta sin validación legal definitiva. | Pendiente de revisión. | Jurídico y Dirección. |

La aceptación de riesgos debe documentarse mediante un registro formal que incluya el riesgo, su impacto, los controles existentes, las medidas compensatorias, el responsable de aceptación, la fecha de aprobación y la fecha de revisión.

La aceptación de riesgos no elimina la obligación de implementar controles razonables ni sustituye la investigación de incidentes.

---

## 10. Índice de evidencias

El índice concentra las evidencias utilizadas para sustentar el expediente.

| Archivo | Actividad o sección | Descripción | Hash SHA-256 |
|---|---|---|---|
| `E1-configuracion-registro.txt` | LAB-01, A3 | Configuración del registro PostgreSQL. | [Hash o N/A] |
| `E2-privilegios.txt` | LAB-01 | Privilegios sobre tablas. | [Hash o N/A] |
| `E3-disparadores.txt` | LAB-01, A3 | Estado de los triggers. | [Hash o N/A] |
| `E4-muestra-auditoria.txt` | LAB-01, A3 y A5 | Muestra de registros de auditoría. | [Hash o N/A] |
| `E5-bitacora-postgresql.log` | LAB-01, A3 y A5 | Registro del servidor PostgreSQL. | [Hash o N/A] |
| [Archivo E6] | LAB-01 | Evidencia adicional de configuración o auditoría. | [Hash o N/A] |
| [Archivo de Actividad 1] | A1 | Evidencia de calidad de datos. | [Hash o N/A] |
| [Archivo de Actividad 2] | A1/A2 | Responsables de datos. | [Hash o N/A] |
| [Archivo de Actividad 3] | A2 | Diccionario de datos. | [Hash o N/A] |
| [Archivo de Actividad 4] | A2 | Catálogo de datos. | [Hash o N/A] |
| [Archivo de Actividad 5] | A3 | Criterio de conservación. | [Hash o N/A] |
| [Archivo de Actividad 7] | A5 | Conciliación de cambios. | [Hash o N/A] |
| [Archivo de Actividad 14] | LAB-01 | Deshabilitación y habilitación del trigger. | [Hash o N/A] |
| [Archivo de Actividad 17] | A3/A5 | Interpretación de eventos de bitácora. | [Hash o N/A] |
| `POL-01-acceso.md` | A4 | Política de control de acceso. | [Hash o N/A] |
| `POL-02-respaldo.md` | A4 | Política de respaldo. | [Hash o N/A] |
| `POL-03-retencion.md` | A4 | Política de retención. | [Hash o N/A] |
| `POL-04-restauracion.md` | A4 | Política de restauración. | [Hash o N/A] |
| `POL-05-datos-sensibles.md` | A4 | Política de protección de datos sensibles. | [Hash o N/A] |
| `POL-06-cambios-produccion.md` | A4 | Política de cambios en producción. | [Hash o N/A] |
| [Evidencias MongoDB] | LAB-02 | Logs, profiler, autenticación y privilegios. | [Hash o N/A] |

### Verificación de integridad

Para generar hashes SHA-256 de los archivos de evidencia en Linux, puede utilizarse el siguiente comando desde la carpeta del proyecto:

```bash
find evidencias politicas -type f -exec sha256sum {} \; > SHA256SUMS.txt
```

El archivo `SHA256SUMS.txt` permite conservar una referencia de integridad de los archivos existentes al momento de su generación.

Para verificar los hashes posteriormente:

```bash
sha256sum -c SHA256SUMS.txt
```

El resultado permite identificar si los archivos coinciden con los hashes registrados.

La generación de hashes no garantiza por sí sola la inmutabilidad de los archivos. El archivo de hashes también debe protegerse contra modificaciones, preferentemente mediante almacenamiento independiente y controlado.

---

## Conclusión

La revisión de LAB-01 y LAB-02 permitió identificar las capacidades y limitaciones de los mecanismos de auditoría implementados sobre PostgreSQL y MongoDB Community.

PostgreSQL permitió registrar modificaciones mediante triggers y consultar registros del servidor, aunque la auditoría mediante triggers depende de su estado y puede verse afectada por acciones administrativas.

MongoDB Community permitió observar eventos de autenticación y operaciones mediante los registros del servidor y el profiler, pero estos mecanismos no sustituyen una auditoría de seguridad integral.

Los elementos de gobierno documentados permiten establecer responsabilidades, clasificar la información, definir periodos de conservación y formalizar procedimientos de control.

Los principales riesgos identificados están relacionados con la calidad de datos, la autorización de modificaciones, la posibilidad de deshabilitar controles de auditoría y las limitaciones de los mecanismos de registro.

Se recomienda mantener un proceso formal de conciliación, revisar los privilegios periódicamente, proteger las evidencias, validar las políticas con los responsables de la información y establecer controles compensatorios para los mecanismos que no ofrecen cobertura suficiente.

Las conclusiones de este expediente se limitan a los controles y evidencias obtenidos durante los laboratorios. Los riesgos que no hayan sido mitigados deberán documentarse y someterse a aceptación formal por parte de los responsables correspondientes.
