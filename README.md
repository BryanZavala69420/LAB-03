# Actividad 6 — Entrega del Laboratorio 03, Unidad III
---
## Bryan Tadeo Zavala Martinez
---
## Descripción

En este laboratorio se realizaron actividades de auditoría, gobierno de datos, conservación de evidencias y conciliación de cambios sobre bases de datos, utilizando PostgreSQL y MongoDB. Se documentaron configuraciones, privilegios, registros, hallazgos y políticas de seguridad.

## Tecnologías utilizadas

- Fedora Linux.
- PostgreSQL y `psql`.
- MongoDB Community y `mongosh`.
- Linux Shell.
- Markdown.

## Actividades realizadas en PostgreSQL

- Revisión de la configuración de registros del servidor.
- Consulta y revisión de privilegios sobre tablas.
- Identificación y revisión de triggers de auditoría.
- Consulta de registros en `auditoria.cambios_clientes`.
- Exportación y análisis de la bitácora del servidor.
- Análisis de modificaciones y deshabilitación temporal del trigger de auditoría.
- Conciliación de cambios, incluyendo la revisión del incidente relacionado con el RFC de María García.

## Actividades realizadas en MongoDB

- Revisión de los registros del servidor `mongod`.
- Configuración y consulta del profiler.
- Revisión de eventos de autenticación.
- Análisis de usuarios, roles e instantáneas de privilegios.
- Identificación de limitaciones de auditoría en MongoDB Community.

## Consideraciones de seguridad

- Aplicar el principio de mínimo privilegio.
- Proteger los registros de auditoría contra modificaciones y eliminaciones.
- Documentar y autorizar cambios sobre datos y privilegios.
- Conservar evidencias y verificar su integridad mediante hashes.
- Reconocer las limitaciones de los triggers y del profiler como mecanismos de auditoría.
- Establecer políticas de acceso, respaldo, retención, restauración, datos sensibles y cambios en producción.

## Estructura del repositorio

| Archivo o carpeta | Contenido |
|---|---|
| `README.md` | Descripción y documentación del laboratorio. |
| `sql/` | Scripts SQL utilizados. |
| `evidencias/` | Resultados y registros de las actividades. |
| `politicas/` | Políticas POL-01 a POL-06. |
| `SHA256SUMS.txt` | Hashes de integridad, cuando aplique. |
| `Expediente-auditoria.md` | Expediente de auditoría interna. |

## Conclusión

Se revisaron mecanismos de auditoría y controles de seguridad en PostgreSQL y MongoDB, identificando sus capacidades, limitaciones y riesgos. Asimismo, se documentaron evidencias, políticas y hallazgos para fortalecer la trazabilidad, integridad y protección de la información comercial.