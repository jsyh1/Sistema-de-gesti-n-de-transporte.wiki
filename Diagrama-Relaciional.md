<img width="713" height="490" alt="image" src="https://github.com/user-attachments/assets/10d87707-a1b1-41f6-8932-15f96326424b" /><html>
<body>
<!--StartFragment--><html><head></head><body><h1><span><span>Base de datos — Sistema de Gestión de Transporte</span></span></h1><h2><span><span>1. Descripción general</span></span></h2><p><span><span>La base de datos </span></span><code><span><span>ProgramacionBuses</span></span></code><span><span> almacena la información necesaria para administrar los usuarios, roles, buses, conductores y programaciones de un sistema de transporte.</span></span></p><p><span><span>Está desarrollada en </span></span><strong><span><span>MySQL</span></span></strong><span><span>, utiliza el motor de almacenamiento </span></span><strong><span><span>InnoDB</span></span></strong><span><span> y define restricciones de integridad para mantener la consistencia de los datos.</span></span></p><h3><span><span>Características principales</span></span></h3><ul><li><p><span><span>Gestión de roles y usuarios.</span></span></p></li><li><p><span><span>Registro y control del estado de los buses.</span></span></p></li><li><p><span><span>Registro y control del estado de los conductores.</span></span></p></li><li><p><span><span>Administración de programaciones por día de la semana y horario.</span></span></p></li><li><p><span><span>Control de los días en los que un bus tiene una programación activa.</span></span></p></li><li><p><span><span>Relaciones mediante claves foráneas.</span></span></p></li><li><p><span><span>Validaciones mediante restricciones </span></span><code><span><span>CHECK</span></span></code><span><span>.</span></span></p></li><li><p><span><span>Identificadores autoincrementales para las entidades principales.</span></span></p></li></ul><h2><span><span>2. Creación de la base de datos</span></span></h2><p><span><span>La base de datos se crea con codificación </span></span><code><span><span>utf8mb4</span></span></code><span><span> y la intercalación </span></span><code><span><span>utf8mb4_unicode_ci</span></span></code><span><span>, que permiten almacenar caracteres Unicode.</span></span></p><pre><code><span><span>CREATE DATABASE IF NOT EXISTS ProgramacionBuses
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE ProgramacionBuses;</span></span></code></pre><p><span><span>La instrucción </span></span><code><span><span>USE</span></span></code><span><span> selecciona la base de datos en la que se ejecutarán las siguientes operaciones.</span></span></p><blockquote><p><strong><span><span>Importante:</span></span></strong><span><span> </span></span><code><span><span>IF NOT EXISTS</span></span></code><span><span> evita crear nuevamente la base de datos si ya existe, pero no elimina ni reconstruye las tablas existentes.</span></span></p></blockquote><h2><span><span>3. Estructura de las tablas</span></span></h2><h3><span><span>3.1. Roles</span></span></h3><p><span><span>Almacena los roles disponibles dentro del sistema.</span></span></p>
Campo | Tipo | Descripción
-- | -- | --
Id | INT | Clave primaria autoincremental.
Nombre | VARCHAR(30) | Nombre único del rol.

<p><span><span>Entre las validaciones más importantes están la capacidad positiva de los buses, los estados permitidos, los días válidos y el orden de las horas de las programaciones.</span></span></p><h2><span><span>6. Script SQL completo</span></span></h2><p><span><span>El siguiente script crea la base de datos, las seis tablas, sus restricciones y los dos roles iniciales.</span></span></p><pre><code><span><span>CREATE DATABASE IF NOT EXISTS ProgramacionBuses
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE ProgramacionBuses;

CREATE TABLE Roles (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(30) NOT NULL UNIQUE
) ENGINE = InnoDB;

CREATE TABLE Usuarios (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    NombreUsuario VARCHAR(50) NOT NULL UNIQUE,
    PasswordHash VARCHAR(255) NOT NULL,
    Activo BOOLEAN NOT NULL DEFAULT TRUE,
    RolId INT NOT NULL,
    CONSTRAINT FK_Usuarios_Roles
        FOREIGN KEY (RolId) REFERENCES Roles(Id)
) ENGINE = InnoDB;

CREATE TABLE Buses (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    NumeroIdentificacion VARCHAR(20) NOT NULL UNIQUE,
    Modelo VARCHAR(50) NOT NULL,
    Capacidad INT NOT NULL,
    Estado VARCHAR(30) NOT NULL DEFAULT 'Disponible',
    CONSTRAINT CK_Buses_Capacidad CHECK (Capacidad &gt; 0),
    CONSTRAINT CK_Buses_Estado CHECK (
        Estado IN (
            'Disponible',
            'Asignado',
            'EnMantenimiento',
            'FueraDeServicio'
        )
    )
) ENGINE = InnoDB;

