# Reglas de Negocio


## Reglas de Negocio - José Cucanchón

### Entidades

| Entidad | Método | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| Vivienda | Create | Los campos `propietario`, `dirección`, `ciudad` y `barrio` no pueden estar vacíos. | José Cucanchon |
| Vivienda | Create | Los valores de `precioMensual` y `areaMetrosCuadrados` deben ser numéricos y mayores a cero. | José Cucanchon |
| Vivienda | Create | Los campos `numeroHabitaciones` y `numeroBaños` deben tener un valor mínimo de 1. | José Cucanchon
| Vivienda | Create | El campo tipo debe especificar claramente el tipo de vivienda (ej: apartamento, casa, habitación). | José Cucanchon |
| Vivienda | Create | El campo `disponible` debe inicializarse siempre en true al momento de creación. | José Cucanchon |
| Vivienda | Update | El campo `precioMensual` puede modificarse, pero siempre debe mantenerse como un valor positivo. | José Cucanchon |
| Vivienda | Update | El campo `disponible` debe cambiar a false cuando la vivienda tenga un `estudiante` arrendatario activo. | José Cucanchon |
| Vivienda | Delete | Solo se permite eliminar una vivienda si su estado `disponible` es true (es decir, no está arrendada). | José Cucanchon |
| Servicio | Create | El campo `nombre` no puede estar vacío y debe ser único en el sistema. | José Cucanchon |
| Servicio | Create | El campo `categoria` debe especificar claramente la categoría a la que pertenece el servicio (ej: básico, adicional, seguridad). | José Cucanchon |
| Servicio | Create | El campo `descripcion` es opcional (null permitido), pero si se incluye no puede superar los 500 caracteres. | José Cucanchon |
| Servicio | Update | El campo `descripcion` puede modificarse libremente en cualquier momento. | José Cucanchon |
| Servicio | Update | El campo `icono` puede cambiar, asegurando que la nueva ruta o archivo de imagen sea válida y accesible. | José Cucanchon |
| Servicio | Delete | No se permite eliminar un Servicio si está asociado a alguna Vivienda. | José Cucanchon |
| Comentario | Create | El campo `contenido` no puede estar vacío ni compuesto únicamente por espacios en blanco. | José Cucanchon |
| Comentario | Create | El campo `calificacion` es obligatorio y debe encontrarse dentro de un rango válido (por ejemplo, de 1 a 5 estrellas). | José Cucanchon |
| Comentario | Create | El campo `fechaCreacion` debe asignarse automáticamente al momento de crear el comentario (@PrePersist). | José Cucanchon |
| Comentario | Create | La `vivienda` asociada al comentario debe existir en la base de datos y encontrarse activa. | José Cucanchon |
| Comentario | Create | El `autor` (Estudiante) del comentario debe existir y estar activo en el sistema. | José Cucanchon |
| Comentario | Create | Un Estudiante solo puede comentar si tuvo una Estancia completada en la Vivienda correspondiente. | José Cucanchon |
| Comentario | Update | El campo `contenido` puede modificarse, pero únicamente por el `autor` original del comentario. | José Cucanchon |
| Comentario | Update | El campo `calificacion` puede modificarse libremente por el autor. | José Cucanchon |
| Comentario | Update | El campo `fechaModificacion` debe actualizarse automáticamente cada vez que el comentario sea editado. | José Cucanchon |
| Comentario | Delete | Solo pueden eliminar el comentario: el autor original o un administrador del sistema. | José Cucanchon |
| Comentario | Delete | La Vivienda asociada al comentario debe seguir existiendo en el sistema. | José Cucanchon |
| Comentario | Delete | No se permite eliminar un comentario que tenga respuestas o interacciones de otros usuarios. | José Cucanchon |

### Asociaciones

