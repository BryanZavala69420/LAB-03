# POL-01 — Acceso

**Objetivo:** Reducir el riesgo de accesos no autorizados, privilegios excesivos y cuentas que permanezcan activas sin necesidad.

**Alcance:** Usuarios, cuentas de aplicación, roles, bases de datos PostgreSQL y MongoDB, y los ambientes definidos en la Unidad I.

**Regla:** Todo acceso debe solicitarse mediante un registro que identifique al solicitante, sistema, datos, privilegios requeridos, justificación y duración. El propietario del dato aprueba el acceso; el DBA verifica la solicitud y ejecuta la asignación. Los accesos y privilegios se revisan al menos trimestralmente y cuando cambia o termina la relación del usuario con el sistema.

**Responsable:** El propietario del dato decide y aprueba; el DBA ejecuta y mantiene los roles; Seguridad revisa la evidencia y las excepciones.

**Excepciones:** El acceso urgente podrá concederse temporalmente con autorización del responsable de seguridad o del propietario del dato, documentando la justificación y revisándolo al siguiente día hábil.

**Evidencia:** Solicitudes y aprobaciones de acceso; bitácora de PostgreSQL del LAB-01 (Actividad 6, registros GRANT/REVOKE, si están disponibles); registro de autenticación y roles de MongoDB del LAB-02; instantáneas de privilegios de `auditoria.instantaneas_privilegios` (LAB-02). Si no existe una solicitud formal o registro de revisión, deberá documentarse que esa evidencia aún no existe.

**Revisión:** Trimestral y ante cambios de responsabilidades, sistemas o incidentes.
