# POL-03 — Retención

**Objetivo:** Evitar la pérdida prematura de evidencia y reducir la exposición causada por conservar datos o registros personales más tiempo del necesario.

**Alcance:** Datos operativos, bitácoras de PostgreSQL y MongoDB, tablas de auditoría, exportaciones y respaldos de los ambientes definidos en la Unidad I.

**Regla:** Los registros se conservarán conforme a los periodos aprobados en el plan de retención, con revisión de obligaciones normativas, contractuales y de privacidad. Como propuesta inicial para el laboratorio: accesos y modificaciones de datos, 6 meses; cambios de privilegios y estructura, 12 meses; `auditoria.cambios_clientes` e instantáneas de privilegios, 12 meses; bitácora de `mongod`, 6 meses; `system.profile`, hasta 30 días, sujeto a su capacidad y minimización. Los periodos deberán confirmarse con el área jurídica cuando dependan de obligaciones aplicables. Al vencer el plazo, se eliminarán o anonimizarán los datos que ya no sean necesarios, salvo retención justificada por una investigación, obligación o conservación autorizada; la excepción se documentará y revisará. Las exportaciones y copias deberán seguir el mismo criterio de retención.

**Responsable:** El propietario del dato aprueba los periodos y la finalidad; el DBA o custodio aplica los controles de conservación y eliminación; Jurídico y Seguridad revisan obligaciones y excepciones.

**Excepciones:** Una investigación, requerimiento legal o incidente podrá suspender la eliminación de registros pertinentes (retención preventiva o *legal hold*) con autorización documentada y revisión periódica. Esta excepción no autoriza conservar indiscriminadamente todos los datos personales.

**Evidencia:** Tablas de auditoría `auditoria.cambios_clientes` del LAB-01 y `auditoria.instantaneas_privilegios` del LAB-02; archivos del colector de PostgreSQL y `systemLog.path` de MongoDB; evidencia de exportación y conservación, si se produce. Actualmente, los LAB-01 a LAB-03 no demuestran por sí solos un proceso automatizado de eliminación al vencimiento; deberá generarse un registro de eliminación, anonimización o excepción.

**Revisión:** Anual, o antes si cambian las obligaciones, la clasificación, los sistemas o el riesgo.
