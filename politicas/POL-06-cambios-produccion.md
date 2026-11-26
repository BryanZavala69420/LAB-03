# POL-06 — Cambios en producción

**Objetivo:** Reducir el riesgo de interrupciones, errores, exposición de datos o pérdida de trazabilidad derivados de cambios no autorizados o insuficientemente probados.

**Alcance:** Cambios de aplicaciones, bases de datos, permisos, configuraciones, infraestructura y mecanismos de auditoría en el ambiente de producción, según la definición de ambientes de la Unidad I.

**Regla:** Todo cambio en producción debe contar antes de ejecutarse con una solicitud, justificación, evaluación de riesgo, aprobación, pruebas en el ambiente previo que corresponda según la Unidad I y un plan de reversión. Durante el cambio, el ejecutor registrará fecha, alcance, responsable y acciones realizadas; después, verificará el resultado, documentará incidencias y cerrará la solicitud con evidencia. Los cambios de privilegios deberán cumplir también POL-01 y los cambios que afecten datos personales o bitácoras deberán cumplir POL-03 y POL-05.

**Responsable:** El propietario del sistema o dato, o el responsable de cambios designado, aprueba; el DBA o responsable técnico ejecuta; Seguridad revisa los cambios que afecten controles, permisos o auditoría.

**Excepciones:** Los cambios urgentes para atender incidentes podrán seguir un proceso de emergencia con autorización documentada del responsable de cambios o continuidad, registro de las acciones y revisión posterior. No se omitirá la documentación ni la verificación.

**Evidencia:** Solicitud y aprobación del cambio, resultados de pruebas, plan de reversión, registro de ejecución y verificación. Como evidencia técnica disponible en los LAB-01 y LAB-02 pueden consultarse las bitácoras de PostgreSQL (LAB-01, Actividad 6, cuando registren la sentencia), el registro de autenticación y cambios disponibles de MongoDB (LAB-02) y las instantáneas de privilegios. Actualmente, los LAB-01 a LAB-03 no acreditan un sistema formal completo de gestión de cambios en producción; deberá establecerse el registro de cambios correspondiente.

**Revisión:** Trimestral y después de cambios importantes, incidentes o modificaciones del procedimiento.
