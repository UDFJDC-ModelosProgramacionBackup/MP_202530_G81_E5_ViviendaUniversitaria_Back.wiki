## 1. Detalle de HU13: Ver historial de estancias

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU13: Ver historial de estancias |
| **Criterios de aceptación** | * El sistema debe mostrar una lista de todas las estancias pasadas del estudiante, incluyendo **nombre de la vivienda**, **fechas de inicio y fin**, y **estado** (finalizada, cancelada, etc.).<br>* El estudiante debe poder **filtrar o buscar estancias** por fechas o nombre de vivienda.<br>* La información mostrada debe corresponder **únicamente al estudiante autenticado**.<br>* Si el estudiante no tiene estancias previas, el sistema debe mostrar un **mensaje informativo**. |

## 2. Detalle de HU14: Ver universidades cercanas

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU14: Ver universidades cercanas |
| **Criterios de aceptación** | * El sistema debe mostrar las **universidades ubicadas dentro de un radio determinado** (por ejemplo, 5 km) desde la vivienda seleccionada.<br>* Cada universidad listada debe incluir **nombre, dirección y distancia aproximada**.<br>* El **mapa o listado** debe actualizarse al seleccionar una vivienda diferente.<br>* Si no hay universidades cercanas dentro del rango, debe mostrarse un **mensaje indicando que no se encontraron resultados**. |

## 3. Detalle de HU15: Contactar propietario

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU15: Contactar propietario |
| **Criterios de aceptación** | * El estudiante debe poder **enviar un mensaje al propietario** desde la página de detalle de la vivienda.<br>* El sistema debe **confirmar el envío** del mensaje al propietario.<br>* El propietario debe **recibir la notificación o mensaje** con la información de contacto del estudiante.<br>* En caso de error en el envío, debe mostrarse un **mensaje indicando el fallo**. |





## 1. Detalle de HU16: Gestionar preferencias de búsqueda

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU16: Gestionar preferencias de búsqueda |
| **Criterios de aceptación** | * El usuario puede **guardar y actualizar** sus preferencias (precio, zona, tipo) y estas persisten asociadas a su cuenta.<br>* Al volver a la pantalla de búsqueda, los campos de filtro deben **mostrar los valores guardados** previamente.<br>* Debe existir un botón para **"Limpiar" o "Restablecer"** que borre las preferencias guardadas del usuario. |

## 2. Detalle de HU17: Ver viviendas recomendadas

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU17: Ver viviendas recomendadas |
| **Criterios de aceptación** | * La sección "Recomendaciones" debe mostrar únicamente viviendas que **coincidan con las preferencias** guardadas (HU16).<br>* Si el usuario **no tiene preferencias** guardadas, la sección debe mostrar un mensaje invitándolo a configurarlas (o mostrar un listado general).<br>* El listado de recomendaciones **se actualiza automáticamente** si el usuario modifica sus preferencias. |

### 3. Detalle de HU18: Recibir notificaciones

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU18: Recibir notificaciones |
| **Criterios de aceptación** | * El sistema **genera una notificación** cuando el usuario recibe un nuevo mensaje o cuando el estado de una de sus reservas cambia (ej. Aprobada/Rechazada).<br>* Un **indicador visual** (ej. un punto rojo en una campana) debe alertar al usuario sobre notificaciones nuevas no leídas.<br>* El panel de notificaciones lista los avisos en **orden cronológico inverso** (el más nuevo primero).<br>* Al hacer clic en una notificación, el usuario es **redirigido a la pantalla relevante** (chat, reserva) y la notificación se marca como "leída". |