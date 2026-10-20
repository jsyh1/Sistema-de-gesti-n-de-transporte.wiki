
## 1. Objetivo

Este documento describe los requisitos previos, la configuración y los pasos necesarios para instalar y ejecutar el Sistema de Gestión de Transporte.

La aplicación permite administrar buses, conductores y horarios, además de consultar la programación semanal de acuerdo con los permisos del usuario.

## 2. Tecnologías utilizadas

El proyecto se desarrolla utilizando las siguientes tecnologías:

- **Backend:** .NET.
- **Frontend:** React.
- **Base de datos:** Microsoft SQL Server (motor definido para el proyecto).
- **API:** servicios REST para la comunicación entre el frontend y el backend.
- **Documentación de la API:** Swagger, si está habilitado en la configuración del backend.

## 3. Requisitos previos

Antes de ejecutar el proyecto, se debe contar con:

- Git para clonar el repositorio.
- El SDK de .NET compatible con el proyecto.
- Node.js y npm para ejecutar la aplicación React.
- Microsoft SQL Server.
- Una herramienta para administrar la base de datos, como SQL Server Management Studio.
- Un editor de código, como Visual Studio o Visual Studio Code.

Las versiones deben corresponder a las utilizadas en el proyecto. La versión de .NET puede verificarse en el archivo del proyecto y la de Node.js en la configuración del frontend.

## 4. Obtener el código fuente

Clonar el repositorio:

```bash
git clone https://github.com/jsyh1/Sistema-de-gesti-n-de-transporte.git