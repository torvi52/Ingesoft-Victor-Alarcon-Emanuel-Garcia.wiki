# REQUISITOS FUNCIONALES
| IDENTIFICADOR | RF-001 |
| ------------- | ------ |
| DESCRIPCION  | El sistema enviará un correo electrónico cuando se registre alguna de las siguientes transacciones: Solicitud reserva (Dueño de parqueadero), Confirmación de reserva (Dueño de vehículo), registro en la aplicación, recuperación datos de inicio de sesión, registro de pago y cancelación de una reserva. |
| ENTRADAS | Nombre: Es el nombre completo del cliente, incluyendo apellidos. Correo electrónico: Del cliente. Teléfono : Teléfono fijo o celular donde se pueda contactar al cliente. |
| SALIDAS | Listado del cliente que aun no ha respondido todavía. |
| PRIORIDAD | Alta |
| EXCEPCIONES | No se enviara correo si no se completan todas las casillas |
| CASOS DE USO RELACIONADO | No aplica |


|IDENTIFICADOR | RF-002 |
| ------------- | ------ |
| DESCRIPCION | El sistema deberá obtener y mostrar al conductor los parqueaderos que tengan al menos un espacio disponible |
| ENTRADAS | Interacción con la interfaz de usuario |
| SALIDAS | Lista de parqueaderos con espacios disponibles ordenados según los siguientes criterios: Cercanía del parqueadero y Precios de los parqueaderos |
| PRIORIDAD | Alta |
| EXCEPCIONES |  Ya esta dentro de un parqueadero |
| CASOS DE USO RELACIONADO |       |

| IDENTIFICADOR | RF-003 |
| ------------- | ------ |
| DESCRIPCION  |    Se requiere poder registrar los parqueaderos que serán ofertados en la aplicación     |
| ENTRADAS |      Nombre, dirección, teléfono, correo, Nro. Celdas por tipo de vehículo       |
| SALIDAS |         Se muestra que la autenticación correcta del usuario.      |
| PRIORIDAD |      Alta      |
| EXCEPCIONES |      El usuario ya esta registrado en la Base de Datos    |
| CASOS DE USO RELACIONADO |        |

| IDENTIFICADOR | RF-004 |
| ------------- | ------ |
| DESCRIPCION  |  El sistema debe permitir a un conductor (que sea socio) reservar un y solo un espacio de parqueo a la vez    |
| ENTRADAS |     Parqueadero seleccionado, Número de tarjeta digital        |
| SALIDAS |      Si todo es correcto: Actualización del número de parqueos disponibles en la base de datos, Mensaje de proceso exitoso, Datos de la reserva. De lo contrario: Mensaje indicando el error         |
| PRIORIDAD |       Media     |
| EXCEPCIONES |   Ninguna       |
| CASOS DE USO RELACIONADO |   CDU-002     |

| IDENTIFICADOR | RF-005 |
| ------------- | ------ |
| DESCRIPCION  |  Es el proceso que debe realizar el administrador del parqueadero al momento de loguearse en el sistema       |
| ENTRADAS |    Usuario, Contraseña   |
| SALIDAS |          Si todo es correcto: Interfaz correspondiente     |
| PRIORIDAD |    Alta        |
| EXCEPCIONES |    El administrador del parqueadero ingresa al sistema con su usuario y contraseña. Se comprueba si los datos ingresados corresponden a los datos almacenados en la base de datos. De lo contrario: Mensaje indicando el error     |
| CASOS DE USO RELACIONADO |   fr-005     |

 

| IDENTIFICADOR | RF-006 |
| ------------- | ------ |
| DESCRIPCION  | Es el proceso en el que el administrador del parqueadero cambia la disponibilidad de un espacio de parqueo a no disponible |
| ENTRADAS | Espacio de parqueo con estado disponible |
| SALIDAS | Si todo es correcto: Actualización del número de parqueos disponibles en la base de datos, Mensaje de asignación exitosa. De lo contrario: Mensaje indicando el error  |
| PRIORIDAD | 	Alta  |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO |        |

| IDENTIFICADOR | RF-007 |
| ------------- | ------ |
| DESCRIPCION  | Es el proceso en el que el administrador del parqueadero cambia el número de espacios de parqueo disponibles |
| ENTRADAS | Nuevo número de espacios disponibles |
| SALIDAS | Si todo es correcto: Actualización del número de espacios de parqueo disponibles en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error |
| PRIORIDAD | Media |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO |   |


| IDENTIFICADOR | RF-008 |
| ------------- | ------ |
| DESCRIPCION  | Es el proceso en el que el administrador del parqueadero cambia el precio de los espacios de parqueo |
| ENTRADAS | Nuevo precio de los espacios de parqueo |
| SALIDAS | Si todo es correcto: Actualización del precio de espacios de parqueo en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error  |
| PRIORIDAD | 	Media  |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO | RF-006   |


| IDENTIFICADOR | RF-009 |
| ------------- | ------ |
| DESCRIPCION  | El sistema permitirá establecer políticas de descuentos y promociones a los conductores que usen un espacio de parqueo |
| ENTRADAS | Datos de la política de descuento o promoción |
| SALIDAS | Si todo es correcto: Almacenamiento de la política de descuento o promoción en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error |
| PRIORIDAD | Media |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO |  |

| IDENTIFICADOR | RF-010 |
| ------------- | ------ |
| DESCRIPCION  | El sistema permitirá cobrar al conductor por el tiempo que uso un espacio de parqueo |
| ENTRADAS | Tiempo de uso de un espacio de parqueo, Forma de pago, Política de descuento o promoción |
| SALIDAS | Si todo es correcto: Actualización del saldo de la tarjeta digital en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error |
| PRIORIDAD | Alta |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO | RF-009 |

| IDENTIFICADOR | RF-011 |
| ------------- | ------ |
| DESCRIPCION  | El sistema podrá generar informes sobre el uso de los espacios de parqueo, cuando sea necesario |
| ENTRADAS | Uso de los espacios de parqueo, Filtro de búsqueda |
| SALIDAS | Informe del uso de los espacios de parqueo con datos consistentes y actualizados según el filtro usado |
| PRIORIDAD | Baja |
| EXCEPCIONES | Sea primera vez que el usuario usa el aplicativo |
| CASOS DE USO RELACIONADO |  |

| IDENTIFICADOR | RF-012 |
| ------------- | ------ |
| DESCRIPCION  | El usuario podrá realizar la cancelación de la reserva hasta 15 minutos antes de la hora indicada en la reserva. Cuando el usuario realice la cancelación se debe notificar al dueño del parqueadero para liberar nuevamente el espacio que se solicitó fuera reservado. En caso de que ya se haya realizado el pago este deberá quedar como saldo a favor para una próxima reserva que realice el usuario. |
| ENTRADAS | Notificación de la cancelación del usuario |
| SALIDAS | Se muestra la notificación de la cancelación y devolución del dinero. |
| PRIORIDAD | Media |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO |  CDU-008|

| IDENTIFICADOR | RF-013 |
| ------------- | ------ |
| DESCRIPCION  | Una vez es confirmada la reserva, el usuario debe poder realizar el pago de esta, con el medio de pago seleccionado, por medio de la misma aplicación o en efectivo directamente en el lugar de parqueo. |
| ENTRADAS |  Información del valor a pagar|
| SALIDAS | Se muestra el pago exitoso del usuario. |
| PRIORIDAD | Alta |
| EXCEPCIONES | Ninguna |
| CASOS DE USO RELACIONADO | CDU-007 |
