
<text color="secondary" size="sm">Nombre recomendado de la página: `Requisitos funcionales y no funcionales`</text>

```markdown
# Requisitos funcionales y no funcionales

## 1. Objetivo

Este documento establece los requisitos funcionales y técnicos del Sistema de Gestión de Transporte.

Los requisitos funcionales describen las operaciones que debe permitir la aplicación. Los requisitos no funcionales establecen criterios técnicos de calidad, seguridad, mantenibilidad y funcionamiento.

## 2. Alcance

El sistema está orientado a la gestión de buses, conductores y horarios de entrada y salida durante los días de la semana.

Se contemplan dos perfiles principales:

- **Administrador:** gestiona los recursos y la programación.
- **Conductor:** consulta su programación y los buses y horarios que tiene asignados.

## 3. Requisitos funcionales

### RF-01. Registrar buses

El sistema debe permitir registrar nuevos buses.

Cada bus debe contar con un número de identificación único, modelo, capacidad y estado.

**Criterios de aceptación:**

- El usuario autorizado puede registrar un bus.
- El sistema valida los campos obligatorios.
- No se permite duplicar el identificador único de un bus.
- El sistema informa si el registro se realizó correctamente o si ocurrió un error.

### RF-02. Modificar buses

El sistema debe permitir actualizar la información de los buses registrados.

**Criterios de aceptación:**

- El usuario autorizado puede consultar y editar los datos de un bus.
- El sistema valida la información antes de guardar los cambios.
- Se informa el resultado de la operación.

### RF-03. Eliminar buses

El sistema debe permitir eliminar buses conforme a las reglas de integridad definidas por la aplicación.

**Criterios de aceptación:**

- Solo un usuario autorizado puede ejecutar la operación.
- Se respetan las restricciones asociadas a los horarios y las asignaciones.
- El sistema informa si no es posible eliminar el registro.

### RF-04. Gestionar conductores

El sistema debe permitir registrar, consultar, modificar y eliminar conductores.

La información del conductor incluye nombre, número de licencia y estado.

**Criterios de aceptación:**

- Los datos obligatorios se validan antes de guardar.
- El número de licencia se gestiona de acuerdo con las reglas de identificación definidas para el sistema.
- Se tiene en cuenta el estado del conductor al realizar asignaciones.

### RF-05. Crear programación de horarios

El administrador debe poder crear horarios de entrada y salida para la programación de buses.

**Criterios de aceptación:**

- Se puede especificar el día de la semana y el horario correspondiente.
- Se asocian los buses y conductores necesarios.
- Se verifica la disponibilidad de los recursos.
- Se evita asignar más de un horario diario al mismo bus cuando dicha restricción aplica.

### RF-06. Asignar conductores

El sistema debe permitir asignar conductores a los horarios correspondientes.

**Criterios de aceptación:**

- El conductor debe estar disponible para el horario.
- Un conductor no puede estar asignado a más de un bus en el mismo horario.
- Se validan los conflictos con las asignaciones existentes.
- El sistema informa cuando una asignación no es válida.

### RF-07. Consultar programación semanal

El sistema debe permitir visualizar la programación semanal de buses y conductores.

**Criterios de aceptación:**

- El administrador puede consultar la programación según las funcionalidades habilitadas.
- El conductor puede consultar sus propias asignaciones.
- La información muestra el día, el bus y los horarios que correspondan.
- Se presenta un mensaje adecuado cuando no existen asignaciones.

### RF-08. Consultar programación individual

El conductor debe poder consultar en qué bus y horario está asignado cada día.

**Criterios de aceptación:**

- La consulta corresponde al conductor autenticado.
- No se permite consultar o modificar la programación privada de otros conductores fuera de los permisos autorizados.
- La información corresponde a los registros almacenados.

### RF-09. Validar disponibilidad

El sistema debe verificar que los buses y conductores estén disponibles antes de asignarlos.

**Criterios de aceptación:**

- No se programa un bus que se encuentre en un estado incompatible con la asignación.
- No se asigna un conductor que no esté disponible.
- Se verifican los conflictos de horario.
- Las reglas se aplican tanto al crear como al modificar una programación.

### RF-10. Autenticar usuarios

El sistema debe permitir identificar a los usuarios antes de acceder a las funcionalidades protegidas.

**Criterios de aceptación:**

- Las credenciales son verificadas por el mecanismo de autenticación implementado.
- Los accesos no autorizados son rechazados.
- La sesión o el token se administra según la solución de autenticación del proyecto.

### RF-11. Autorizar operaciones según el rol

El sistema debe diferenciar las operaciones permitidas para administradores y conductores.

**Criterios de aceptación:**

- El administrador puede gestionar la programación según los permisos definidos.
- El conductor puede consultar su propia programación.
- Un conductor no puede modificar la programación de otros conductores.
- Los permisos se validan también en el backend, no solamente en la interfaz.

## 4. Requisitos no funcionales y técnicos

Los siguientes criterios deben utilizarse para verificar la calidad de la solución. Su cumplimiento debe comprobarse en el código y en las pruebas.

### RNF-01. Tecnologías

La solución debe utilizar:

- .NET para el backend.
- React para la interfaz de usuario.
- SQL Server para el almacenamiento de información.

### RNF-02. Usabilidad y diseño responsivo

La interfaz debe permitir utilizar las funcionalidades principales de forma comprensible y adaptarse a diferentes tamaños de pantalla.

### RNF-03. Mantenibilidad

El código debe utilizar nombres descriptivos, responsabilidades claras y una organización que facilite su comprensión y modificación.

Se deben aplicar prácticas de Clean Code y principios SOLID.

### RNF-04. Modularidad y diseño

La aplicación debe organizarse en componentes con responsabilidades definidas y utilizar patrones de diseño cuando sean apropiados para el problema.

### RNF-05. Inyección de dependencias

El backend debe gestionar las dependencias mediante mecanismos adecuados de inyección de dependencias.

### RNF-06. Integridad de los datos

La aplicación debe validar los datos y aplicar las restricciones necesarias para evitar duplicaciones y asignaciones incompatibles.

### RNF-07. Seguridad

Las operaciones deben estar protegidas mediante autenticación y autorización. Las credenciales y los datos sensibles no deben exponerse innecesariamente.

### RNF-08. Manejo de errores

La aplicación debe responder ante errores de validación, acceso, conexión y procesamiento, con mensajes comprensibles y sin divulgar información sensible.

### RNF-09. Pruebas

Se deben crear pruebas unitarias para la lógica de negocio, especialmente para las asignaciones de buses y conductores a horarios.

### RNF-10. Documentación técnica

La API debe documentarse mediante Swagger cuando esté configurado. La Wiki debe explicar la arquitectura, el modelo de datos, el funcionamiento y los endpoints disponibles.

### RNF-11. Rendimiento

Las consultas SQL, en particular las relacionadas con la programación semanal, deben revisarse para evitar operaciones innecesariamente costosas.

### RNF-12. Escalabilidad

La estructura del sistema debe facilitar el mantenimiento y la posible incorporación de nuevos buses, conductores y funcionalidades.

## 5. Restricciones del negocio

1. Cada bus debe tener una programación específica para cada día de la semana, según las reglas de la aplicación.
2. Un bus no debe tener más de un horario diario cuando se aplica la restricción definida por la prueba técnica.
3. Un conductor no puede estar asignado simultáneamente a más de un bus.
4. Los buses y conductores deben estar disponibles para las asignaciones.
5. Solo los usuarios con los permisos correspondientes pueden gestionar la programación.
6. Los conductores pueden consultar su propia programación, pero no modificar la de otros.

## 6. Funcionalidades opcionales

La prueba técnica contempla como ampliaciones posibles:

- Notificaciones a los conductores cuando se les asignen nuevos horarios.
- Vista de disponibilidad de buses y conductores.
- Estadísticas sobre el uso de los buses.

Estas funcionalidades deben identificarse como opcionales si no forman parte de la implementación actual.

## 7. Verificación

Cada requisito debe relacionarse con uno o varios casos de prueba.

La matriz de trazabilidad debe indicar el requisito, la funcionalidad relacionada, el caso de prueba y su resultado.