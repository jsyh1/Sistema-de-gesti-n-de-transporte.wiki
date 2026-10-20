
## 1. Objetivo

El objetivo de este documento es describir las principales entidades de información del Sistema de Gestión de Transporte, sus atributos y las relaciones necesarias para administrar usuarios, roles, buses, conductores y horarios.

Este diccionario complementa el diagrama relacional de la base de datos.

## 2. Convenciones

- **PK:** clave primaria. Identifica de manera única un registro.
- **FK:** clave foránea. Relaciona un registro con otra entidad.
- **UNIQUE:** restricción de unicidad.
- **NOT NULL:** el atributo no permite valores nulos.
- **Tipo de dato:** tipo utilizado por la implementación en SQL Server.

Los nombres y tipos indicados a continuación son conceptuales. Deben ajustarse a la estructura real de la base de datos.

## 3. Tabla Usuarios

### Descripción

Almacena la información de las cuentas que pueden autenticarse en el sistema.

| Campo conceptual | Descripción |
|---|---|
| IdUsuario | Identificador único del usuario. PK. |
| NombreUsuario | Nombre utilizado para identificar la cuenta. |
| Credencial | Información o referencia necesaria para autenticar al usuario, almacenada de forma segura. |
| IdRol | Relación con el rol asignado. FK. |
| IdConductor | Relación opcional con un conductor, si el modelo la utiliza. FK. |
| Estado | Indica si la cuenta está habilitada para acceder al sistema. |

Los campos exactos dependerán del mecanismo de autenticación y del modelo implementado. No se deben almacenar contraseñas en texto plano.

## 4. Tabla Roles

### Descripción

Define los roles que determinan los permisos disponibles para los usuarios.

| Campo conceptual | Descripción |
|---|---|
| IdRol | Identificador único del rol. PK. |
| Nombre | Nombre del rol, como Administrador o Conductor. |
| Descripcion | Explicación de las responsabilidades o permisos asociados. |

### Reglas

- Un rol puede estar asociado a varios usuarios.
- Cada usuario debe contar con la asignación de rol que establezca el modelo.
- Los permisos efectivos deben validarse en el backend.

## 5. Tabla Buses

### Descripción

Almacena la información de los buses administrados por el sistema.

| Campo conceptual | Descripción |
|---|---|
| IdBus | Identificador interno del bus. PK. |
| NumeroIdentificacion | Número identificador único del bus. UNIQUE. |
| Modelo | Modelo del bus. |
| Capacidad | Capacidad de pasajeros del bus. |
| Estado | Situación del bus, por ejemplo disponible o en mantenimiento. |

### Reglas

- El identificador del bus no debe duplicarse.
- La capacidad debe cumplir las reglas de validación definidas en el sistema.
- El estado debe determinar si el bus puede participar en nuevas asignaciones.
- Las restricciones de eliminación deben respetar las relaciones existentes.

## 6. Tabla Conductores

### Descripción

Almacena los datos de los conductores registrados en el sistema.

| Campo conceptual | Descripción |
|---|---|
| IdConductor | Identificador interno del conductor. PK. |
| Nombre | Nombre del conductor. |
| NumeroLicencia | Número de licencia del conductor. |
| Estado | Situación del conductor, por ejemplo disponible, asignado o de descanso. |

### Reglas

- Los campos obligatorios deben validarse.
- El estado del conductor debe tenerse en cuenta al programar horarios.
- Un conductor no puede estar asignado simultáneamente a más de un bus.
- Si el modelo establece la unicidad del número de licencia, debe existir la restricción correspondiente.

## 7. Tabla Horarios

### Descripción

Representa los horarios de entrada y salida utilizados para la programación semanal.

| Campo conceptual | Descripción |
|---|---|
| IdHorario | Identificador del horario. PK. |
| DiaSemana | Día de la semana al que corresponde la programación. |
| HoraEntrada | Hora de inicio del horario. |
| HoraSalida | Hora de finalización del horario. |

Si el sistema modela cada asignación como un registro independiente, los identificadores del bus y del conductor pueden estar almacenados en una entidad de programación o asignación relacionada con Horarios.

## 8. Tabla de Programación o Asignaciones

### Descripción

Esta entidad conceptual relaciona los buses, conductores y horarios.

El nombre definitivo debe coincidir con el que utiliza el modelo relacional de la aplicación.

| Campo conceptual | Descripción |
|---|---|
| IdAsignacion | Identificador único de la asignación. PK. |
| IdBus | Bus programado. FK hacia Buses. |
| IdConductor | Conductor asignado. FK hacia Conductores. |
| IdHorario | Horario relacionado. FK hacia Horarios, si existe una entidad Horarios independiente. |
| DiaSemana | Día de la asignación, si no se almacena en Horarios. |

No todos los campos conceptuales tienen que existir simultáneamente. La estructura final depende de cómo se modele la relación entre buses, conductores y horarios.

### Reglas de integridad

- Toda asignación debe referenciar registros válidos.
- Un bus no debe tener más de un horario por día cuando aplica la restricción establecida por la prueba técnica.
- Un conductor no puede quedar asignado a dos buses durante el mismo horario.
- Las asignaciones deben verificar la disponibilidad del bus y del conductor.
- Las reglas deben contemplarse tanto en la lógica de negocio como en las restricciones de datos que resulten apropiadas.

## 9. Relaciones entre entidades

Las relaciones conceptuales principales son:

- Roles y Usuarios: un rol puede estar asignado a varios usuarios.
- Usuarios y Conductores: puede existir una relación entre la cuenta de acceso y el conductor correspondiente.
- Buses y Programación: un bus puede participar en distintas asignaciones a lo largo de la semana, respetando las restricciones.
- Conductores y Programación: un conductor puede tener asignaciones en distintos horarios, respetando su disponibilidad.
- Horarios y Programación: un horario puede utilizarse para organizar las asignaciones definidas por el modelo.

Las cardinalidades definitivas deben tomarse del diagrama relacional.

## 10. Integridad y restricciones

La base de datos debe contemplar las restricciones necesarias para:

- Evitar identificadores de bus duplicados.
- Mantener relaciones válidas mediante claves foráneas.
- Evitar referencias a buses, conductores u horarios inexistentes.
- Respetar las reglas de unicidad que defina el modelo.
- Evitar estados o valores inválidos cuando existan restricciones de dominio.
- Proteger la integridad de las asignaciones durante las modificaciones y eliminaciones.

## 11. Correspondencia con el modelo implementado

Para cerrar este documento, verificar cada entidad contra el diagrama relacional y el script SQL.

| Elemento por verificar | Fuente de comprobación |
|---|---|
| Nombre de las tablas | Diagrama relacional y script SQL |
| Nombre y tipo de los campos | Definición real de cada tabla |
| Claves primarias | Restricciones de SQL Server |
| Claves foráneas | Relaciones de la base de datos |
| Valores únicos | Índices y restricciones UNIQUE |
| Campos obligatorios | Restricciones NOT NULL |
| Reglas de asignación | Lógica de negocio y pruebas |

## 12. Mantenimiento

Cada vez que cambie el modelo de datos, se debe actualizar el diagrama relacional y este diccionario para evitar diferencias entre la documentación y la implementación.