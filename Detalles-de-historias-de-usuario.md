## 1. Detalle de HU9: Ver comentarios de vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU9: Ver comentarios de vivienda |
| **Criterios de aceptación** | * El sistema debe mostrar una lista de comentarios y calificaciones de usuarios asociados a la vivienda seleccionada.<br>* Cada comentario debe incluir el nombre del usuario, fecha y puntuación.<br>* Debe mostrarse un promedio general de calificación basado en todos los comentarios.<br>* Si la vivienda no tiene comentarios, el sistema debe mostrar el mensaje “Esta vivienda aún no tiene comentarios”. |
| Mockups |<img width="502" height="300" alt="image" src="https://github.com/user-attachments/assets/dc78552d-f086-4518-927c-8e837d9692a1" /> |





## 2. Detalle de HU10: Ver sitios de interés cercanos
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU10: Ver sitios de interés cercanos |
| **Criterios de aceptación** | * El sistema debe mostrar un mapa o listado de sitios relevantes (supermercados, universidades, transporte, restaurantes, etc.) cerca de la vivienda seleccionada.<br>* Cada sitio debe incluir nombre, tipo, distancia y tiempo estimado de llegada a pie.<br>* Los sitios deben mostrarse con una imagen o ícono representativo.<br>* El usuario debe poder visualizar los sitios en un radio configurable (por ejemplo, 1 km).
| Mockups |<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/657537cc-815c-412f-88a5-7c5f39b59128" /> |



## 3. Detalle de HU11: Reservar vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU11: Reservar vivienda |
| **Criterios de aceptación** | * El usuario debe poder seleccionar las fechas de inicio y fin de la reserva.<br>* El sistema debe validar que las fechas estén disponibles antes de confirmar la reserva.<br>* Al confirmar, debe generarse una notificación o comprobante de reserva con los datos de la vivienda y el período.<br>* Si las fechas ya están ocupadas, debe mostrarse un mensaje indicando la indisponibilidad.
| Mockups |<img width="325" height="236" alt="image" src="https://github.com/user-attachments/assets/a9a57174-232f-4f3d-bd37-b6294b95178f" />|



## 4. Detalle de HU12: Ver ubicación en mapa
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU12: Ver ubicación en mapa |
| **Criterios de aceptación** | * El sistema debe mostrar un mapa interactivo con la ubicación exacta de la vivienda.<br>* El usuario debe poder hacer zoom y mover el mapa para explorar la zona.<br>* El marcador de la vivienda debe ser visible y claramente identificado.<br>*El mapa debe mostrar las calles y puntos de referencia cercanos para facilitar la orientación.
| Mockups |<img width="505" height="340" alt="image" src="https://github.com/user-attachments/assets/6a22d5bc-72ef-4214-a714-5841a72f1ac0" />|





## 1. Detalle de HU13: Ver historial de estancias

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU13: Ver historial de estancias |
| **Criterios de aceptación** | * El sistema debe mostrar una lista de todas las estancias pasadas del estudiante, incluyendo **nombre de la vivienda**, **fechas de inicio y fin**, y **estado** (finalizada, cancelada, etc.).<br>* El estudiante debe poder **filtrar o buscar estancias** por fechas o nombre de vivienda.<br>* La información mostrada debe corresponder **únicamente al estudiante autenticado**.<br>* Si el estudiante no tiene estancias previas, el sistema debe mostrar un **mensaje informativo**. |
| Mockups | <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/137be0cc-c40d-4d3d-84a4-43715a6dd092" />|



## 2. Detalle de HU14: Ver universidades cercanas

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU14: Ver universidades cercanas |
| **Criterios de aceptación** | * El sistema debe mostrar las **universidades ubicadas dentro de un radio determinado** (por ejemplo, 5 km) desde la vivienda seleccionada.<br>* Cada universidad listada debe incluir **nombre, dirección y distancia aproximada**.<br>* El **mapa o listado** debe actualizarse al seleccionar una vivienda diferente.<br>* Si no hay universidades cercanas dentro del rango, debe mostrarse un **mensaje indicando que no se encontraron resultados**. |
| Mockups | <img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/290c32f1-20ca-4f21-bba1-e0a0153f72f5" /> |