| Asociación | Cardinalidad | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| Vivienda → Propietario | ManyToOne | Una `Vivienda` debe estar asociada a un `Propietario` existente en el sistema. | José Cucanchon |
| Vivienda → Servicio | ManyToMany | Una `Vivienda` puede estar asociada a múltiples `Servicios` (ej: agua, luz, internet). | José Cucanchon |
| Vivienda → Comentario | OneToMany | Una `Vivienda` puede tener múltiples `Comentarios` realizados por estudiantes. | José Cucanchon |
| Vivienda → Multimedia | OneToMany | Una `Vivienda` puede tener múltiples elementos de `Multimedia` (fotos). | José Cucanchon |
| Vivienda → Reserva | OneToMany | Una `Vivienda` puede tener múltiples `Reservas` asociadas. | José Cucanchon |
| Vivienda → Estancia | OneToMany | Una `Vivienda` puede tener múltiples `Estancias` (hospedajes activos o pasados). | José Cucanchon |
| Vivienda → UniversidadCerca | ManyToMany | Una `Vivienda` puede estar asociada a una o varias `UniversidadesCercanas`. | José Cucanchon |
| Vivienda → SitioInteres | ManyToMany | Una `Vivienda` puede estar asociada a múltiples `SitiosDeInterés` (supermercados, transporte, etc.). | José Cucanchon |
| Servicio → Vivienda | ManyToMany | Es la relación inversa de Vivienda → Servicio. | José Cucanchon |
| Servicio → Vivienda | ManyToMany | Al crear un `Servicio`, la lista de `Viviendas` asociadas debe inicializarse vacía. | José Cucanchon |
| Servicio → Vivienda | ManyToMany | No se puede crear un `Servicio` directamente asociado a una o más Viviendas: la asociación debe hacerse posteriormente. | José Cucanchon |
| Comentario → Vivienda | ManyToOne | Cada `Comentario` debe estar asociado a una `Vivienda` existente y activa. | José Cucanchon |
| Comentario → Estudiante | ManyToOne | Cada `Comentario` debe tener un `Autor` (Estudiante) válido y activo. | José Cucanchon |
| Comentario → Estudiante | ManyToOne | El `Autor` solo puede comentar una `vivienda` en la que haya tenido al menos una `Estancia` completada. | José Cucanchon |

---

## Reglas de Negocio - Tomás Gutiérrez

### Entidades

| Entidad/Asociación | Método | Regla | Responsable |
|-------------------|--------|-------|-------------|
| **Propietario** | Create | No se puede crear un propietario con un documento ya registrado en el sistema | Tomás Gutiérrez |
| Propietario | Create | El email debe ser único y tener un formato válido | Tomás Gutiérrez |
| Propietario | Create | El nombre y apellido no pueden estar vacíos ni contener solo espacios | Tomás Gutiérrez |
| Propietario | Create | El número de teléfono debe tener entre 7 y 15 dígitos | Tomás Gutiérrez |
| Propietario | Update | No se puede modificar el documento de identidad una vez registrado | Tomás Gutiérrez |
| Propietario | Delete | No se puede eliminar un propietario si tiene viviendas publicadas activas | Tomás Gutiérrez |
| **Universidad** (Vivienda) | Create | No se puede crear una vivienda sin asignar un propietario válido | Tomás Gutiérrez |
| Universidad | Create | El precio mensual debe ser mayor a cero | Tomás Gutiérrez |
| Universidad | Create | La dirección y ciudad son campos obligatorios | Tomás Gutiérrez |
| Universidad | Create | El número de habitaciones y baños debe ser mayor a cero | Tomás Gutiérrez |
| Universidad | Create | El área en metros cuadrados debe ser un valor positivo | Tomás Gutiérrez |
| Universidad | Update | No se puede cambiar el propietario si la vivienda tiene solicitudes pendientes | Tomás Gutiérrez |
| Universidad | Update | Una vivienda solo puede marcarse como no disponible si no tiene reservas activas | Tomás Gutiérrez |
| Universidad | Delete | No se puede eliminar una vivienda que tiene archivos multimedia asociados sin eliminar primero los archivos | Tomás Gutiérrez |
| **Multimedia** | Create | No se puede crear multimedia sin una vivienda asociada válida | Tomás Gutiérrez |
| Multimedia | Create | La URL del archivo no puede estar vacía y debe tener un formato válido | Tomás Gutiérrez |
| Multimedia | Create | Solo puede existir una imagen marcada como portada por vivienda | Tomás Gutiérrez |
| Multimedia | Create | El tipo de archivo debe ser uno de los permitidos: IMAGEN, VIDEO, DOCUMENTO | Tomás Gutiérrez |
| Multimedia | Update | No se puede cambiar la vivienda asociada una vez creado el archivo multimedia | Tomás Gutiérrez |
| Multimedia | Delete | Al eliminar todos los archivos multimedia de una vivienda, se debe asignar automáticamente una nueva portada | Tomás Gutiérrez |

