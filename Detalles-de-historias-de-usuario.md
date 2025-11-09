### 1. Detalle de HU16: Gestionar preferencias de búsqueda

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU16: Gestionar preferencias de búsqueda |
| **Resumen de la historia de usuario** | Como estudiante quiero guardar mis preferencias de búsqueda (precio máximo, zona, tipo de vivienda) para futuras consultas. |
| **Criterios de aceptación** | * El usuario puede **guardar y actualizar** sus preferencias (precio, zona, tipo) y estas persisten asociadas a su cuenta.<br>* Al volver a la pantalla de búsqueda, los campos de filtro deben **mostrar los valores guardados** previamente.<br>* Debe existir un botón para **"Limpiar" o "Restablecer"** que borre las preferencias guardadas del usuario. |

---

### 2. Detalle de HU17: Ver viviendas recomendadas

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU17: Ver viviendas recomendadas |
| **Resumen de la historia de usuario** | Como estudiante quiero ver viviendas recomendadas según mis preferencias para facilitar mi búsqueda. |
| **Criterios de aceptación** | * La sección "Recomendaciones" debe mostrar únicamente viviendas que **coincidan con las preferencias** guardadas (HU16).<br>* Si el usuario **no tiene preferencias** guardadas, la sección debe mostrar un mensaje invitándolo a configurarlas (o mostrar un listado general).<br>* El listado de recomendaciones **se actualiza automáticamente** si el usuario modifica sus preferencias. |

---

### 3. Detalle de HU18: Recibir notificaciones

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU18: Recibir notificaciones |
| **Resumen de la historia de usuario** | Como usuario quiero recibir notificaciones sobre reservas, mensajes o actualizaciones relevantes para estar informado. |
| **Criterios de aceptación** | * El sistema **genera una notificación** cuando el usuario recibe un nuevo mensaje o cuando el estado de una de sus reservas cambia (ej. Aprobada/Rechazada).<br>* Un **indicador visual** (ej. un punto rojo en una campana) debe alertar al usuario sobre notificaciones nuevas no leídas.<br>* El panel de notificaciones lista los avisos en **orden cronológico inverso** (el más nuevo primero).<br>* Al hacer clic en una notificación, el usuario es **redirigido a la pantalla relevante** (chat, reserva) y la notificación se marca como "leída". |