## 3. Detalle de HU15: Contactar propietario

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU15: Contactar propietario |
| **Criterios de aceptación** | * El estudiante debe poder **enviar un mensaje al propietario** desde la página de detalle de la vivienda.<br>* El sistema debe **confirmar el envío** del mensaje al propietario.<br>* El propietario debe **recibir la notificación o mensaje** con la información de contacto del estudiante.<br>* En caso de error en el envío, debe mostrarse un **mensaje indicando el fallo**. |
| Mockups | <img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/8048dab8-d708-4c8c-a68c-e35abd6bc69c" /> |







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


## 1. Detalle de HU01: Registro de propietario

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU01: Registro de propietario |
| **Criterios de aceptación** | * El sistema debe permitir al propietario registrarse mediante un formulario que incluya: nombre completo, correo electrónico, teléfono, documento de identidad y contraseña.<br>* El correo electrónico debe ser único y validarse mediante un enlace de confirmación enviado al correo.<br>* La contraseña debe cumplir requisitos mínimos de seguridad (mínimo 8 caracteres, al menos una mayúscula, un número y un carácter especial).<br>* El sistema debe validar que el documento de identidad no esté registrado previamente.<br>* Al completar el registro exitosamente, el usuario debe ser redirigido a su panel de propietario.<br>* Si el correo ya está registrado, debe mostrarse el mensaje "Este correo electrónico ya está en uso". |

## 2. Detalle de HU02: Publicar vivienda

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU02: Publicar vivienda |
| **Criterios de aceptación** | * El propietario debe poder ingresar la siguiente información obligatoria: título, descripción, dirección completa, tipo de vivienda (apartamento, casa, habitación), número de habitaciones, número de baños, área en m², precio mensual y disponibilidad.<br>* El sistema debe validar que todos los campos obligatorios estén completos antes de permitir la publicación.<br>* La dirección ingresada debe ser validada y convertida en coordenadas para su visualización en mapa.<br>* El precio debe ser un valor numérico positivo y mostrarse en formato de moneda local.<br>* Al publicar exitosamente, debe mostrarse un mensaje de confirmación "Vivienda publicada con éxito" y redirigir al listado de viviendas del propietario.<br>* El sistema debe asignar automáticamente un estado "Activa" a la vivienda recién publicada. |

## 3. Detalle de HU03: Agregar galería de fotos

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU03: Agregar galería de fotos |
| **Criterios de aceptación** | * El propietario debe poder cargar un mínimo de 3 fotos y un máximo de 15 fotos por vivienda.<br>* Las imágenes deben estar en formato JPG, PNG o WEBP con un tamaño máximo de 5MB por imagen.<br>* El sistema debe permitir establecer una foto como imagen principal de la vivienda.<br>* Las fotos deben mostrarse en forma de miniatura con opción de previsualización antes de confirmar la carga.<br>* El propietario debe poder eliminar o reordenar las fotos después de subirlas.<br>* Si una imagen no cumple con los requisitos de formato o tamaño, debe mostrarse un mensaje de error específico indicando el problema.<br>* El sistema debe comprimir automáticamente las imágenes para optimizar el rendimiento sin perder calidad visual significativa. |

## 4. Detalle de HU04: Gestionar mis viviendas publicadas

| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU04: Gestionar mis viviendas publicadas |
| **Criterios de aceptación** | * El sistema debe mostrar un listado completo de todas las viviendas publicadas por el propietario, incluyendo: imagen principal, título, dirección, precio y estado (Activa/Inactiva).<br>* Cada vivienda debe tener botones de acción visibles para: Ver, Editar, Activar/Desactivar y Eliminar.<br>* Al hacer clic en "Editar", el sistema debe cargar un formulario prellenado con toda la información actual de la vivienda permitiendo modificarla.<br>* Al desactivar una vivienda, esta debe dejar de mostrarse en las búsquedas de estudiantes pero permanecer en el listado del propietario.<br>* Al eliminar una vivienda, debe mostrarse un mensaje de confirmación "¿Está seguro de eliminar esta vivienda? Esta acción no se puede deshacer".<br>* El sistema debe mostrar el número total de viviendas publicadas y cuántas están activas.<br>* Debe incluirse un buscador interno para filtrar las viviendas del propietario por título o dirección. |

## 1. Detalle de HU05: Gestionar servicios de vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU05: Gestionar servicios de vivienda |
| **Resumen** | Como propietario quiero agregar/editar servicios incluidos en la vivienda para informar las comodidades disponibles |
| **Criterios de aceptación** | * El propietario puede **seleccionar múltiples servicios** de una lista organizada por categorías (BASICO, CONECTIVIDAD, MOBILIARIO, SEGURIDAD, RECREACION, ADICIONAL).<br>* Los servicios ya asociados a la vivienda deben aparecer **pre-seleccionados** al entrar a la pantalla de edición.<br>* Al **guardar los cambios**, el sistema actualiza los servicios asociados y muestra un mensaje de confirmación "Servicios actualizados correctamente".<br>* El sistema debe **validar** que al menos un servicio básico (Agua, Luz o Gas) esté seleccionado antes de permitir guardar.<br>* Cada servicio debe mostrarse con su **icono y descripción** para facilitar la identificación. |

## 2. Detalle de HU06: Ver detalle de vivienda
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU06: Ver detalle de vivienda |
| **Resumen** | Como estudiante quiero ver toda la información detallada de una vivienda para evaluar si me interesa |
| **Criterios de aceptación** | * La página de detalle debe mostrar **toda la información básica**: dirección completa, ciudad, barrio, precio mensual, tipo de vivienda, número de habitaciones, baños, área en m² y descripción.<br>* Debe incluir una **galería de imágenes/videos** navegable con botones de anterior/siguiente y miniaturas.<br>* La sección de **servicios incluidos** muestra todos los servicios organizados por categorías con sus iconos.<br>* Debe mostrar el **promedio de calificación** (en estrellas), número total de reseñas y una lista de los comentarios más recientes con autor, fecha y contenido.<br>* Debe incluir información de **ubicación**: universidad más cercana y distancia aproximada.<br>* Si la vivienda **no está disponible**, debe mostrar un banner destacado y ocultar las opciones de contacto.<br>* El diseño debe ser **responsive** y adaptarse correctamente a móvil, tablet y desktop. |

## 3. Detalle de HU07: Buscar viviendas por filtros
| Elemento | Descripción |
| :--- | :--- |
| **Nombre de la historia de usuario** | HU07: Buscar viviendas por filtros |
| **Resumen** | Como estudiante quiero filtrar viviendas por universidad cercana, precio, tamaño y servicios para encontrar opciones que se ajusten a mis necesidades |
| **Criterios de aceptación** | * El usuario debe poder **filtrar simultáneamente** por: universidad cercana, rango de precio (mínimo-máximo), área en m² (mínimo-máximo), número de habitaciones, y servicios incluidos.<br>* Los resultados deben **actualizarse dinámicamente** al aplicar o modificar cualquier filtro, mostrando solo viviendas disponibles que cumplan todos los criterios.<br>* Si **no hay resultados** que coincidan con los filtros seleccionados, debe mostrarse un mensaje "No se encontraron viviendas que coincidan con tu búsqueda".<br>* Debe existir un botón **"Limpiar filtros"** que restablezca todos los campos a sus valores por defecto y muestre todas las viviendas disponibles.<br>* Los filtros de servicios deben mostrarse **organizados por categorías** y permitir selección múltiple mediante checkboxes.<br>* El contador de resultados debe mostrar **"X viviendas encontradas"** y actualizarse en tiempo real al modificar filtros. |