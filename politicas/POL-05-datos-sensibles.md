# POL-05 — Uso de datos sensibles

**Objetivo:** Reducir la exposición, divulgación, uso indebido o acceso innecesario a datos personales y otros datos confidenciales.

**Alcance:** Datos personales y confidenciales de clientes, incluidos nombre, correo, teléfono, RFC, edad, ubicación y datos derivados; tablas, vistas, bitácoras, exportaciones y ambientes definidos en la Unidad I.

**Regla:** El acceso a datos personales o confidenciales requiere una justificación de negocio, autorización del propietario del dato y privilegios mínimos. Los accesos a datos sensibles deberán registrarse y revisarse; cuando sea viable, se utilizarán vistas enmascaradas, datos minimizados o agregados para tareas de soporte, pruebas y análisis. Las bitácoras que contengan datos personales deberán protegerse y conservarse conforme a POL-03, sin impedir una retención autorizada para investigar incidentes.

**Responsable:** El propietario del dato aprueba la finalidad y acceso; el DBA implementa permisos y controles; Seguridad supervisa y revisa el uso; los usuarios autorizados son responsables de cumplir la finalidad aprobada.

**Excepciones:** El acceso excepcional deberá limitarse al alcance y duración necesarios, contar con autorización documentada del propietario del dato o responsable de seguridad y someterse a revisión posterior.

**Evidencia:** Diccionario y clasificación de columnas de `public.clientes`; vista enmascarada para soporte (Unidad II, según la actividad); bitácora `auditoria.cambios_clientes` y evidencia del LAB-01 Parte B; registros de autenticación y auditoría disponibles en LAB-02. Los LAB-01 a LAB-03 no acreditan un registro formal y completo de cada consulta a datos sensibles; deberá documentarse e implementarse si aún no existe.

**Revisión:** Trimestral y ante cambios de clasificación, uso, accesos o incidentes.
