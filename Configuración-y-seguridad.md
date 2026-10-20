
## 1. Objetivo

Este documento describe las consideraciones de configuración y seguridad del Sistema de Gestión de Transporte.

La aplicación utiliza un backend .NET, una interfaz React y una base de datos SQL Server. Por lo tanto, la seguridad debe contemplarse en la comunicación entre sus componentes, en el almacenamiento de información y en el control de acceso a las operaciones.

## 2. Gestión de la configuración

Los parámetros de configuración deben mantenerse separados del código fuente cuando contengan información sensible o dependan del entorno de ejecución.

Entre estos parámetros se encuentran:

- Cadena de conexión a SQL Server.
- Credenciales utilizadas por la aplicación.
- Configuración de autenticación.
- Claves secretas y parámetros de firma de tokens, si se utiliza JWT.
- Direcciones de los servicios y parámetros específicos del entorno.

Los nombres concretos de las variables deben corresponder a los definidos en el proyecto.

## 3. Protección de credenciales

Se deben aplicar las siguientes medidas:

1. No publicar contraseñas reales en archivos de configuración versionados.
2. Utilizar variables de entorno o un mecanismo seguro de administración de secretos.
3. No guardar contraseñas en texto plano.
4. Limitar los permisos de las cuentas utilizadas para conectarse a SQL Server.
5. Cambiar las credenciales de ejemplo antes de utilizar el sistema fuera del entorno de desarrollo.
6. No incluir tokens de acceso en capturas, documentación pública o registros.

## 4. Autenticación

La autenticación permite verificar la identidad del usuario antes de permitirle acceder a las funcionalidades protegidas.

El sistema debe:

- Verificar las credenciales mediante el mecanismo implementado.
- Rechazar las credenciales inválidas.
- Impedir el acceso no autenticado a las operaciones protegidas.
- Gestionar adecuadamente la sesión o el mecanismo de autenticación utilizado.

La prueba técnica recomienda JWT para la gestión de sesiones. Si el proyecto utiliza JWT, esta sección debe documentar el flujo de emisión, validación y expiración del token, sin incluir claves ni tokens reales.

## 5. Autorización por roles

La autorización determina las operaciones que puede realizar cada usuario.

| Operación | Administrador | Conductor |
|---|---|---|
| Consultar buses | Según permisos implementados | Según permisos implementados |
| Registrar buses | Permitido según la prueba técnica | No autorizado |
| Modificar buses | Permitido según la prueba técnica | No autorizado |
| Eliminar buses | Permitido según la prueba técnica | No autorizado |
| Gestionar conductores | Permitido según la prueba técnica | No autorizado |
| Crear o modificar programación | Permitido según la prueba técnica | No autorizado |
| Consultar programación semanal | Permitido | Según permisos y alcance de consulta |
| Consultar programación propia | Según permisos implementados | Permitido |
| Modificar programación de otros conductores | Según permisos implementados | No autorizado |

Las filas indicadas como dependientes de los permisos implementados deben confirmarse con el código y la configuración reales.

La validación de permisos debe realizarse en el backend. Ocultar botones en React no constituye por sí solo un control de autorización suficiente.

## 6. Seguridad de la API

Los endpoints que gestionan información o modifican asignaciones deben estar protegidos según su función.

Se debe verificar que:

- Las operaciones protegidas exijan autenticación.
- Los permisos se validen antes de ejecutar la operación.
- Los datos de entrada se validen en el backend.
- Los identificadores de recursos no permitan acceder a información ajena al usuario.
- Los errores no revelen contraseñas, tokens, cadenas de conexión ni detalles internos sensibles.

## 7. Integridad de la programación

Las validaciones de negocio deben impedir asignaciones incompatibles.

Antes de guardar una programación, el sistema debe comprobar:

- Que el bus exista.
- Que el conductor exista.
- Que el bus esté disponible para la asignación.
- Que el conductor esté disponible para el horario.
- Que no exista una asignación incompatible para el mismo bus.
- Que el conductor no esté asignado simultáneamente a otro bus.
- Que se respeten las restricciones del modelo de datos.

Estas validaciones deben ser consistentes al crear o modificar asignaciones. Cuando sea necesario, se deben complementar con restricciones y transacciones de base de datos para proteger la integridad de la información.

## 8. Seguridad de SQL Server

Se recomienda:

- Utilizar consultas parametrizadas para evitar inyecciones SQL.
- Asignar a la aplicación únicamente los permisos necesarios.
- Evitar utilizar cuentas administrativas de SQL Server para el funcionamiento ordinario.
- Mantener protegidas las credenciales de conexión.
- Validar restricciones de integridad y relaciones entre tablas.
- Evitar la exposición de datos de conexión en los mensajes de error.

## 9. Manejo de errores

La aplicación debe diferenciar los errores de validación, autenticación, autorización y procesamiento.

Como referencia, una API REST puede utilizar:

- `400 Bad Request`: solicitud inválida.
- `401 Unauthorized`: falta de autenticación válida.
- `403 Forbidden`: el usuario autenticado no tiene permiso.
- `404 Not Found`: recurso no encontrado.
- `409 Conflict`: conflicto con el estado o las restricciones de los datos.
- `500 Internal Server Error`: error interno no esperado.

La utilización de cada código debe corresponder al diseño real de la API.

## 10. Lista de verificación

- [ ] La cadena de conexión está protegida.
- [ ] Las credenciales no están expuestas en el repositorio.
- [ ] Las operaciones protegidas requieren autenticación.
- [ ] Los permisos por rol se verifican en el backend.
- [ ] Los conductores solo pueden consultar la programación que les corresponde.
- [ ] La asignación de buses y conductores valida disponibilidad y conflictos.
- [ ] Los errores no revelan información sensible.
- [ ] Se utilizan consultas SQL seguras.
- [ ] Las medidas documentadas fueron verificadas contra la implementación.

## 11. Alcance

Este documento establece las medidas que deben verificarse. La presencia de una recomendación aquí no demuestra por sí sola que ya esté implementada.