### Asociaciones

| Entidad/Asociación | Método | Regla | Responsable |
|-------------------|--------|-------|-------------|
| Propietario - Universidad | Create | Un propietario puede tener múltiples viviendas, pero cada vivienda solo puede tener un propietario | Tomás Gutiérrez |
| Universidad - Multimedia | Create | Una vivienda debe tener al menos una imagen para poder ser publicada | Tomás Gutiérrez |
| Universidad - Multimedia | Delete | Al eliminar una vivienda se eliminan automáticamente todos sus archivos multimedia (cascade) | Tomás Gutiérrez |

### Reglas de Integridad Referencial

| Entidad/Asociación | Método | Regla | Responsable |
|-------------------|--------|-------|-------------|
| Propietario | Consulta | Antes de asignar un propietario a una vivienda, se debe verificar que el propietario existe en la base de datos | Tomás Gutiérrez |
| Universidad | Consulta | Antes de crear multimedia, se debe verificar que la vivienda existe y está activa | Tomás Gutiérrez |
| Multimedia | Update | El orden de visualización debe ser único para cada vivienda (no puede haber dos archivos con el mismo orden) | Tomás Gutiérrez |

---

## Reglas de Negocio - Santiago Vargas

### Entidades

| Entidad | Método | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| **PreferenciaEstudiante** | Create | El `precioMaximo` debe ser un valor numérico positivo. | Santiago Vargas |
| PreferenciaEstudiante | Create | El campo `tipoVivienda` no puede ser nulo o vacío. | Santiago Vargas |
| PreferenciaEstudiante | Update | El `precioMaximo`, si se modifica, debe seguir siendo un valor positivo. | Santiago Vargas |
| **Transaccion** | Create | El `monto` de la transacción debe ser mayor que cero. | Santiago Vargas |
| Transaccion | Create | El `metodoPago` y el `estado` inicial no pueden ser nulos o vacíos. | Santiago Vargas |
| Transaccion | Create | La `fechaTransaccion` se debe registrar automáticamente con la fecha y hora actuales. | Santiago Vargas |
| Transaccion | Update | El `estado` solo puede cambiar a valores válidos (ej: de "Pendiente" a "Completada" o "Fallida"). | Santiago Vargas |
| Transaccion | Update | No se permite modificar el `monto` de una transacción ya creada. | Santiago Vargas |
| Transaccion | Delete | Las transacciones no se pueden eliminar para mantener un historial de pagos. | Santiago Vargas |
| **Notificacion** | Create | El `mensaje` de la notificación no puede ser nulo o vacío. | Santiago Vargas |
| Notificacion | Create | El estado `leida` debe inicializarse siempre en `false`. | Santiago Vargas |
| Notificacion | Create | La `fechaEnvio` debe registrarse automáticamente al momento de la creación. | Santiago Vargas |
| Notificacion | Update | Solo se permite modificar el estado `leida` (de `false` a `true`). | Santiago Vargas |
| Notificacion | Update | No se puede modificar el `mensaje` de una notificación ya enviada. | Santiago Vargas |
| Notificacion | Delete | Un usuario puede eliminar sus propias notificaciones (borrado lógico o físico). | Santiago Vargas |

