# Sistema de Quinielas de Fútbol

## Descripción

Este proyecto consiste en una aplicación web para la administración de quinielas de fútbol, donde los usuarios pueden inscribirse en competencias, registrar sus pronósticos sobre los resultados de los partidos y consultar su posición en la tabla de puntuaciones.

El sistema fue desarrollado como parte del curso EIF211 - Diseño e Implementación de Bases de Datos, con el propósito de aplicar los conocimientos adquiridos sobre bases de datos relacionales y su integración con una aplicación web.

## Funcionalidades

El sistema cuenta con dos tipos de usuarios: administrador y jugador.

**Administrador:**

- Creación y administración de quinielas.
- Registro y gestión de partidos.
- Actualización de resultados de los partidos.
- Administración de las competencias y puntuaciones.

**Jugador:**

- Registro e inicio de sesión.
- Consulta de quinielas disponibles.
- Inscripción en quinielas.
- Registro de pronósticos.
- Consulta de puntuaciones y ranking de jugadores.

## Tecnologías utilizadas

- Java 17.
- Spring Boot 3.2.5.
- Spring Security.
- Spring Data JPA.
- Microsoft SQL Server.
- Thymeleaf.
- HTML y CSS.
- Maven.

## Arquitectura del proyecto

La aplicación utiliza el patrón de arquitectura MVC (Modelo-Vista-Controlador), separando la lógica de negocio, el acceso a los datos y la interfaz de usuario.

El código fuente se encuentra organizado en los siguientes paquetes:

- `model`: entidades del sistema.
- `controller`: controladores de la aplicación.
- `service`: lógica de negocio.
- `repository`: acceso a la base de datos.
- `config`: configuración de seguridad.
- `templates`: vistas de la aplicación web.
- `static`: estilos e imágenes.

## Base de datos

La base de datos fue diseñada e implementada en Microsoft SQL Server y está compuesta por las siguientes tablas:

- USUARIO
- QUINIELA
- PARTIDO
- INSCRIPCION
- QUINIELA_PARTIDO
- PRONOSTICO
- PUNTUACION

Se implementaron procedimientos almacenados, claves primarias, claves foráneas y restricciones para gestionar las operaciones del sistema y mantener la integridad de los datos.

## Instalación y ejecución

### Requisitos

- Java JDK 17.
- Microsoft SQL Server.
- SQL Server Management Studio o una herramienta equivalente.
- Apache Maven.

### Pasos

1. Descargar o clonar el repositorio.
2. Ejecutar el archivo `Quiniela_Final.sql` en SQL Server para crear la base de datos.
3. Configurar la conexión a la base de datos en el archivo `application.properties`, utilizando credenciales locales.
4. Abrir una terminal en la carpeta que contiene el archivo `pom.xml`.
5. Ejecutar el siguiente comando:

   `mvn spring-boot:run`

6. Acceder a la aplicación desde el navegador mediante `http://localhost:8080`.

## Documentación

El repositorio incluye la documentación utilizada durante el desarrollo del proyecto:

- Diccionario de datos.
- Modelo entidad-relación.
- Esquema de la base de datos.
- Script SQL para la creación de tablas y procedimientos almacenados.

## Contexto académico

Proyecto desarrollado durante el año 2026 para el curso EIF211 - Diseño e Implementación de Bases de Datos.

Universidad Nacional de Costa Rica (UNA).
