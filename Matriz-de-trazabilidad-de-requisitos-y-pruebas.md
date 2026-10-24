# Matriz de trazabilidad

La implementación lista código presente. La columna de pruebas indica cobertura en la suite xUnit con DAOs en memoria; no implica ejecución contra MySQL o prueba visual.

| ID | Requisito | Evidencia de implementación | Cobertura automatizada |
| --- | --- | --- | --- |
| RF-01 | CRUD de buses y validación básica | BusesController, BusService, BusDao | CRUD y enum |
| RF-02 | CRUD de conductores | ConductoresController, ConductorService, ConductorDao | CRUD y enum |
| RF-03 | CRUD de usuarios/roles y protección del hash | UsuariosController, RolesController, servicios | CRUD y PasswordHash no expuesto |
| RF-04 | CRUD de programaciones | ProgramacionesController, ProgramacionService, ProgramacionDao | Crear, consultar, editar, eliminar |
| RF-05 | Consulta propia activa del conductor | GET /api/Programaciones/mias filtra por usuario del JWT | Falta caso específico de autenticación Conductor |
| RF-06 | Día, horas y referencias válidos | ProgramacionService | Horario inválido y bus inexistente |
| RF-07 | Un bus activo por día | ProgramacionService excluye fila editada | 409 en POST/PUT |
| RF-08 | Conductor activo sin cruce horario | ProgramacionService excluye fila editada | 409 en POST/PUT |
| RF-09 | Bloqueo según estados Disponible | Pendiente: el servicio no consulta esos estados | Pendiente |
| RF-10 | Sincronía de tabla auxiliar | Pendiente: CRUD separado | Pendiente |
| RNF-01 | .NET 10, React/TS, MySQL | Proyectos de API/cliente y MySqlConnector | Inspección |
| RNF-02 | Seguridad por rol en backend | JWT y Authorize en controladores | Cobertura parcial |
| RNF-03 | Errores HTTP coherentes | 400, 401, 403, 404, 409, 429 y 500 | Cobertura parcial |
| RNF-04 | Persistencia MySQL | DAOs y consultas parametrizadas | Sin MySQL real en suite |

## Estado de ejecución

Ejecuta dotnet test SistemaTransporte.slnx para obtener un resultado actual. Registra fecha, resultado y entorno solo después de ejecutarlo. Los casos no cubiertos o sin ejecución permanecen pendientes.
