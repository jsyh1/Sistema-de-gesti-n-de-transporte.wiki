<img width="821" height="420" alt="image" src="https://github.com/user-attachments/assets/bb7945f4-916d-4815-a5e0-f59783689dac" />

<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Base de datos — Programación de Buses</span></h1><h2><span>Descripción</span></h2><p><span>La base de datos </span><code><span>ProgramacionBuses</span></code><span> almacena la información de los usuarios, roles, buses, conductores y programaciones semanales del sistema.</span></p><p><span>Está diseñada para </span><strong><span>MySQL 8</span></strong><span> y utiliza el motor de almacenamiento InnoDB para garantizar la integridad referencial mediante claves primarias y foráneas.</span></p><h2><span>Script de creación</span></h2><p><span>El siguiente script crea la base de datos, las tablas, las restricciones y los roles iniciales.</span></p><pre><code><span>CREATE DATABASE IF NOT EXISTS ProgramacionBuses
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE ProgramacionBuses;

-- =============================================
-- 1. TABLA: Roles
-- =============================================
CREATE TABLE Roles (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(30) NOT NULL UNIQUE
) ENGINE = InnoDB;

-- =============================================
-- 2. TABLA: Usuarios
-- =============================================
CREATE TABLE Usuarios (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    NombreUsuario VARCHAR(50) NOT NULL UNIQUE,
    PasswordHash VARCHAR(255) NOT NULL,
    Activo BOOLEAN NOT NULL DEFAULT TRUE,
    RolId INT NOT NULL,

    CONSTRAINT FK_Usuarios_Roles
        FOREIGN KEY (RolId)
        REFERENCES Roles(Id)
) ENGINE = InnoDB;

-- =============================================
-- 3. TABLA: Buses
-- =============================================
CREATE TABLE Buses (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    NumeroIdentificacion VARCHAR(20) NOT NULL UNIQUE,
    Modelo VARCHAR(50) NOT NULL,
    Capacidad INT NOT NULL,
    Estado INT NOT NULL DEFAULT 0,

    CONSTRAINT CK_Buses_Capacidad
        CHECK (Capacidad &gt; 0),

    CONSTRAINT CK_Buses_Estado
        CHECK (Estado IN (0, 1, 2, 3))
) ENGINE = InnoDB;

-- =============================================
-- 4. TABLA: Conductores
-- =============================================
CREATE TABLE Conductores (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    Nombre VARCHAR(100) NOT NULL,
    NumeroLicencia VARCHAR(30) NOT NULL UNIQUE,
    Estado INT NOT NULL DEFAULT 0,
    UsuarioId INT NULL UNIQUE,

    CONSTRAINT FK_Conductores_Usuarios
        FOREIGN KEY (UsuarioId)
        REFERENCES Usuarios(Id),

    CONSTRAINT CK_Conductores_Estado
        CHECK (Estado IN (0, 1, 2, 3))
) ENGINE = InnoDB;

-- =============================================
-- 5. TABLA: Programaciones
-- =============================================
CREATE TABLE Programaciones (
    Id INT AUTO_INCREMENT PRIMARY KEY,
    BusId INT NOT NULL,
    ConductorId INT NOT NULL,
    DiaSemana TINYINT NOT NULL,
    HoraEntrada TIME NOT NULL,
    HoraSalida TIME NOT NULL,
    Activa BOOLEAN NOT NULL DEFAULT TRUE,
    FechaCreacion DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT FK_Programaciones_Buses
        FOREIGN KEY (BusId)
        REFERENCES Buses(Id),

    CONSTRAINT FK_Programaciones_Conductores
        FOREIGN KEY (ConductorId)
        REFERENCES Conductores(Id),

    CONSTRAINT CK_Programaciones_DiaSemana
        CHECK (DiaSemana BETWEEN 1 AND 7),

    CONSTRAINT CK_Programaciones_Horario
        CHECK (HoraSalida &gt; HoraEntrada)
) ENGINE = InnoDB;

-- =============================================
-- 6. TABLA AUXILIAR: Programaciones activas
-- =============================================
CREATE TABLE ProgramacionesActivasBusDia (
    BusId INT NOT NULL,
    DiaSemana TINYINT NOT NULL,

    PRIMARY KEY (BusId, DiaSemana),

    CONSTRAINT FK_Activas_Buses
        FOREIGN KEY (BusId)
        REFERENCES Buses(Id)
) ENGINE = InnoDB;

-- =============================================
-- 7. DATOS INICIALES: ROLES
-- =============================================
INSERT INTO Roles (Nombre)
VALUES
    ('Administrador'),
    ('Conductor');</span></code></pre><h2><span>Descripción de las tablas</span></h2>
Tabla | Descripción
-- | --
Roles | Define los roles de acceso al sistema.
Usuarios | Almacena nombres de usuario, hashes de contraseña, estado de la cuenta y rol.
Buses | Registra la identificación, el modelo, la capacidad y el estado de cada bus.
Conductores | Almacena los datos del conductor, su licencia, su estado y la cuenta asociada, si existe.
Programaciones | Registra los turnos semanales recurrentes de buses y conductores.
ProgramacionesActivasBusDia | Está destinada a controlar la unicidad de las programaciones activas por bus y día.

<h2><span>Reglas de integridad</span></h2><ol start="1"><li><p><span>Cada usuario tiene un rol.</span></p></li><li><p><span>El nombre de usuario, la identificación del bus y el número de licencia son únicos.</span></p></li><li><p><span>La capacidad del bus debe ser mayor que cero.</span></p></li><li><p><span>El día de la semana debe estar comprendido entre 1 y 7.</span></p></li><li><p><span>La hora de salida debe ser posterior a la hora de entrada.</span></p></li><li><p><span>Un bus no puede tener más de una programación activa por día de la semana.</span></p></li><li><p><span>Un conductor no puede tener turnos superpuestos el mismo día.</span></p></li><li><p><span>Los buses y conductores deben estar habilitados antes de asignarles una programación.</span></p></li></ol><p><strong><span>Nota técnica:</span></strong><span> la tabla </span><code><span>ProgramacionesActivasBusDia</span></code><span> necesita sincronizarse con </span><code><span>Programaciones</span></code><span> mediante lógica transaccional o mecanismos equivalentes. Su creación por sí sola no garantiza la regla de un turno activo por día. La validación de superposiciones de los conductores también debe implementarse en el backend.</span></p><h2><span>Consideraciones de seguridad</span></h2><p><span>Las contraseñas no deben almacenarse en texto plano. El campo </span><code><span>PasswordHash</span></code><span> debe guardar únicamente el hash producido por un mecanismo de autenticación seguro.</span></p></body></html><!--EndFragment-->
</body>
</html>