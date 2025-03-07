# Requisito No Funcional: RNF01

## 📌 ID: RNF01 | 🛡️ Seguridad | 🔢 Versión: 1.0

---

### 📖 Descripción  
Un atacante intenta acceder a una cuenta de usuario sin autorización.

---

## 📝 Detalles del Requisito  

| **Fuente**  | **Estímulo**  | **Artefacto**  | **Ambiente**  |
|------------|-------------|---------------|--------------|
| Un atacante intenta acceder a una cuenta de usuario sin autorización. | Se realizan 5 intentos fallidos de inicio de sesión en menos de un minuto. | Módulo de autenticación y control de acceso. | Condiciones normales de operación. |

---

## 🔄 Respuesta del Sistema  

| **Respuesta**  | **Medida de la Respuesta**  |
|--------------|---------------------------|
| El sistema bloquea la cuenta temporalmente y envía una notificación al usuario. | La cuenta permanece bloqueada durante 5 minutos y se genera una alerta en los logs. |

---

🔹 **Notas adicionales:** Puedes modificar el diseño en GitHub usando `HTML` dentro del `Markdown` para un mejor estilo si es necesario.
