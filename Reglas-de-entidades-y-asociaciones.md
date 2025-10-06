# Reglas de Negocio - Santiago Vargas

### Entidades

| Entidad | Método | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| **PreferenciaEstudiante** | **Create** | El `precioMaximo` debe ser un valor numérico positivo. | Santiago Vargas |
| | | El campo `tipoVivienda` no puede ser nulo o vacío. | Santiago Vargas |
| | **Update** | El `precioMaximo`, si se modifica, debe seguir siendo un valor positivo. | Santiago Vargas |
| **Transaccion** | **Create** | El `monto` de la transacción debe ser mayor que cero. | Santiago Vargas |
| | | El `metodoPago` y el `estado` inicial no pueden ser nulos o vacíos. | Santiago Vargas |
| | | La `fechaTransaccion` se debe registrar automáticamente con la fecha y hora actuales. | Santiago Vargas |
| | **Update** | El `estado` solo puede cambiar a valores válidos (ej: de "Pendiente" a "Completada" o "Fallida"). | Santiago Vargas |
| | | No se permite modificar el `monto` de una transacción ya creada. | Santiago Vargas |
| | **Delete** | Las transacciones no se pueden eliminar para mantener un historial de pagos. | Santiago Vargas |
| **Notificacion** | **Create** | El `mensaje` de la notificación no puede ser nulo o vacío. | Santiago Vargas |
| | | El estado `leida` debe inicializarse siempre en `false`. | Santiago Vargas |
| | | La `fechaEnvio` debe registrarse automáticamente al momento de la creación. | Santiago Vargas |
| | **Update** | Solo se permite modificar el estado `leida` (de `false` a `true`). | Santiago Vargas |
| | | No se puede modificar el `mensaje` de una notificación ya enviada. | Santiago Vargas |
| | **Delete** | Un usuario puede eliminar sus propias notificaciones (borrado lógico o físico). | Santiago Vargas |

### Asociaciones

| Asociación | Cardinalidad | Regla | Responsable |
| :--- | :--- | :--- | :--- |
| **Estudiante -> PreferenciaEstudiante** | `OneToOne` | Al crear `PreferenciaEstudiante`, debe asociarse a un `Estudiante` que exista en el sistema. | Santiago Vargas |
| | | Un `Estudiante` no puede tener más de un perfil de `PreferenciaEstudiante`. Se debe rechazar la creación si el estudiante ya tiene uno. | Santiago Vargas |
| | | No se puede cambiar el `Estudiante` asociado a un perfil de preferencias una vez ha sido creado. | Santiago Vargas |
| **Estancia -> Transaccion** | `OneToMany` | Una `Transaccion` debe estar obligatoriamente asociada a una `Estancia` existente. | Santiago Vargas |
| | | No se puede cambiar la `Estancia` de una `Transaccion` después de su creación. | Santiago Vargas |
| | | Si se elimina una `Estancia`, las transacciones asociadas deben conservarse para el historial. | Santiago Vargas |
| **Estudiante -> Notificacion** | `OneToMany` | Una `Notificacion` debe estar asociada a un `Estudiante` (destinatario) válido y existente. | Santiago Vargas |
| | | No se puede cambiar el destinatario de una `Notificacion` después de haber sido enviada. | Santiago Vargas |


# Reglas de Negocio - Ian Sandoval


