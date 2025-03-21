

## Seguridad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF01   | Autenticación y Autorización        | Implementación de doble autenticación (2FA) para administradores. Se debe utilizar JWT (JSON Web Token) o un sistema seguro de gestión de sesiones. |
|RNF02    | Protección de Datos| Las contraseñas deben almacenarse de forma segura utilizando hashing con bcrypt.|
|RNF03    |Restricción de Acceso|Los datos sensibles (como postulaciones y mensajes) solo deben ser accesibles por el usuario propietario o la empresa involucrada.|

## Escalabilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF04  | Escalabilidad Horizontal y Vertical | El sistema debe poder agregar más servidores en la nube en caso de aumento de usuarios. La arquitectura debe permitir balanceo de carga para distribuir tráfico. |
| RNF05 | Cache de Datos | Implementación de cache para reducir el tiempo de respuesta en consultas repetitivas (ejemplo: Redis o Memcached).|

## Rendimiento

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF06  | Tiempo de Respuesta                | Las páginas deben cargarse en menos de 2 segundos en condiciones normales. Las consultas de búsqueda y filtrado deben devolver resultados en menos de 1.5 segundos. |
|RNF07 | Optimización de Consultas| Las consultas a la base de datos deben estar optimizadas para evitar cuellos de botella.|


## Disponibilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF08  | Uptime del Sistema                 | La plataforma debe tener un 99.5% de disponibilidad en todo momento. En caso de fallos, el sistema debe recuperarse en menos de 30 minutos. |

## Usabilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF09  | Interfaz Intuitiva                  | La interfaz debe permitir que un usuario nuevo entienda cómo registrarse y postularse en menos de 2 minutos. El flujo de postulación debe requerir menos de 3 clics desde la búsqueda de empleo hasta la postulación. |

## Compatibilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF10   | Compatibilidad con Navegadores     | La plataforma debe ser compatible con Chrome, Firefox, Edge y Safari (últimas 2 versiones). |
| RNF11   | Integración con LinkedIn           | Los candidatos deben poder importar su perfil desde LinkedIn API. |
| RNF12   | Exportación de Datos               | Las empresas deben poder exportar listados de postulantes en formato CSV o PDF. |

## Mantenimiento

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF13   | Políticas de Actualización          | Las actualizaciones deben realizarse en horarios de bajo tráfico y con tiempos de inactividad menores a 5 minutos. Se debe notificar a los usuarios sobre las actualizaciones importantes. |



