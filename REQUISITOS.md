# REQUISITOS FUNCIONALES

### R1 Notificaciones

Descripción del Requisito: 
El sistema enviará un correo
electrónico cuando se registre
alguna de las siguientes
transacciones: Solicitud reserva
(Dueño de parqueadero),
Confirmación de reserva (Dueño
de vehículo), registro en la
aplicación, recuperación datos de
inicio de sesión, registro de pago y
cancelación de una reserva.

Prioridad: Alta

Usuario: Sistema


### R2 Autenticación

Descripción del Requisito: 
Se requiere que el usuario realice
la autenticación en el sistema
donde tenga como usuario el
correo electrónico registrado y
contraseña la que el mismo haya
asignado durante el registro

Prioridad: Alta

Usuario: Dueño de
parqueadero,
Dueño de
vehículo


### R3  Registro parqueaderos

Descripción del Requisito:
Se requiere poder registrar los
parqueaderos que serán ofertados
en la aplicación, establecer tarifas
por tipo de vehículo y toda la
información básica del
parqueadero (Nombre, dirección,
teléfono, correo, Nro. Celdas por
tipo de vehículo). Esta información
debe poder ser editada por el
usuario permitiendo las siguientes
opciones (crear nuevos registros,
actualizar la información, cambiar
el estado)

Prioridad: Medio

Usuario:  Dueño de parqueadero


### R4 Registro usuarios

Descripción del Requisito: 
Se requiere poder realizar el
registro de los usuarios, donde
El usuario debe poder realizar la
búsqueda de parqueaderos
cercanos a una ubicación
específica o a su ubicación actual
haciendo uso del GPS. Mostrarle
en el mapa los lugares cercanos a
dicha ubicación donde puede
parquear.


Prioridad:  Alta

Usuario:  Dueño de vehículo



### R5  Búsqueda parqueaderos

Descripción del Requisito:
El usuario debe poder realizar la
búsqueda de parqueaderos
cercanos a una ubicación
específica o a su ubicación actual
haciendo uso del GPS. Mostrarle
en el mapa los lugares cercanos a
dicha ubicación donde puede
parquear

Prioridad: Alta

Usuario: Dueño de vehículo

### R6  Reserva parqueadero

Descripción del Requisito:
El usuario debe poder realizar la
reserva de un espacio dentro del
parqueadero seleccionado, al cual
se debe notificar la solicitud de la
reserva, para la cual se debe
recibir una confirmación. 

Prioridad: Alta

Usuario:  Dueño de
vehículo

### R7  Pago parqueadero

Descripción del Requisito:
Una vez es confirmada la reserva,
el usuario debe poder realizar el
pago de esta, con el medio de
pago seleccionado, por medio de la
misma aplicación o en efectivo
directamente en el lugar de
parqueo


Prioridad: Medio

Usuario:  Dueño vehículo,
Dueño de parqueadero

### R8  Cancelación reserva

Descripción del Requisito:
El usuario podrá realizar la
cancelación de la reserva hasta 15
minutos antes de la hora indicada
en la reserva. Cuando el usuario
realice la cancelación se debe
notificar al dueño del parqueadero
para liberar nuevamente el espacio
que se solicitó fuera reservado. En
caso de que ya se haya realizado
el pago este deberá quedar como
saldo a favor para una próxima
reserva que realice el usuario

Prioridad:  Bajo

Usuario:  Dueño de vehículo,
Dueño de parqueadero