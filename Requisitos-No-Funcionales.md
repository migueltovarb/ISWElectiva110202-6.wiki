

## Seguridad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF01   | Autenticación y Autorización        | Implementación de doble autenticación (2FA) para administradores. Se debe utilizar JWT (JSON Web Token) o un sistema seguro de gestión de sesiones. |
|RNF02    | Protección de Datos| Las contraseñas deben almacenarse de forma segura utilizando hashing con bcrypt.|
|RNF03    |Restricción de Acceso|Los datos sensibles (como postulaciones y mensajes) solo deben ser accesibles por el usuario propietario o la empresa involucrada.|

## Escalabilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF02   | Escalabilidad Horizontal y Vertical | El sistema debe poder agregar más servidores en la nube en caso de aumento de usuarios. La arquitectura debe permitir balanceo de carga para distribuir tráfico. |

## Rendimiento

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF03   | Tiempo de Respuesta                | Las páginas deben cargarse en menos de 2 segundos en condiciones normales. Las consultas de búsqueda y filtrado deben devolver resultados en menos de 1.5 segundos. |


## Disponibilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF04  | Uptime del Sistema                 | La plataforma debe tener un 99.5% de disponibilidad en todo momento. En caso de fallos, el sistema debe recuperarse en menos de 30 minutos. |

## Usabilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF14   | Diseño Responsivo                   | La plataforma debe ser accesible desde móviles, tabletas y computadoras. |
| RNF15   | Accesibilidad Web                   | Cumplimiento con WCAG 2.1 AA para accesibilidad. Soporte para lectores de pantalla y navegación por teclado. |
| RNF16   | Interfaz Intuitiva                  | La interfaz debe permitir que un usuario nuevo entienda cómo registrarse y postularse en menos de 2 minutos. El flujo de postulación debe requerir menos de 3 clics desde la búsqueda de empleo hasta la postulación. |

## Compatibilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF17   | Compatibilidad con Navegadores     | La plataforma debe ser compatible con Chrome, Firefox, Edge y Safari (últimas 2 versiones). |
| RNF18   | Integración con LinkedIn           | Los candidatos deben poder importar su perfil desde LinkedIn API. |
| RNF19   | Exportación de Datos               | Las empresas deben poder exportar listados de postulantes en formato CSV o PDF. |

## Mantenimiento

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF20   | Código Modular y Documentado        | El código debe seguir el principio SOLID y Clean Code. La documentación del código y API debe estar disponible para desarrolladores. |
| RNF21   | Monitoreo y Logs                    | Se deben registrar todas las acciones críticas en logs con almacenamiento seguro. Se deben utilizar herramientas de monitoreo en tiempo real como Prometheus o New Relic. |
| RNF22   | Políticas de Actualización          | Las actualizaciones deben realizarse en horarios de bajo tráfico y con tiempos de inactividad menores a 5 minutos. Se debe notificar a los usuarios sobre las actualizaciones importantes. |



