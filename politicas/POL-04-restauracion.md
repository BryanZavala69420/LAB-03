# POL-04 — Restauración

**Objetivo:** Recuperar datos y servicios de forma controlada ante pérdida, corrupción, eliminación accidental o incidente, evitando restauraciones no autorizadas o que sobrescriban evidencia.

**Alcance:** Restauración de bases de datos, colecciones, configuraciones y respaldos de los ambientes definidos en la Unidad I.

**Regla:** Toda restauración debe contar con solicitud, justificación, alcance, respaldo o punto de recuperación seleccionado y autorización del propietario del dato o responsable de continuidad. El DBA ejecutará la restauración en el ambiente autorizado, verificará la integridad y el resultado, documentará las afectaciones y obtendrá aprobación antes de devolver el sistema al servicio. El procedimiento técnico se definirá en la Unidad V.

**Responsable:** El propietario del dato o responsable de continuidad autoriza; el DBA ejecuta y verifica; Seguridad participa si la restauración está relacionada con un incidente.

**Excepciones:** En una emergencia, el responsable de continuidad podrá autorizar la restauración urgente; la decisión, alcance y motivo deberán registrarse y revisarse posteriormente. No se sobrescribirán ni eliminarán bitácoras relevantes para un incidente sin preservar una copia.

**Evidencia:** Actualmente, los LAB-01 a LAB-03 no proporcionan evidencia suficiente de un procedimiento formal de restauración aprobado ni de pruebas periódicas. Se conservarán solicitudes, autorizaciones, registro de ejecución, verificaciones y resultado de las pruebas cuando se implementen.

**Revisión:** Anual y después de cada restauración, prueba o incidente.
