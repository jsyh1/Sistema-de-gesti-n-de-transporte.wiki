# Plan de pruebas

## Alcance actual

La suite usa xUnit, ASP.NET Core TestServer y DAOs en memoria. Verifica el flujo HTTP de controladores, pero no prueba persistencia contra un servidor MySQL ni la interfaz React.

## Casos automatizados presentes

- CRUD de roles, usuarios, buses, conductores, programaciones y ProgramacionesActivasBusDia.
- Rechazo de horario inválido y referencias inexistentes.
- Rechazo de enums fuera de rango.
- PasswordHash no aparece en respuestas.
- Respuesta 409 al repetir bus/día, solapar un conductor y actualizar hacia una programación conflictiva.

Ejecuta desde la raíz:

~~~powershell
dotnet test SistemaTransporte.slnx
~~~

El test de conflictos verifica POST/PUT, estado HTTP y cuerpo del mensaje. No equivale a una prueba de concurrencia o de MySQL real.

## Casos pendientes de ampliar

1. Login, expiración JWT y rate limit.
2. Matriz de autorización por rol, incluido GET de programación propia.
3. Persistencia, FK y duplicados contra MySQL de prueba.
4. Programaciones inactivas y límites exactos de intervalos.
5. Solicitudes concurrentes que intenten guardar el mismo bus/conductor/día.
6. Flujos de interfaz y mensajes de 401/409.

## Evidencias

Registrar fecha, comando, entorno, resultado y evidencia solo después de ejecutar cada escenario. No marcar casos pendientes como aprobados por estar documentados.
