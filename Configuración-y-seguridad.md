# Configuración y seguridad

## Claves de configuración

- ConnectionStrings:DefaultConnection: cadena MySQL.
- Jwt:Key: secreto JWT de al menos 32 bytes.

Usa variables de entorno o User Secrets. No guardes cadenas de conexión, contraseñas ni tokens en el repositorio. En desarrollo Vite proxifica /api a http://localhost:5267. Para llamar directamente a la API desde otro origen se requiere configurar CORS en la infraestructura; la API no lo configura por sí sola.

## Autenticación

POST /api/Autenticacion/login es la ruta pública de autenticación. Emite un JWT de 30 minutos y limita el login a 10 intentos por minuto/IP. No existe un endpoint /me.

La API usa IPasswordHasher<Usuario> para hashes y excluye PasswordHash de respuestas JSON. Una cuenta inactiva, un rol distinto de los IDs oficiales 1/2, un nombre de rol que no corresponda o un conductor sin usuario vinculado son rechazados.

## Autorización

- Administrador: CRUD de buses, conductores, usuarios, roles, programaciones y programaciones activas por bus/día.
- Conductor: GET /api/Programaciones/mias; el backend filtra por la identidad del token y devuelve filas activas.
- Las demás operaciones requieren JWT y rol autorizado.

La autorización está en los controladores del servidor; ocultar botones en React no sustituye esa comprobación.

## Validación y errores

El backend valida campos requeridos, capacidad positiva, enum, referencias existentes y horario de salida posterior a la entrada. Al crear o actualizar filas activas, conflictos de bus/día o de horario del conductor producen 409. Referencias o datos inválidos producen 400.

EstadoBus y EstadoConductor no se usan hoy para bloquear programaciones. La tabla auxiliar ProgramacionesActivasBusDia tampoco se sincroniza con Programaciones. La comprobación de horarios no está protegida contra dos solicitudes concurrentes.

MySQL duplicate-key 1062 produce 409. Los errores inesperados se registran y se devuelven como mensaje genérico 500.

## Operación segura

Los DAO usan consultas parametrizadas. Usa una cuenta MySQL con permisos mínimos, TLS fuera del desarrollo local y copias de seguridad. El SQL de la wiki es un script inicial, no una migración para bases de datos existentes.
