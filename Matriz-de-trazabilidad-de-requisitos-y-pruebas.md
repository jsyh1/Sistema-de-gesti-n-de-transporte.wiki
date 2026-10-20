
## 1. Objetivo

La matriz de trazabilidad permite relacionar los requisitos del Sistema de Gestión de Transporte con el diseño, la implementación y las pruebas del proyecto.

Su finalidad es facilitar la verificación de que las funcionalidades solicitadas estén contempladas en la documentación y cuenten con evidencia de implementación y validación.

## 2. Convenciones

El estado de cada requisito se debe actualizar después de revisar el código y ejecutar las pruebas.

| Estado | Significado |
|---|---|
| Pendiente | Todavía no se ha verificado la implementación o la prueba. |
| En desarrollo | La funcionalidad se está implementando. |
| Implementado | La funcionalidad existe en el código, pero su validación debe registrarse por separado. |
| Probado | Se ejecutó el caso de prueba y se registró su resultado. |
| Aprobado | La prueba se ejecutó y el resultado cumplió el criterio de aceptación. |
| No aplica | El requisito no forma parte del alcance confirmado. Debe justificarse. |

No se debe marcar un requisito como aprobado únicamente porque exista una clase, un endpoint o una pantalla relacionada.

## 3. Matriz principal

| ID | Requisito | Caso de uso relacionado | Implementación que se debe identificar | Caso de prueba sugerido | Estado |
|---|---|---|---|---|---|
| RF-01 | Registrar buses | CU-01 Gestionar buses | Endpoint, servicio y persistencia de buses | TC-01 Registro válido y campos obligatorios | Pendiente de verificar |
| RF-02 | Modificar buses | CU-01 Gestionar buses | Endpoint y lógica de actualización de buses | TC-02 Actualización de un bus existente | Pendiente de verificar |
| RF-03 | Eliminar buses | CU-01 Gestionar buses | Endpoint y validaciones de integridad | TC-03 Eliminación válida y bus relacionado con asignaciones | Pendiente de verificar |
| RF-04 | Gestionar conductores | CU-02 Gestionar conductores | Endpoints, servicios y persistencia de conductores | TC-04 Registro y actualización de conductores | Pendiente de verificar |
| RF-05 | Crear programación de horarios | CU-03 Gestionar programación | Endpoint y lógica de programación semanal | TC-05 Crear programación válida | Pendiente de verificar |
| RF-06 | Asignar conductores | CU-03 Gestionar programación | Servicio y validación de conflictos de conductor | TC-06 Rechazar dos asignaciones simultáneas para un conductor | Pendiente de verificar |
| RF-07 | Consultar programación semanal | CU-04 Consultar programación | Endpoint de consulta y vista semanal | TC-07 Consultar una semana con asignaciones | Pendiente de verificar |
| RF-08 | Consultar programación individual | CU-05 Consultar programación propia | Endpoint y filtros por conductor autenticado | TC-08 El conductor consulta su programación | Pendiente de verificar |
| RF-09 | Validar disponibilidad | CU-03 Gestionar programación | Validaciones de bus y conductor | TC-09 Rechazar un bus o conductor no disponible | Pendiente de verificar |
| RF-10 | Autenticar usuarios | CU-06 Iniciar sesión | Mecanismo de autenticación | TC-10 Credenciales válidas e inválidas | Pendiente de verificar |
| RF-11 | Autorizar operaciones por rol | CU-07 Controlar acceso | Políticas, roles o validaciones de autorización | TC-11 Rechazar a un conductor una operación exclusiva de administración | Pendiente de verificar |

Los identificadores CU y TC anteriores son propuestas para organizar la matriz. Deben asociarse con los nombres definitivos utilizados en los diagramas y en el plan de pruebas.

## 4. Trazabilidad de requisitos técnicos

| ID | Requisito técnico | Evidencia requerida | Verificación |
|---|---|---|---|
| RT-01 | Backend en .NET | Estructura del proyecto y archivos de configuración | Revisar el proyecto y su ejecución |
| RT-02 | Frontend en React | Estructura del frontend y dependencias | Ejecutar la interfaz |
| RT-03 | Base de datos SQL Server | Script, tablas y relaciones | Conectarse y consultar la base de datos |
| RT-04 | API REST | Endpoints documentados | Probar operaciones de la API |
| RT-05 | Documentación Swagger | Interfaz o definición de la API, si está habilitada | Revisar los endpoints documentados |
| RT-06 | Inyección de dependencias | Configuración y clases involucradas | Inspección del código |
| RT-07 | Principios SOLID y Clean Code | Organización y responsabilidades del código | Revisión técnica |
| RT-08 | Pruebas unitarias | Código de pruebas y resultados de ejecución | Ejecutar el conjunto de pruebas |
| RT-09 | Manejo de errores | Respuestas de la API y tratamiento de excepciones | Probar escenarios válidos e inválidos |
| RT-10 | Seguridad | Configuración y controles de acceso | Ejecutar pruebas de autenticación y autorización |
| RT-11 | Integridad de la programación | Validaciones de negocio y de datos | Ejecutar pruebas de conflictos y disponibilidad |

