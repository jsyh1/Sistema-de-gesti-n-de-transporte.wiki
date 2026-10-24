# Requisitos funcionales y no funcionales

## Alcance

La solución gestiona buses, conductores, usuarios, roles y programaciones semanales. La tabla distingue lo implementado de las reglas pendientes.

## Requisitos funcionales

| ID | Requisito | Estado |
| --- | --- | --- |
| RF-01 | CRUD de buses. | Implementado; valida identificador, modelo, capacidad positiva y enum. |
| RF-02 | CRUD de conductores. | Implementado; valida nombre, licencia y enum. |
| RF-03 | CRUD de usuarios y roles. | Implementado para Administrador. |
| RF-04 | CRUD de programaciones. | Implementado; eliminación física. |
| RF-05 | Conductor consulta sus programaciones activas. | Implementado en GET /api/Programaciones/mias. |
| RF-06 | Validar día, horario y referencias de programación. | Implementado; la salida debe ser posterior a la entrada y las referencias deben existir. |
| RF-07 | No repetir bus en programaciones activas del mismo día. | Implementado en ProgramacionService. |
| RF-08 | No solapar al conductor en programaciones activas del mismo día. | Implementado; conflicto HTTP 409. |
| RF-09 | Bloquear asignaciones según EstadoBus o EstadoConductor. | Pendiente; los estados no se consultan como regla de programación. |
| RF-10 | Sincronizar ProgramacionesActivasBusDia con Programaciones. | Pendiente; son recursos separados. |
| RF-11 | Autorizar operaciones desde backend. | Implementado mediante JWT y roles oficiales. |

El límite del bus es una programación activa por día aunque las horas no se crucen. Para un conductor se rechazan intervalos activos solapados; dos intervalos que solo se tocan en la hora de salida/entrada no se solapan.

## Requisitos técnicos

- Backend ASP.NET Core en .NET 10.
- Cliente React con TypeScript.
- MySQL con MySqlConnector y consultas DAO parametrizadas.
- JWT; expiración de 30 minutos.
- Swagger UI/OpenAPI disponible en Development.
- Pruebas xUnit con TestServer y DAOs en memoria; no son pruebas contra MySQL.
- Inyección de dependencias para servicios y DAOs.

## Límites conocidos

Las comprobaciones de conflictos se ejecutan en la aplicación y no serializan solicitudes concurrentes. La base de datos no declara índices únicos equivalentes para esos conflictos. Las validaciones de estados, disponibilidad basada en estados y sincronización con la tabla auxiliar no deben presentarse como funciones implementadas.
