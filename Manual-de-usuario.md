# Manual de usuario

## Roles

- **Administrador (rol ID 1):** administra buses, conductores, usuarios, roles y programaciones.
- **Conductor (rol ID 2):** consulta sus programaciones activas desde su panel.
- Las cuentas inactivas, roles no oficiales y cuentas Conductor sin conductor vinculado no inician sesión.

## Inicio y cierre de sesión

1. Abre el cliente y escribe el nombre de usuario y la contraseña asignados.
2. Al iniciar sesión, la API devuelve un token JWT válido durante 30 minutos.
3. La aplicación conserva el token durante la sesión del navegador y vuelve al login cuando recibe un 401.
4. Usa la opción de cerrar sesión al terminar.

La API no tiene un endpoint separado para consultar el perfil actual; el cliente usa los datos devueltos por login.

## Administrar recursos

Con rol Administrador puedes listar, crear, editar y eliminar buses y conductores. La API valida campos obligatorios, capacidad positiva y enums válidos. La base de datos rechaza identificadores de bus o licencias duplicados.

También puedes administrar usuarios y roles. Las contraseñas se reciben para crear o cambiar credenciales, se almacenan con hash y no se incluyen en las respuestas.

## Programaciones

En Programaciones puedes crear, consultar, editar y eliminar asignaciones de bus, conductor, día, horas y estado Activa.

La API rechaza con 400 los días o referencias inválidas y los horarios cuya salida no sea posterior a la entrada. Devuelve 409 si una programación activa repetiría el bus en ese día o solaparía al conductor con otra programación activa del mismo día. Una programación inactiva no participa en esos conflictos.

Los estados del bus y del conductor se pueden administrar, pero actualmente no bloquean una asignación. La tabla ProgramacionesActivasBusDia se administra aparte y no se actualiza automáticamente al modificar Programaciones.

## Panel del conductor

El conductor consulta solo sus programaciones activas. El servidor obtiene la identidad del token y filtra por el conductor vinculado a esa cuenta. No se permite escoger desde el cliente la agenda de otro conductor.