## 5. Casos de prueba recomendados

Los siguientes casos sirven como base para el plan de pruebas. Cada uno debe tener datos de entrada, pasos de ejecución, resultado esperado, resultado obtenido y evidencia.

### TC-01. Registro de bus

**Objetivo:** comprobar el registro de un bus con datos válidos.

**Precondiciones:** existe un usuario autorizado y la base de datos está disponible.

**Pasos:**

1. Abrir la gestión de buses.
2. Ingresar identificación, modelo, capacidad y estado válidos.
3. Guardar el registro.
4. Consultar el bus creado.

**Resultado esperado:** el bus se registra y puede consultarse.

### TC-02. Identificador de bus duplicado

**Objetivo:** comprobar que no se permita duplicar el identificador único de un bus.

**Pasos:**

1. Registrar un bus.
2. Intentar registrar otro con el mismo identificador.
3. Consultar el resultado.

**Resultado esperado:** la segunda operación se rechaza y se informa el conflicto.

### TC-03. Conductor ocupado

**Objetivo:** comprobar que un conductor no quede asignado a más de un bus durante el mismo horario.

**Pasos:**

1. Crear una asignación válida para un conductor.
2. Intentar asignar el mismo conductor a otro bus en un horario que se solape.
3. Verificar el resultado.

**Resultado esperado:** la segunda asignación se rechaza.

### TC-04. Bus no disponible

**Objetivo:** verificar que no se asigne un bus cuyo estado no permita programarlo.

**Pasos:**

1. Seleccionar un bus en un estado incompatible con una nueva asignación.
2. Intentar crear la programación.
3. Verificar el resultado.

**Resultado esperado:** el sistema rechaza la asignación y explica el motivo.

### TC-05. Un bus con más de un horario diario

**Objetivo:** comprobar la restricción diaria definida para los buses.

**Pasos:**

1. Crear una asignación para un bus y un día de la semana.
2. Intentar crear otra asignación para ese mismo bus y día.
3. Verificar el resultado.

**Resultado esperado:** si aplica la restricción de un solo horario diario, el sistema rechaza la segunda asignación.

### TC-06. Acceso de conductor a funciones administrativas

**Objetivo:** verificar que un conductor no pueda realizar operaciones reservadas al administrador.

**Pasos:**

1. Iniciar sesión con una cuenta de conductor.
2. Intentar realizar una operación administrativa.
3. Verificar la respuesta del backend.

**Resultado esperado:** la operación se rechaza por falta de permisos.

### TC-07. Consulta de programación propia

**Objetivo:** verificar que el conductor pueda consultar su propia programación.

**Pasos:**

1. Iniciar sesión como conductor.
2. Consultar la programación individual o semanal.
3. Revisar las asignaciones mostradas.

**Resultado esperado:** se muestra la programación que corresponde al conductor autenticado.

### TC-08. Error de validación

**Objetivo:** verificar el comportamiento cuando faltan datos obligatorios.

**Pasos:**

1. Abrir un formulario de registro o programación.
2. Omitir uno o más campos obligatorios.
3. Intentar guardar.

**Resultado esperado:** el sistema rechaza la solicitud e informa qué dato debe corregirse.

## 6. Registro de resultados

Registrar cada ejecución en la siguiente tabla:

| ID de prueba | Fecha | Responsable | Resultado obtenido | Estado | Evidencia |
|---|---|---|---|---|---|
| TC-01 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-02 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-03 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-04 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-05 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-06 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-07 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |
| TC-08 | Pendiente | Pendiente | Pendiente de ejecución | Pendiente | Pendiente |

Los valores de ejemplo deben reemplazarse con los resultados reales de las pruebas.

## 7. Relación con los diagramas de la Wiki

La matriz debe mantenerse relacionada con los siguientes documentos:

- Diagrama de casos de uso.
- Diagrama de actividad.
- Diagrama de secuencia.
- Diagrama de arquitectura.
- Diagrama de clases de dominio.
- Diagrama relacional.
- Documentación de la API REST.
- Plan de pruebas.

Los nombres definitivos de los casos de uso deben coincidir con los que aparecen en el diagrama de casos de uso.

## 8. Criterio de cierre

Un requisito se considera verificado cuando:

1. Se identifica su implementación.
2. Se relaciona con el caso de uso correspondiente.
3. Se define al menos una prueba cuando sea verificable mediante pruebas.
4. Se ejecuta la prueba.
5. Se registra el resultado y la evidencia.
6. Se corrigen los defectos detectados y se repite la prueba cuando sea necesario.