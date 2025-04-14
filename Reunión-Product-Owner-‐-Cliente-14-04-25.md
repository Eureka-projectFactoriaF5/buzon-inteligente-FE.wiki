# 📝 Reunión Product Owner - Cliente

**Fecha:** 14/04/2025  
**Hora:** [Por especificar]  
**Lugar / Enlace:** Online  
**Asistentes:**  
- **Product Owners:** Ayelén Marcos, Alejandro Arias  
- **Scrum / Frontend:** Carlota  
- **Cliente:** Gonzalo (Eureka Vending)

---

## 🗂️ Objetivos de la Reunión

- [x] Revisar avances del proyecto  
- [x] Validar entregables o funcionalidades  
- [x] Recoger feedback del cliente  
- [x] Priorizar próximos pasos  

---

## 📌 Temas Tratados

### 1. Revisión de Entregables / Progreso
- Se mostró al cliente:
  - El sistema de registro con validaciones (le gusta).
  - El inicio de sesión y el cierre de sesión (le gusta, lo ve funcional y sencillo).
  - Prototipo en Figma de la versión desktop mostrando el flujo completo de la aplicación (buen feedback).
- También se le comentó que:
  - Esta semana se avanzará con la vista del locker, que le parece intuitiva y adecuada para el cliente final.

### 2. Dudas / Preguntas del Cliente
- **Cierre de sesión:** Pregunta sobre cómo se gestiona. Se le explicó que en la web hay un botón de logout sencillo.
- **Persistencia de sesión:** Tiene dudas sobre el uso de JSON Web Token (JWT).
- **Servidores para el despliegue:** Está pendiente de preguntar a un compañero y lo confirmará más adelante.

### 3. Feedback del Cliente
- Le gusta el diseño y funcionamiento por ser simple y claro.
- Comentó positivamente sobre la navegación y el flujo mostrado.
- Considera que el locker es intuitivo y útil.

---

## 🧠 Decisiones Tomadas

- Nomenclatura general: usar "credencial de acceso".
- Añadir una opción para redirigir al registro desde la parte inferior del login.
- En la vista "Mis paquetes", si no hay paquetes disponibles, mostrar un texto como: “No hay paquetes disponibles”.
- Al crear cuenta, que se genere automáticamente una credencial permanente alfanumérica (sin botón para generarla manualmente).
- Cada pedido debe tener un único nombre para todos los paquetes asociados, eliminando el campo para añadir más nombres.
- Añadir un enlace a "FAQ" en el footer (mini guía para el usuario).

---

## 📆 Próximos Pasos / Reunión

- **Logos:** El cliente entregará los logos hoy después de la reunión en formato PDF y PNG.
- **Siguientes reuniones:**
  - Miércoles 23 (presencial)
  - Viernes 25 (online, 11:45)
- Preparar avances del locker y resolver dudas sobre persistencia y despliegue.

---

## ✍️ Notas Adicionales
- El cliente dará confirmación futura sobre los servidores para deploy.
- Se valorará el diseño de la credencial automática y se implementará acorde al feedback.

