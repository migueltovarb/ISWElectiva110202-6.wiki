| ID:RNF01 | Seguridad | Version | 1.0 |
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
| Aumento inesperado de usuarios accediendo simultáneamente. | 5000 usuarios intentan iniciar sesión y buscar ofertas en menos de un minuto. | Servidores de aplicación y base de datos. | Pico de tráfico inesperado. |

**Respuesta** | **Medida de la Respuesta**
-- | --
Se activa el balanceo de carga y se inician instancias adicionales de servidores en la nube. | La plataforma mantiene una tasa de respuesta inferior a 3 segundos, sin interrupciones en el servicio.

---

| ID:RNF03 | Rendimiento | Versión | 1.0 |
|----------|------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Un usuario busca empleos utilizando múltiples filtros. | Se ejecutan 1000 consultas de búsqueda simultáneas. | Módulo de búsqueda y base de datos. | Condiciones normales con alta carga de consultas. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La base de datos optimiza la consulta mediante índices y caching, reduciendo el tiempo de búsqueda. | La búsqueda devuelve resultados en menos de 1.5 segundos.