CREATE TABLE Conductores (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(100) NOT NULL,
    NumeroLicencia VARCHAR(30) NOT NULL UNIQUE,
    Estado VARCHAR(30) NOT NULL DEFAULT 'Disponible',
    UsuarioId INT NULL UNIQUE,
    CONSTRAINT FK_Conductores_Usuarios
        FOREIGN KEY (UsuarioId) REFERENCES Usuarios(Id),
    CONSTRAINT CK_Conductores_Estado CHECK (
        Estado IN ('Disponible', 'Asignado', 'Descanso', 'Inactivo')
    )
) ENGINE = InnoDB;

CREATE TABLE Programaciones (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    BusId INT NOT NULL,
    ConductorId INT NOT NULL,
    DiaSemana VARCHAR(10) NOT NULL,
    HoraEntrada TIME NOT NULL,
    HoraSalida TIME NOT NULL,
    Activa BOOLEAN NOT NULL DEFAULT TRUE,
    FechaCreacion DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT FK_Programaciones_Buses
        FOREIGN KEY (BusId) REFERENCES Buses(Id),
    CONSTRAINT FK_Programaciones_Conductores
        FOREIGN KEY (ConductorId) REFERENCES Conductores(Id),
    CONSTRAINT CK_Programaciones_DiaSemana CHECK (
        DiaSemana IN (
            'Lunes', 'Martes', 'Miercoles', 'Jueves',
            'Viernes', 'Sabado', 'Domingo'
        )
    ),
    CONSTRAINT CK_Programaciones_Horario
        CHECK (HoraSalida &gt; HoraEntrada)
) ENGINE = InnoDB;

CREATE TABLE ProgramacionesActivasBusDia (
    BusId INT NOT NULL,
    DiaSemana VARCHAR(10) NOT NULL,
    PRIMARY KEY (BusId, DiaSemana),
    CONSTRAINT FK_Activas_Buses
        FOREIGN KEY (BusId) REFERENCES Buses(Id),
    CONSTRAINT CK_Activas_DiaSemana CHECK (
        DiaSemana IN (
            'Lunes', 'Martes', 'Miercoles', 'Jueves',
            'Viernes', 'Sabado', 'Domingo'
        )
    )
) ENGINE = InnoDB;

-- Crear primero los roles porque Usuarios.RolId tiene una clave foránea hacia Roles.Id.
-- La API utiliza los identificadores 1 y 2 para Administrador y Conductor.
INSERT INTO Roles (Id, Nombre)
VALUES
    (1, 'Administrador'),
    (2, 'Conductor');

-- Crear el usuario después de que exista el rol con Id = 1.
INSERT INTO Usuarios
    (NombreUsuario, PasswordHash, Activo, RolId)
VALUES
    (
        'Administrador',
        'AQAAAAIAAYagAAAAEJI+6jMAUGOm61kO3LdMQfRn8GNIZz5jICtsYju82OlrsfyidALTYPnM48LjvXV/Xw==',
        TRUE,
        1
    );

</span></span></code></pre><h2><span><span>7. Consideraciones de ejecución</span></span></h2><ul><li><p><span><span>Ejecutar el script en un servidor MySQL con permisos para crear bases de datos y tablas.</span></span></p></li><li><p><span><span>El script está pensado para crear la estructura inicial; no elimina tablas existentes ni debe considerarse una migración automática.</span></span></p></li><li><p><span><span>Ejecutar el </span></span><code><span><span>INSERT</span></span></code><span><span> de roles una sola vez en una instalación inicial para evitar conflictos con la restricción </span></span><code><span><span>UNIQUE</span></span></code><span><span> de </span></span><code><span><span>Roles.Nombre</span></span></code><span><span>.</span></span></p></li><li><p><span><span>Las contraseñas deben almacenarse como hashes seguros, no como texto plano.</span></span></p></li><li><p><span><span>Las restricciones </span></span><code><span><span>CHECK</span></span></code><span><span> requieren una versión de MySQL que las aplique efectivamente.</span></span></p></li></ul><h2><span><span>8. Resultado esperado</span></span></h2><p><span><span>Al finalizar la ejecución inicial, la base de datos </span></span><code><span><span>ProgramacionBuses</span></span></code><span><span> tendrá seis tablas relacionadas y dos roles predefinidos: </span></span><code><span><span>Administrador</span></span></code><span><span> y </span></span><code><span><span>Conductor</span></span></code><span><span>.</span></span></p><p><span><span>Esta estructura proporciona la persistencia de datos para los módulos de usuarios, roles, buses, conductores y programación de operaciones del sistema de transporte.</span></span></p></body></html><!--EndFragment-->
</body>
</html>