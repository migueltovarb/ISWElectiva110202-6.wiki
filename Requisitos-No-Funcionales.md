

## Seguridad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF01   | Cifrado de Datos Sensibles          | Las contraseñas deben almacenarse con bcrypt o un algoritmo equivalente. Todos los datos de usuario deben ser transmitidos a través de HTTPS con TLS 1.2 o superior. |
| RNF02   | Autenticación y Autorización        | Implementación de doble autenticación (2FA) para administradores. Se debe utilizar JWT (JSON Web Token) o un sistema seguro de gestión de sesiones. |
| RNF03   | Protección Contra Ataques           | Se deben implementar firewalls y protección contra ataques DDoS. El sistema debe contar con protección contra inyección SQL, XSS y CSRF. |
| RNF04   | Cumplimiento de Normativas         | El sistema debe cumplir con GDPR para protección de datos y ISO 27001 en seguridad de la información. Los usuarios deben poder solicitar la eliminación de sus datos personales. |

## Escalabilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF05   | Escalabilidad Horizontal y Vertical | El sistema debe poder agregar más servidores en la nube en caso de aumento de usuarios. La arquitectura debe permitir balanceo de carga para distribuir tráfico. |
| RNF06   | Optimización de Consultas          | Se debe implementar caching para consultas frecuentes (ejemplo: búsquedas de empleo). El uso de la base de datos debe optimizarse con índices y consultas eficientes. |
| RNF07   | Microservicios                     | Si la carga crece, se debe dividir el sistema en microservicios para mejorar la escalabilidad. Cada módulo debe ser independiente y escalable según la demanda. |

## Rendimiento

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF08   | Tiempo de Respuesta                | Las páginas deben cargarse en menos de 2 segundos en condiciones normales. Las consultas de búsqueda y filtrado deben devolver resultados en menos de 1.5 segundos. |
| RNF09   | Manejo de Usuarios Concurrentes     | La plataforma debe soportar 1000 usuarios simultáneos sin degradación. Se debe realizar pruebas de carga para garantizar la estabilidad del sistema. |
| RNF10   | Uso de CDN                          | Se deben utilizar redes de distribución de contenido (CDN) para cargar imágenes y archivos estáticos más rápido. |

## Disponibilidad

| **ID**  | **Requisito No Funcional**            | **Descripción** |
|---------|--------------------------------------|----------------|
| RNF11   | Uptime del Sistema                 | La plataforma debe tener un 99.5% de disponibilidad en todo momento. En caso de fallos, el sistema debe recuperarse en menos de 30 minutos. |
| RNF12   | Respaldo y Recuperación            | Se deben realizar backups automáticos diarios de la base de datos. En caso de desastre, la plataforma debe restaurarse en menos de 1 hora. |
| RNF13   | Tolerancia a Fallos                | Si un servidor falla, otro debe asumir la carga automáticamente. Implementación de redundancia en servidores críticos. |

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

---