### Asociaciones

| Asociación | Cardinalidad | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| Estudiante → PreferenciaEstudiante | OneToOne | Al crear `PreferenciaEstudiante`, debe asociarse a un `Estudiante` que exista en el sistema. | Santiago Vargas |
| Estudiante → PreferenciaEstudiante | OneToOne | Un `Estudiante` no puede tener más de un perfil de `PreferenciaEstudiante`. Se debe rechazar la creación si el estudiante ya tiene uno. | Santiago Vargas |
| Estudiante → PreferenciaEstudiante | OneToOne | No se puede cambiar el `Estudiante` asociado a un perfil de preferencias una vez ha sido creado. | Santiago Vargas |
| Estancia → Transaccion | OneToMany | Una `Transaccion` debe estar obligatoriamente asociada a una `Estancia` existente. | Santiago Vargas |
| Estancia → Transaccion | OneToMany | No se puede cambiar la `Estancia` de una `Transaccion` después de su creación. | Santiago Vargas |
| Estancia → Transaccion | OneToMany | Si se elimina una `Estancia`, las transacciones asociadas deben conservarse para el historial. | Santiago Vargas |
| Estudiante → Notificacion | OneToMany | Una `Notificacion` debe estar asociada a un `Estudiante` (destinatario) válido y existente. | Santiago Vargas |
| Estudiante → Notificacion | OneToMany | No se puede cambiar el destinatario de una `Notificacion` después de haber sido enviada. | Santiago Vargas |

---

## Reglas de Negocio - Ian Sandoval

| Entidad/Asociación | Método | Regla | Responsable |
|:------------------------------------:|:----------:|:------------------------------------------------------------------------------:|:-----------------------------:|
| **UniversidadCerca** | Crear | nombre obligatorio (no nulo/ni en blanco, <= 150 chars) | Ian Nicolás Sandoval Martínez |
| UniversidadCerca | Crear | nombre debe ser único (no existe otra UniversidadCerca con el mismo nombre) | Ian Nicolás Sandoval Martínez |
| UniversidadCerca | Actualizar | No permitir cambiar nombre a uno que ya existe en otra UniversidadCerca | Ian Nicolás Sandoval Martínez |
| UniversidadCerca | Eliminar | Prohibido eliminar si tiene Viviendas asociadas (count > 0) | Ian Nicolás Sandoval Martínez |
| UniversidadCerca | Eliminar | Prohibido eliminar si existen Estancias indirectas a través de sus Viviendas | Ian Nicolás Sandoval Martínez |
| **Estancia** | Crear | estudianteArrendador y viviendaArrendada obligatorios (referencias existentes) | Ian Nicolás Sandoval Martínez |
| Estancia | Crear | tiempoEstancia >= 1 (opcional: <= 36 meses) | Ian Nicolás Sandoval Martínez |
| Estancia | Crear | la Vivienda debe estar disponible | Ian Nicolás Sandoval Martínez |
| Estancia | Actualizar | No se permite cambiar viviendaArrendada si ya tiene Contrato asociado | Ian Nicolás Sandoval Martínez |
| Estancia | Actualizar | Mantener tiempoEstancia >= 1 | Ian Nicolás Sandoval Martínez |
| Estancia | Eliminar | Prohibido eliminar si existe Contrato asociado | Ian Nicolás Sandoval Martínez |
| **Contrato** | Crear | codigo obligatorio (no nulo/ni en blanco, <= 50 chars) | Ian Nicolás Sandoval Martínez |
| Contrato | Crear | codigo único (no hay contratos con el mismo codigo) | Ian Nicolás Sandoval Martínez |
| Contrato | Crear | estancia obligatoria y sin otro contrato existente (1:1) | Ian Nicolás Sandoval Martínez |
| Contrato | Crear | fechaInicio y fechaFin obligatorias; fechaFin > fechaInicio | Ian Nicolás Sandoval Martínez |
| Contrato | Crear | montoTotal >= 0 (0 en caso de subsidio u otra ayuda) | Ian Nicolás Sandoval Martínez |
| Contrato | Actualizar | No permitir cambiar estancia del contrato una vez creado | Ian Nicolás Sandoval Martínez |
| Contrato | Actualizar | Mantener codigo único y las reglas temporales | Ian Nicolás Sandoval Martínez |
| Contrato | Eliminar | No eliminar contratos vigentes (fechaFin >= hoy) | Ian Nicolás Sandoval Martínez |

