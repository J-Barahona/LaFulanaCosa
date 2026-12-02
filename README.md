
# 🍽️ La Fulana Cosa

## Sistema de Gestión Inteligente de Reservas y Disponibilidad de Mesas

## 📋 Descripción del proyecto

Sistema web desarrollado para el restaurante La Fulana Cosa, ubicado en Nicoya, Guanacaste, Costa Rica.

El sistema permitirá centralizar la gestión de reservaciones, automatizar la validación de disponibilidad, optimizar la asignación de mesas y controlar la llegada y salida de los clientes.

La aplicación será de uso interno del restaurante y funcionará de manera local, sin depender de una conexión permanente a internet.

## 🎯 Objetivos

- Centralizar la información de las reservaciones.
- Evitar conflictos de horarios y asignaciones duplicadas.
- Optimizar la asignación de mesas mediante el algoritmo Best-Fit.
- Facilitar el control de llegada y salida de clientes.
- Generar información histórica e indicadores de ocupación.
- Garantizar la seguridad y trazabilidad de las operaciones.

## 📦 Módulos del sistema

| Módulo | Descripción |
|---|---|
| 01. Gestión de Reservaciones y Clientes | Registro, modificación, cancelación y confirmación de reservaciones. |
| 02. Disponibilidad y Asignación Inteligente de Mesas | Consulta de disponibilidad, asignación Best-Fit y validación de conflictos. |
| 03. Administración de Mesas e Infraestructura | Configuración de mesas, zonas, capacidades, horarios y turnos. |
| 04. Operación de Recepción y Control de Llegadas | Registro de check-in, check-out y liberación de mesas. |
| 05. Historial, Reportes y Planificación | Consulta de agendas, historial e indicadores de ocupación. |
| 06. Seguridad, Auditoría y Administración | Autenticación, permisos por rol y bitácoras de auditoría. |

## 🛠️ Tecnologías

| Tecnología | Aplicación |
|---|---|
| C# | Lenguaje de programación |
| ASP.NET Core MVC 10 | Framework de desarrollo web |
| Entity Framework Core | Acceso y persistencia de datos |
| SQL Server 2025 Express | Gestión de base de datos |
| HTML5 | Estructura de interfaces |
| CSS3 | Diseño visual |
| JavaScript | Interactividad y validaciones |
| Bootstrap | Componentes visuales |
| ASP.NET Core Identity | Autenticación y autorización |
| Visual Studio | Entorno de desarrollo |
| Git y GitHub | Control de versiones |

## 🏗️ Arquitectura del sistema

El sistema utilizará el patrón arquitectónico Modelo-Vista-Controlador (MVC), separando la presentación, la lógica de negocio y el acceso a los datos.

```mermaid
flowchart TD
    A[Administrador / Recepción] --> B[Navegador web]
    B <--> C[Vistas Razor]
    C <--> D[Controladores MVC]
    D <--> E[Servicios y lógica de negocio]
    E <--> F[Entity Framework Core]
    F <--> G[(SQL Server 2025 Express)]
```

## 🔐 Seguridad

- Autenticación mediante cuentas individuales.
- Contraseñas almacenadas mediante hashing.
- Autorización basada en roles.
- Validación de datos en el servidor.
- Control de sesiones.
- Registro de operaciones mediante bitácoras.
- Aplicación del principio de mínimo privilegio.

### Perfiles de usuario

| Perfil | Responsabilidad |
|---|---|
| Administrador | Configuración, administración, seguridad y supervisión del sistema. |
| Recepción | Gestión de reservaciones, consulta de disponibilidad y control de llegadas y salidas. |

## 🎨 Identidad visual

La interfaz estará basada en los colores representativos del restaurante.

| Color | Código hexadecimal | Aplicación |
|---|---|---|
| Rojo | #B71C1C | Color principal y botones |
| Negro | #212121 | Navegación y textos |
| Verde | #2E7D32 | Confirmaciones y disponibilidad |
| Blanco | #FFFFFF | Fondos y formularios |

Tipografía propuesta: Roboto.

## 🌿 Control de versiones

El equipo utilizará Git y GitHub para administrar el código fuente mediante la siguiente estructura de ramas:

| Rama | Propósito |
|---|---|
| main | Versiones estables del sistema |
| develop | Integración de funcionalidades |
| feature/* | Desarrollo de nuevas funcionalidades |
| fix/* | Corrección de errores |

### Convención de commits

- `feat:` Nueva funcionalidad.
- `fix:` Corrección de errores.
- `docs:` Actualización de documentación.
- `style:` Cambios de presentación.
- `refactor:` Mejoras en la estructura del código.
- `test:` Creación o modificación de pruebas.

Los cambios serán integrados mediante Pull Requests y revisión del equipo.

## 📁 Estructura propuesta del proyecto

```text
LaFulanaCosa/
├── Controllers/
├── Models/
├── Views/
├── Services/
├── Data/
├── ViewModels/
├── Migrations/
├── wwwroot/
├── Program.cs
├── appsettings.json
└── README.md
```

## 📚 Documentación del proyecto

| Código | Documento |
|---|---|
| IN01 | Documento de Alcance y Aceptación |
| IN02 | Estudio de Factibilidad |
| AN01 | Documento de Especificación de Requerimientos |
| DN01 | Documento de Arquitectura |

## 👥 Equipo de desarrollo

| Integrante | Rol |
|---|---|
| Joshua Ignacio Calderón Barahona | Analista de datos y requerimientos no funcionales |
| Simone Alari Calderón | Líder de proyecto y contacto principal con el cliente |
| Isaac Quesada | Desarrollador y responsable de calidad |

## 🏫 Información académica

**Universidad:** Universidad Fidélitas

**Carrera:** Ingeniería en Sistemas de Computación

**Cliente:** Restaurante La Fulana Cosa

**Patrocinador:** Davide Dondi

**Periodo:** 2026-2027

## 📌 Estado del proyecto

- [x] Identificación de necesidades.
- [x] Definición del alcance.
- [x] Estudio de factibilidad.
- [x] Especificación de requerimientos.
- [ ] Validación del diseño de arquitectura.
- [ ] Diseño definitivo de base de datos.
- [ ] Desarrollo de módulos.
- [ ] Pruebas funcionales y de integración.
- [ ] Capacitación de usuarios.
- [ ] Implantación del sistema.

## © Derechos y uso

Repositorio privado de uso académico y desarrollo del sistema para el restaurante La Fulana Cosa.

Universidad Fidélitas | Costa Rica
