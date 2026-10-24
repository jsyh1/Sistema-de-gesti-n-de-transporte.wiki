# Guía de instalación y ejecución

## Requisitos

- .NET SDK 10.
- Node.js 20.19+ o 22.12+ y npm.
- MySQL accesible desde la máquina que ejecuta la API.
- Git.

## Base de datos y API

Crea la base de datos y las tablas con el script inicial de [Diagrama relacional](Diagrama-Relaciional). El script es para una instalación vacía y sus inserciones se ejecutan una sola vez. La cuenta inicial contiene un hash, pero el script no publica una contraseña en texto claro. Configura una credencial válida antes de iniciar sesión.

En PowerShell, desde la raíz del repositorio:

~~~powershell
$env:ConnectionStrings__DefaultConnection = "Server=localhost;Port=3306;Database=ProgramacionBuses;User ID=APP_USER;Password=APP_PASSWORD;"
$env:Jwt__Key = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
dotnet run --project .\SistemaTransporte.Api\SistemaTransporte.Api.csproj --launch-profile http
~~~

Usa una cuenta MySQL de aplicación con permisos mínimos. Jwt:Key debe contener al menos 32 bytes y mantenerse fuera del repositorio.

El perfil http sirve la API en http://localhost:5267. En Development, Swagger UI está en http://localhost:5267/swagger y OpenAPI en /openapi/v1.json.

## Frontend

En otra terminal, desde la carpeta client:

~~~powershell
npm install
npm run dev
~~~

Vite publica el cliente en http://localhost:5173 y reenvía /api a http://localhost:5267. Cambia el destino de desarrollo con VITE_API_PROXY_TARGET.

Si configuras VITE_API_BASE_URL para llamar directamente a la API, el servidor debe permitir CORS desde el origen del cliente; el proyecto no configura CORS por sí mismo.

## Comprobaciones

Desde la raíz puedes ejecutar las pruebas del backend con dotnet test SistemaTransporte.slnx. Usan DAOs en memoria y no necesitan MySQL. En client, npm run build y npm run lint verifican el cliente.
