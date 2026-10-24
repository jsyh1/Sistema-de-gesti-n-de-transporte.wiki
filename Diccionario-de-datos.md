# Diccionario de datos

El esquema implementado está documentado en [Diagrama relacional](Diagrama-Relaciional). Las columnas usan PascalCase. En JSON los enums son numéricos; los DAO los convierten a sus nombres de texto al guardar en MySQL.

## Roles

| Columna | Tipo | Restricción |
| --- | --- | --- |
| Id | INT | PK, AUTO_INCREMENT |
| Nombre | VARCHAR(30) | UNIQUE, NOT NULL |

## Usuarios

| Columna | Tipo | Restricción |
| --- | --- | --- |
| Id | INT | PK, AUTO_INCREMENT |
| NombreUsuario | VARCHAR(50) | UNIQUE, NOT NULL |
| PasswordHash | VARCHAR(255) | NOT NULL; excluido de JSON |
| Activo | BOOLEAN | NOT NULL, DEFAULT TRUE |
| RolId | INT | FK a Roles.Id, NOT NULL |

## Buses

| Columna | Tipo | Restricción |
| --- | --- | --- |
| Id | INT | PK, AUTO_INCREMENT |
| NumeroIdentificacion | VARCHAR(20) | UNIQUE, NOT NULL |
| Modelo | VARCHAR(50) | NOT NULL |
| Capacidad | INT | NOT NULL, CHECK > 0 |
| Estado | VARCHAR(30) | Disponible, Asignado, EnMantenimiento o FueraDeServicio |

## Conductores

| Columna | Tipo | Restricción |
| --- | --- | --- |
| Id | INT | PK, AUTO_INCREMENT |
| Nombre | VARCHAR(100) | NOT NULL |
| NumeroLicencia | VARCHAR(30) | UNIQUE, NOT NULL |
| Estado | VARCHAR(30) | Disponible, Asignado, Descanso o Inactivo |
| UsuarioId | INT | NULL, UNIQUE, FK a Usuarios.Id |

## Programaciones

| Columna | Tipo | Restricción |
| --- | --- | --- |
| Id | INT | PK, AUTO_INCREMENT |
| BusId | INT | FK a Buses.Id, NOT NULL |
| ConductorId | INT | FK a Conductores.Id, NOT NULL |
| DiaSemana | VARCHAR(10) | Nombre del día |
| HoraEntrada, HoraSalida | TIME | NOT NULL; CHECK salida > entrada |
| Activa | BOOLEAN | NOT NULL, DEFAULT TRUE |
| FechaCreacion | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

## ProgramacionesActivasBusDia

| Columna | Tipo | Restricción |
| --- | --- | --- |
| BusId | INT | PK compuesta y FK a Buses.Id |
| DiaSemana | VARCHAR(10) | PK compuesta; nombre del día |

## Relaciones y límites

Un rol puede tener muchos usuarios. Cada conductor puede vincularse a cero o un usuario; UsuarioId es único cuando tiene valor. Cada programación referencia un bus y un conductor. ProgramacionesActivasBusDia solo referencia Buses y usa la clave compuesta BusId/DiaSemana.

La tabla auxiliar y Programaciones son recursos independientes en el código. Las reglas de bus/día y solapamiento se comprueban en ProgramacionService, no mediante índices únicos SQL; por eso dos solicitudes concurrentes podrían competir. El esquema descrito corresponde al script inicial de la wiki y debe compararse con la base existente antes de una actualización.