### Asociaciones

| Asociación | Método | Regla | Responsable |
|:------------------------------------:|:----------:|:------------------------------------------------------------------------------:|:-----------------------------:|
| Estancia – Contrato | Crear | Garantizar cardinalidad: una Estancia no puede tener más de un Contrato | Ian Nicolás Sandoval Martínez |
| Estancia – Contrato | Eliminar | Si se elimina Estancia, primero anular/eliminar su Contrato | Ian Nicolás Sandoval Martínez |
| UniversidadCerca – Vivienda | Crear | Vivienda.universidadCerca debe apuntar a una UniversidadCerca existente | Ian Nicolás Sandoval Martínez |

---

## Reglas de Negocio - José Ramírez

### Entidades

| Entidad | Método | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| **Reserva** | Create | Las fechas fechaInicio y fechaFin son obligatorias, y fechaFin debe ser posterior a fechaInicio. | José Ramírez |
| Reserva | Create | El campo estado debe inicializarse con el valor "Pendiente". | José Ramírez |
| Reserva | Create | La reserva debe asociarse a un Estudiante existente en el sistema. | José Ramírez |
| Reserva | Update | Solo se permite modificar el campo estado, con valores válidos: "Pendiente", "Confirmada", "Cancelada". | José Ramírez |
| Reserva | Update | No se puede cambiar el Estudiante asociado una vez creada la reserva. | José Ramírez |
| Reserva | Delete | Una reserva solo puede eliminarse si su estado es "Pendiente". Las reservas confirmadas o canceladas deben conservarse para el historial. | José Ramírez |
| **SitioInteres** | Create | El campo nombre no puede ser nulo ni vacío. | José Ramírez |
| SitioInteres | Create | El campo ubicacion debe contener una dirección o coordenada válida. | José Ramírez |
| SitioInteres | Create | El campo tiempoCaminando debe ser un valor numérico positivo (en minutos). | José Ramírez |
| SitioInteres | Update | Solo se pueden modificar los campos foto y tiempoCaminando. Los campos nombre y ubicacion deben mantenerse inalterados. | José Ramírez |
| SitioInteres | Delete | Si se elimina un SitioInteres, no debe afectar la existencia de la Vivienda asociada. | José Ramírez |

### Asociaciones

| Asociación | Cardinalidad | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| Estudiante → Reserva | OneToMany | Un Estudiante puede tener varias Reservas, pero cada Reserva pertenece a un solo Estudiante. | José Ramírez |
| Estudiante → Reserva | OneToMany | No se puede reasignar una Reserva a otro Estudiante después de su creación. | José Ramírez |
| Estudiante → Reserva | OneToMany | Si un Estudiante se elimina, las Reservas asociadas deben eliminarse o marcarse como inactivas. | José Ramírez |
| Vivienda → SitioInteres | ManyToMany | Una vivienda puede tener múltiples sitios de interés cercanos, y un sitio puede estar relacionado con múltiples viviendas. | José Ramírez |
| Vivienda → SitioInteres | ManyToMany | Si una Vivienda se elimina, los SitioInteres asociados deben eliminarse o reasignarse según las reglas del negocio. | José Ramírez |