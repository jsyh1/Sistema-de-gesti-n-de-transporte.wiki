<img width="821" height="420" alt="image" src="https://github.com/user-attachments/assets/bb7945f4-916d-4815-a5e0-f59783689dac" />


CREATE DATABASE IF NOT EXISTS ProgramacionBuses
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
        CHECK (Capacidad > 0),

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
        CHECK (HoraSalida > HoraEntrada)
) ENGINE = InnoDB;

-- =============================================
-- 6. UN TURNO ACTIVO POR BUS Y DIA
-- Compatible con MySQL 8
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
    ('Conductor');
