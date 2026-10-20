
## 1. Introducción

El Sistema de Gestión de Transporte permite administrar buses, conductores y sus horarios de entrada y salida durante la semana.

El acceso y las operaciones disponibles dependen del rol del usuario.

Este manual describe los flujos principales de uso de la aplicación.

## 2. Perfiles de usuario

### Administrador

El administrador puede gestionar buses y conductores, además de crear, modificar y consultar la programación de acuerdo con los permisos del sistema.

### Conductor

El conductor puede consultar su programación diaria y semanal, incluyendo el bus y el horario que tiene asignados.

El conductor no debe poder modificar la programación de otros conductores.

## 3. Inicio de sesión

1. Abrir la dirección local o desplegada de la aplicación.
2. Ingresar las credenciales asignadas.
3. Seleccionar la opción para iniciar sesión.
4. Esperar la validación de las credenciales.
5. Acceder a las funcionalidades autorizadas para el rol correspondiente.

Si los datos no son correctos, el sistema debe mostrar un mensaje que indique que no fue posible iniciar sesión.

Por seguridad, no se deben compartir las credenciales de acceso.

## 4. Gestión de buses

Esta sección está destinada a los usuarios autorizados para administrar los buses.

### Registrar un bus

1. Ingresar al módulo de gestión de buses.
2. Seleccionar la opción para registrar un bus.
3. Completar el número de identificación, modelo, capacidad y estado.
4. Revisar la información ingresada.
5. Guardar el registro.
6. Verificar el mensaje de confirmación.

El sistema debe impedir la duplicación del identificador único y validar la información obligatoria.

### Consultar buses

1. Abrir el módulo de buses.
2. Consultar el listado disponible.
3. Identificar el bus que se desea revisar.
4. Verificar su información y estado.

### Modificar un bus

1. Buscar el bus que se desea modificar.
2. Seleccionar la opción de edición.
3. Actualizar la información permitida.
4. Guardar los cambios.
5. Confirmar que la información quedó actualizada.

### Eliminar un bus

1. Buscar el bus.
2. Seleccionar la opción para eliminarlo.
3. Confirmar la operación si la interfaz lo solicita.
4. Revisar el resultado.

Si el bus está relacionado con programaciones y las restricciones de integridad impiden su eliminación, se debe atender primero la situación conforme a las reglas del sistema.

## 5. Gestión de conductores

### Registrar un conductor

1. Ingresar al módulo de conductores.
2. Seleccionar la opción para registrar.
3. Ingresar el nombre.
4. Registrar el número de licencia.
5. Seleccionar el estado correspondiente.
6. Guardar el registro.
7. Verificar el resultado.

### Consultar conductores

1. Abrir el listado de conductores.
2. Buscar al conductor requerido.
3. Consultar sus datos y estado.

### Modificar un conductor

1. Buscar al conductor.
2. Abrir la opción de edición.
3. Actualizar los datos permitidos.
4. Guardar y verificar el resultado.

### Eliminar un conductor

1. Buscar al conductor.
2. Seleccionar la opción de eliminación.
3. Confirmar la operación si corresponde.
4. Verificar si el sistema permite la eliminación de acuerdo con las asignaciones existentes.

## 6. Programación semanal

La programación permite asignar buses, conductores y horarios para los días de la semana.

### Crear una programación

1. Iniciar sesión con un usuario que tenga permisos de administración.
2. Abrir el módulo de programación.
3. Seleccionar la opción para crear un horario o una asignación.
4. Seleccionar el día de la semana.
5. Seleccionar el bus.
6. Definir el horario de entrada y salida.
7. Seleccionar el conductor correspondiente.
8. Guardar la programación.
9. Revisar el resultado de las validaciones.

Antes de guardar, el sistema debe verificar que el bus y el conductor estén disponibles.

### Modificar una programación

1. Localizar la programación.
2. Seleccionar la opción de edición.
3. Modificar los datos permitidos.
4. Guardar los cambios.
5. Verificar que las nuevas asignaciones no generen conflictos.

### Consultar la programación semanal

1. Abrir la sección de programación.
2. Seleccionar la vista semanal, cuando esté disponible.
3. Consultar los buses, conductores, días y horarios.
4. Verificar las asignaciones registradas.

## 7. Consulta de programación del conductor

1. Iniciar sesión con la cuenta correspondiente al conductor.
2. Acceder a la sección de programación personal.
3. Consultar el día requerido o la vista semanal.
4. Revisar el bus y los horarios asignados.

La consulta debe limitarse a la información autorizada para el conductor autenticado.

## 8. Validaciones y mensajes

El sistema debe informar cuando ocurre alguna de las siguientes situaciones:

- Faltan datos obligatorios.
- El identificador del bus ya existe.
- El bus no está disponible.
- El conductor no está disponible.
- Existe un conflicto de horario para el bus o el conductor.
- El usuario no tiene permisos para ejecutar la operación.
- Ocurre un error al guardar o consultar la información.

Cuando una operación no pueda realizarse, se debe revisar el mensaje mostrado y corregir los datos o solicitar la intervención del administrador.

## 9. Seguridad y buenas prácticas

- No compartir las credenciales de acceso.
- Cerrar la sesión al terminar de utilizar la aplicación.
- Verificar los datos antes de guardar cambios.
- No intentar acceder a información que no corresponda al rol asignado.
- Reportar errores que impidan consultar o gestionar la programación.

## 10. Alcance del manual

Los nombres exactos de los menús y botones deben coincidir con los de la interfaz implementada.

Este documento describe los flujos previstos para la gestión de buses, conductores y programación semanal. Las opciones que todavía no estén implementadas deben identificarse como pendientes y no como funcionalidades disponibles.