# POL-02 — Respaldo

**Objetivo:** Reducir el riesgo de pérdida, corrupción o indisponibilidad de los datos y de las evidencias necesarias para recuperarlos.

**Alcance:** Bases de datos, configuraciones necesarias para su recuperación, datos de auditoría y registros relevantes de PostgreSQL y MongoDB, en los ambientes definidos en la Unidad I.

**Regla:** Los datos operativos deberán respaldarse diariamente y realizarse un respaldo completo semanal, con ajustes según la criticidad y los objetivos de recuperación aprobados. Los respaldos deberán almacenarse separados del servidor de origen, protegidos mediante controles de acceso y cifrado, y conservarse conforme a POL-03. El responsable designado verificará periódicamente la integridad y posibilidad de recuperación de los respaldos; el procedimiento técnico se definirá en la Unidad V.

**Responsable:** El propietario del dato define la criticidad y necesidades de recuperación; el DBA o custodio ejecuta y supervisa los respaldos; el responsable de continuidad verifica resultados.

**Excepciones:** Cualquier modificación de frecuencia o cobertura debe ser aprobada por el propietario del dato y documentada, considerando los riesgos y objetivos de recuperación.

**Evidencia:** Actualmente, la información de los LAB-01 a LAB-03 no confirma un calendario de respaldos ni pruebas de restauración periódicas. La evidencia deberá incluir el registro de ejecución de respaldos, inventario de copias, resultado de verificación y registro de pruebas de recuperación cuando se establezcan.

**Revisión:** Trimestral y después de cambios importantes, incidentes o pruebas de recuperación.
