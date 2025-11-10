## 1. Detalle de HU9: Ver comentarios de vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU9: Ver comentarios de vivienda |
| **Criterios de aceptación** | * El sistema debe mostrar una lista de comentarios y calificaciones de usuarios asociados a la vivienda seleccionada.<br>* Cada comentario debe incluir el nombre del usuario, fecha y puntuación.<br>* Debe mostrarse un promedio general de calificación basado en todos los comentarios.<br>* Si la vivienda no tiene comentarios, el sistema debe mostrar el mensaje “Esta vivienda aún no tiene comentarios”. |




## 2. Detalle de HU10: Ver sitios de interés cercanos
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU10: Ver sitios de interés cercanos |
| **Criterios de aceptación** | * El sistema debe mostrar un mapa o listado de sitios relevantes (supermercados, universidades, transporte, restaurantes, etc.) cerca de la vivienda seleccionada.<br>* Cada sitio debe incluir nombre, tipo, distancia y tiempo estimado de llegada a pie.<br>* Los sitios deben mostrarse con una imagen o ícono representativo.<br>* El usuario debe poder visualizar los sitios en un radio configurable (por ejemplo, 1 km).




## 3. Detalle de HU11: Reservar vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU11: Reservar vivienda |
| **Criterios de aceptación** | * El usuario debe poder seleccionar las fechas de inicio y fin de la reserva.<br>* El sistema debe validar que las fechas estén disponibles antes de confirmar la reserva.<br>* Al confirmar, debe generarse una notificación o comprobante de reserva con los datos de la vivienda y el período.<br>* Si las fechas ya están ocupadas, debe mostrarse un mensaje indicando la indisponibilidad.




## 4. Detalle de HU12: Ver ubicación en mapa
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU12: Ver ubicación en mapa |
| **Criterios de aceptación** | * El sistema debe mostrar un mapa interactivo con la ubicación exacta de la vivienda.<br>* El usuario debe poder hacer zoom y mover el mapa para explorar la zona.<br>* El marcador de la vivienda debe ser visible y claramente identificado.<br>*El mapa debe mostrar las calles y puntos de referencia cercanos para facilitar la orientación.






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