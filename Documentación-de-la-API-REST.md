# Documentación de la API REST

## Base y formatos

Con el perfil HTTP local, la base es http://localhost:5267/api. JSON usa propiedades camelCase. Los enums de la API son números; los DAO guardan nombres de enum como texto en MySQL.

Envía el token como Authorization: Bearer <token> en rutas protegidas. No existe GET /api/auth/me.

## Autenticación

| Método | Ruta | Acceso y respuesta |
| --- | --- | --- |
| POST | /api/Autenticacion/login | Público; 200 con sesión, 401 credenciales inválidas, 403 cuenta/rol no autorizado, 429 límite de intentos |

Cuerpo: {"nombreUsuario":"ana","password":"..."}.
La respuesta contiene accessToken, expiresAt, userId, nombreUsuario, rolId y rol. El token dura 30 minutos. El login permite 10 intentos por minuto y dirección IP.

## Recursos administrativos

Todas las rutas siguientes requieren el rol Administrador:

| Recurso | Listar | Obtener por ID | Crear | Actualizar | Eliminar |
| --- | --- | --- | --- | --- | --- |
| Roles | GET /api/Roles | GET /api/Roles/{id} | POST /api/Roles | PUT /api/Roles/{id} | DELETE /api/Roles/{id} |
| Usuarios | GET /api/Usuarios | GET /api/Usuarios/{id} | POST /api/Usuarios | PUT /api/Usuarios/{id} | DELETE /api/Usuarios/{id} |
| Buses | GET /api/Buses | GET /api/Buses/{id} | POST /api/Buses | PUT /api/Buses/{id} | DELETE /api/Buses/{id} |
| Conductores | GET /api/Conductores | GET /api/Conductores/{id} | POST /api/Conductores | PUT /api/Conductores/{id} | DELETE /api/Conductores/{id} |

Crear devuelve 201, actualizar 200 y eliminar 204.

## Programaciones

| Método | Ruta | Acceso | Resultado |
| --- | --- | --- | --- |
| GET | /api/Programaciones | Administrador | Lista (200) |
| GET | /api/Programaciones/{id} | Administrador | Registro (200) o 404 |
| GET | /api/Programaciones/mias | Conductor | Sus filas activas (200) |
| POST | /api/Programaciones | Administrador | Creado (201) |
| PUT | /api/Programaciones/{id} | Administrador | Actualizado (200) o 404 |
| DELETE | /api/Programaciones/{id} | Administrador | Eliminado físicamente (204) o 404 |

POST/PUT reciben busId, conductorId, diaSemana, horaEntrada, horaSalida y activa. diaSemana es 1=Lunes hasta 7=Domingo; TimeSpan usa HH:mm:ss.

Una fila activa nueva o modificada produce 409 si repite el bus y día de otra programación activa o si el conductor tiene una programación activa solapada ese día. Al editar se excluye la fila que se está editando. Las filas inactivas se excluyen. Cuerpo del conflicto: {"mensaje":"..."}.

## Programaciones activas por bus/día

Requieren Administrador:

- GET /api/ProgramacionesActivasBusDia
- GET /api/ProgramacionesActivasBusDia/{busId}/{diaSemana}
- POST /api/ProgramacionesActivasBusDia
- PUT /api/ProgramacionesActivasBusDia/{busId}/{diaSemana}
- DELETE /api/ProgramacionesActivasBusDia/{busId}/{diaSemana}

Es un recurso CRUD separado para la clave BusId/DiaSemana; Programaciones no mantiene esa tabla automáticamente.

## Enums y errores

- EstadoBus: 0 Disponible, 1 Asignado, 2 EnMantenimiento, 3 FueraDeServicio.
- EstadoConductor: 0 Disponible, 1 Asignado, 2 Descanso, 3 Inactivo.
- 400 datos, enums, referencias u horarios inválidos.
- 401 token ausente o inválido; 403 rol insuficiente; 404 no existe.
- 409 programación conflictiva o clave única duplicada en MySQL.
- 429 demasiados intentos de login; 500 error interno genérico.

Swagger UI está disponible en /swagger durante Development. ASP.NET Core resuelve estas rutas sin distinguir mayúsculas/minúsculas.
