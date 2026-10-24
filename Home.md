# Sistema de gestión de transporte

RUTA24 administra buses, conductores, usuarios, roles y programaciones semanales. El repositorio contiene una API ASP.NET Core sobre .NET 10, un cliente React con TypeScript y persistencia MySQL mediante DAOs.

## Estado de la documentación

Esta wiki describe el comportamiento presente en el código. Las reglas no implementadas se señalan como pendientes. Las imágenes UML son referencias de diseño y no prevalecen sobre el contrato REST ni la implementación.

## Documentos

- [Guía de instalación y ejecución](Guía-de-instalación-y-ejecución)
- [Manual de usuario](Manual-de-usuario)
- [Requisitos funcionales y no funcionales](Requisitos-funcionales-y-no-funcionales)
- [Documentación de la API REST](Documentación-de-la-API-REST)
- [Configuración y seguridad](Configuración-y-seguridad)
- [Diccionario de datos](Diccionario-de-datos)
- [Diagrama relacional y script SQL](Diagrama-Relaciional)
- [Plan de pruebas](Plan-de-pruebas)
- [Matriz de trazabilidad](Matriz-de-trazabilidad-de-requisitos-y-pruebas)

## Revisión de los diagramas

Se inspeccionaron las ocho imágenes PNG enlazadas en la wiki. Tres contienen un mxfile de diagrams.net con fuente PlantUML incrustada (arquitectura, casos de uso y clases); las otras cinco no contienen fuente textual PNG recuperable. La fuente de arquitectura describe SQL Server, Entity Framework Core y repositorios, mientras el proyecto usa MySQL, MySqlConnector y DAOs. La fuente de clases no incluye AutenticacionController ni AutenticacionService. Los diagramas de actividad, negocio y secuencia representan validaciones por estado Disponible que la API aún no aplica. Las imágenes se conservan sin cambios; sus partes discrepantes deben entenderse como diseño y no como comportamiento implementado.

Consulta las páginas de requisitos y API para conocer el comportamiento actual.
