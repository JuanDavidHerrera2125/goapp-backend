# 🚀 GOAPPV2 - Backend

API REST desarrollada en Java y Spring Boot para la gestión operativa de jornadas laborales, asignación de tareas a agentes, control de tiempos y autenticación por sesiones.

## 🛠️ Stack Tecnológico
- **Lenguaje:** Java 17
- **Framework:** Spring Boot (REST APIs)
- **Seguridad y Sesiones:** Autenticación personalizada y manejo de códigos/sesiones (`AuthenticationController`, `InicializarSessionController`, `CodeController`)
- **Persistencia:** Base de datos relacional (Spring Data JPA / Hibernate)
- **Control de versiones:** Git & GitHub

## 📂 Módulos / Controladores Principales
- **`AuthenticationController.java`:** Inicio de sesión y validación de credenciales.
- **`InicializarSessionController.java`:** Apertura y gestión del estado de sesión operativa.
- **`CodeController.java`:** Generación aleatoria y validación de códigos de acceso/control.
- **`WorkdayController.java`:** Registro y seguimiento de jornadas laborales.
- **`ChronometerController.java`:** Control de tiempos y cronómetro de actividad.
- **`TasksController.java`:** Creación y asignación de tareas a agentes.
- **`PersonController.java`:** Gestión de datos personales (con manejo de referencias cíclicas en serialización).
- **`UserController.java`:** Administración de usuarios del sistema.

## ⚙️ Características Destacadas
- Arquitectura en capas orientada a servicios REST.
- Corrección de referencias cíclicas en la serialización JSON entre entidades (`Person` y `User`).
- Separación de responsabilidades entre gestión de usuarios, jornadas y tareas operativas.

## ▶️ Ejecución en local
1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/JuanDavidHerrera2125/goapp-backend.git](https://github.com/JuanDavidHerrera2125/goapp-backend.git)