|          Entidad/asociación          |   Método   |                                      Regla                                     |          Responsable          |
|:------------------------------------:|:----------:|:------------------------------------------------------------------------------:|:-----------------------------:|
| UniversidadCerca                     | Crear      | nombre obligatorio (no nulo/ni en blanco, <= 150 chars)                        | Ian Nicolás Sandoval Martínez |
| UniversidadCerca                     | Crear      | nombre debe ser único (no existe otra UniversidadCerca con el mismo nombre)    | Ian Nicolás Sandoval Martínez |
| UniversidadCerca                     | Actualizar | No permitir cambiar nombre a uno que ya existe en otra UniversidadCerca        | Ian Nicolás Sandoval Martínez |
| UniversidadCerca                     | Eliminar   | Prohibido eliminar si tiene Viviendas asociadas (count > 0)                    | Ian Nicolás Sandoval Martínez |
| UniversidadCerca                     | Eliminar   | Prohibido eliminar si existen Estancias indirectas a través de sus Viviendas   | Ian Nicolás Sandoval Martínez |
| Estancia                             | Crear      | estudianteArrendador y viviendaArrendada obligatorios (referencias existentes) | Ian Nicolás Sandoval Martínez |
| Estancia                             | Crear      | tiempoEstancia >= 1 (opcional: <= 36 meses)                                    | Ian Nicolás Sandoval Martínez |
| Estancia                             | Crear      | la Vivienda debe estar disponible                                              | Ian Nicolás Sandoval Martínez |
| Estancia                             | Actualizar | No se permite cambiar viviendaArrendada si ya tiene Contrato asociado          | Ian Nicolás Sandoval Martínez |
| Estancia                             | Actualizar | Mantener tiempoEstancia >= 1                                                   | Ian Nicolás Sandoval Martínez |
| Estancia                             | Eliminar   | Prohibido eliminar si existe Contrato asociado                                 | Ian Nicolás Sandoval Martínez |
| Contrato                             | Crear      | codigo obligatorio (no nulo/ni en blanco, <= 50 chars)                         | Ian Nicolás Sandoval Martínez |
| Contrato                             | Crear      | codigo único (no hay contratos con el mismo codigo)                            | Ian Nicolás Sandoval Martínez |
| Contrato                             | Crear      | estancia obligatoria y sin otro contrato existente (1:1)                       | Ian Nicolás Sandoval Martínez |
| Contrato                             | Crear      | fechaInicio y fechaFin obligatorias; fechaFin > fechaInicio                    | Ian Nicolás Sandoval Martínez |
| Contrato                             | Crear      | montoTotal >= 0 ( 0 en caso de subsidio u otra ayuda)                          | Ian Nicolás Sandoval Martínez |
| Contrato                             | Actualizar | No permitir cambiar estancia del contrato una vez creado                       | Ian Nicolás Sandoval Martínez |
| Contrato                             | Actualizar | Mantener codigo único y las reglas temporales                                  | Ian Nicolás Sandoval Martínez |
| Contrato                             | Eliminar   | No eliminar contratos vigentes (fechaFin >= hoy)                               | Ian Nicolás Sandoval Martínez |
| Asociación Estancia–Contrato         | Crear      | Garantizar cardinalidad: una Estancia no puede tener más de un Contrato        | Ian Nicolás Sandoval Martínez |
| Asociación Estancia–Contrato         | Eliminar   | Si se elimina Estancia, primero anular/eliminar su Contrato                    | Ian Nicolás Sandoval Martínez |
| Asociación UniversidadCerca–Vivienda | Crear      | Vivienda.universidadCerca debe apuntar a una UniversidadCerca existente        | Ian Nicolás Sandoval Martínez |



# Reglas de Negocio - Jose Ramirez

Entidad | Método | Regla | Responsable
-- | -- | -- | --
Reserva | Create | Las fechas fechaInicio y fechaFin   son obligatorias, y fechaFin debe ser posterior a fechaInicio. | José Ramírez
  |   | El campo estado debe inicializarse con el valor "Pendiente". | José Ramírez
  |   | La reserva debe asociarse a un   Estudiante existente en el   sistema. | José Ramírez
  | Update | Solo se permite modificar el   campo estado, con valores   válidos: "Pendiente", "Confirmada", "Cancelada". | José Ramírez
  |   | No se puede cambiar el Estudiante asociado una vez creada   la reserva. | José Ramírez
  | Delete | Una reserva solo puede   eliminarse si su estado es "Pendiente". Las reservas confirmadas o canceladas deben conservarse para   el historial. | José Ramírez
SitioInteres | Create | El campo nombre no puede ser nulo ni vacío. | José Ramírez
  |   | El campo ubicacion debe contener una dirección o coordenada válida. | José Ramírez
  |   | El campo tiempoCaminando debe ser un valor numérico positivo (en minutos). | José Ramírez
  | Update | Solo se pueden modificar los   campos foto y tiempoCaminando. Los campos nombre y ubicacion deben mantenerse inalterados. | José Ramírez
  | Delete | Si se elimina un SitioInteres, no debe afectar la   existencia de la Vivienda   asociada. | José Ramírez
Reserva | Create | Las fechas fechaInicio y fechaFin   son obligatorias, y fechaFin debe ser posterior a fechaInicio. | José Ramírez
  |   | El campo estado debe inicializarse con el valor "Pendiente". | José Ramírez
  |   | La reserva debe asociarse a un   Estudiante existente en el   sistema. | José Ramírez
  | Update | Solo se permite modificar el   campo estado, con valores   válidos: "Pendiente", "Confirmada", "Cancelada". | José Ramírez
  |   | No se puede cambiar el Estudiante asociado una vez creada   la reserva. | José Ramírez
  | Delete | Una reserva solo puede   eliminarse si su estado es "Pendiente". Las reservas confirmadas o canceladas deben conservarse para   el historial. | José Ramírez

# Asociaciones



Asociación | Cardinalidad | Regla | Responsable
-- | -- | -- | --
Estudiante → Reserva | OneToMany | Un Estudiante   puede tener varias Reservas, pero cada Reserva pertenece a un solo Estudiante. | José Ramírez
  |   | No se puede reasignar una Reserva a otro Estudiante después de su creación. | José Ramírez
  |   | Si un Estudiante se elimina, las Reservas asociadas deben eliminarse o marcarse como inactivas. | José Ramírez
Vivienda → SitioInteres | ManyToMany | Una vivienda puede tener múltiples sitios de interés   cercanos, y un sitio puede estar relacionado con múltiples viviendas. | José Ramírez
  |   | Si una Vivienda   se elimina, los SitioInteres asociados deben eliminarse o reasignarse según las reglas del   negocio. | José Ramírez



</body>

</html>
