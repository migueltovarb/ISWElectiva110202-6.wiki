| ID:ESC01 | Seguridad | Version | 1.0 |
|----------|-----------|---------|-----|
| Fuente | Estímulo | Artefacto | Ambiente |
| Un atacante intenta acceder a una cuenta de usuario sin autorización. | Se realizan 5 intentos fallidos de inicio de sesión en menos de un minuto. | Módulo de autenticación y control de acceso. | Condiciones normales de operación. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema bloquea la cuenta temporalmente y envía una notificación al usuario. | La cuenta permanece bloqueada durante 5 minutos y se genera una alerta en los logs.

---

| ID:RNF02 | Escalabilidad | Versión | 1.0 |
|----------|--------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Aumento inesperado de usuarios accediendo simultáneamente. | 50 usuarios intentan iniciar sesión y buscar ofertas en menos de un minuto. | Servidores de aplicación y base de datos. | Pico de tráfico inesperado. |

**Respuesta** | **Medida de la Respuesta**
-- | --
Se activa el balanceo de carga y se inician instancias adicionales de servidores en la nube. | La plataforma mantiene una tasa de respuesta inferior a 3 segundos, sin interrupciones en el servicio.

---

| ID:RNF03 | Rendimiento | Versión | 1.0 |
|----------|------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Un usuario busca empleos utilizando múltiples filtros. | Se ejecutan 200 consultas de búsqueda simultáneas. | Módulo de búsqueda y base de datos. | Condiciones normales con alta carga de consultas. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La base de datos optimiza la consulta mediante índices y caching, reduciendo el tiempo de búsqueda. | La búsqueda devuelve resultados en menos de 1.5 segundos.

---

| ID:RNF04 | Disponibilidad | Versión | 1.0 |
|----------|---------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Un servidor de la plataforma deja de responder. | Un servidor de base de datos o aplicación se cae inesperadamente. | Infraestructura de servidores y balanceo de carga. | Fallo imprevisto en la infraestructura. |

**Respuesta** | **Medida de la Respuesta**
-- | --
Se activa automáticamente el servidor de respaldo y se redirige el tráfico. | El sistema se recupera en menos de 30 minutos y el impacto en usuarios es menor al 5%.

---

| ID:RNF05 | Usabilidad | Versión | 1.0 |
|----------|----------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Un nuevo usuario quiere registrarse en la plataforma. | Un usuario intenta registrarse y completar su perfil. | Interfaz de usuario y flujo de registro. | Uso normal en la versión web . |

**Respuesta** | **Medida de la Respuesta**
-- | --
El usuario completa el registro en menos de 2 minutos, con retroalimentación en caso de errores. | El 90% de los usuarios logran registrarse sin asistencia y el abandono del proceso es menor al 5%.

---

| ID:RNF06 | Compatibilidad | Versión | 1.0 |
|----------|---------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Un usuario accede desde un navegador o dispositivo móvil. | El usuario abre la plataforma en Chrome (v120.0), Safari (v17.0) y Firefox (v119.0) desde distintos dispositivos. | Interfaz de usuario y diseño responsivo. | Acceso desde múltiples dispositivos y navegadores. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La interfaz se adapta automáticamente sin afectar la funcionalidad. | 100% de las funcionalidades operan correctamente en todos los navegadores.

---

| ID:RNF07 | Mantenimiento | Versión | 1.0 |
|----------|--------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| El equipo de desarrollo lanza una nueva versión del sistema. | Se despliega una actualización en el sistema en horario de bajo tráfico. | Infraestructura del sistema y base de datos. | Implementación en producción. |

**Respuesta** | **Medida de la Respuesta**
-- | --
Se activa un modo de mantenimiento y se realiza rollback automático en caso de error. | Tiempo de inactividad no supera los 5 minutos y menos del 1% de los usuarios.

--

| ID:RNF18 | Integración con LinkedIn | Versión | 1.0 |
|----------|--------------------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Candidato | Selecciona la opción de importar su perfil desde LinkedIn | Módulo de integración con LinkedIn API | Sistema en producción con conexión a internet |

**Respuesta** | **Medida de la Respuesta**
-- | --  
El sistema recupera los datos del perfil de LinkedIn y los carga en el perfil del candidato. | Se verifica que los datos importados sean correctos y que la operación se complete en menos de 5 segundos.

--

| ID:RNF19 | Exportación de Datos | Versión | 1.0 |
|----------|----------------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Reclutador | Solicita exportar la lista de postulantes en CSV o PDF | Módulo de exportación de datos | Sistema en producción con conexión estable |

**Respuesta** | **Medida de la Respuesta**
-- | --  
El sistema genera y descarga el archivo con la lista de postulantes. | Se verifica que los datos exportados sean correctos y que la descarga se inicie en menos de 5 segundos.





