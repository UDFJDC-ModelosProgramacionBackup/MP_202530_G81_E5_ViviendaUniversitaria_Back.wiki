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