# 📚 Biblioteca API
![Build](https://github.com/diegorojasfaundez139/biblioteca-api/actions/workflows/ci.yml/badge.svg)

API REST desarrollada con **Java 21 y Spring Boot** para gestionar libros, usuarios y préstamos de una biblioteca, utilizando PostgreSQL como base de datos.

El proyecto busca aplicar buenas prácticas de desarrollo Backend, diseño de APIs REST, validación de datos y pruebas automatizadas.

## 🚀 Características

- Gestión CRUD de libros y usuarios.
- Búsqueda de libros por título y autor.
- Gestión de préstamos y devoluciones.
- Validación de datos de entrada.
- Manejo centralizado de excepciones.
- Persistencia de datos con PostgreSQL.
- Pruebas unitarias y de integración.
- Entorno de ejecución con Docker Compose.
- Integración continua con GitHub Actions.

## 🛠️ Tecnologías

| Categoría | Tecnologías |
|---|---|
| Lenguaje | Java 21 |
| Framework | Spring Boot |
| Persistencia | Spring Data JPA |
| Base de datos | PostgreSQL |
| Testing | JUnit, Mockito, MockMvc, Testcontainers |
| Construcción | Maven |
| Contenedores | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Control de versiones | Git, GitHub |

## 🐳 Docker Image

The application is available as a Docker image through GitHub Container Registry.

**Image:** `ghcr.io/diegorojasfaundez139/biblioteca-api:latest`

```bash
docker pull ghcr.io/diegorojasfaundez139/biblioteca-api:latest
```
![Docker Image](https://img.shields.io/badge/Docker-GHCR-blue?logo=docker)

[View Docker Image on GitHub Container Registry](https://github.com/diegorojasfaundez139/biblioteca-api/pkgs/container/biblioteca-api)

## 📡 API Endpoints

### 📖 Libros

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/books` | Obtener todos los libros |
| GET | `/books/{id}` | Obtener un libro por ID |
| GET | `/books/search?title=java` | Buscar por título |
| GET | `/books/search?author=martin` | Buscar por autor |
| POST | `/books` | Crear un libro |
| PUT | `/books/{id}` | Actualizar un libro |
| DELETE | `/books/{id}` | Eliminar un libro |

### 👤 Usuarios

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/users` | Obtener todos los usuarios |
| GET | `/users/{id}` | Obtener un usuario por ID |
| POST | `/users` | Crear un usuario |
| PUT | `/users/{id}` | Actualizar un usuario |
| DELETE | `/users/{id}` | Eliminar un usuario |

### 📚 Préstamos

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/loans` | Registrar un préstamo |
| GET | `/loans` | Obtener todos los préstamos |
| GET | `/loans/{id}` | Obtener un préstamo por ID |
| PUT | `/loans/{id}/return` | Registrar la devolución |

## 📋 Códigos HTTP

| Código | Significado |
|---|---|
| 200 | Operación exitosa |
| 201 | Recurso creado |
| 204 | Recurso eliminado correctamente |
| 400 | Petición inválida |
| 404 | Recurso no encontrado |
| 409 | Conflicto |

## 🐳 Ejecución con Docker Compose

### Requisitos

- Docker Desktop
- Docker Compose

### Configuración

El proyecto utiliza variables de entorno para configurar PostgreSQL y la conexión de la API.

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
POSTGRES_DB=biblioteca
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
```

Reemplaza `your_password` por una contraseña propia.

### Levantar los servicios

```bash
docker compose up -d
```

Este comando inicia PostgreSQL y Biblioteca API. Docker Compose espera a que PostgreSQL esté saludable antes de iniciar la API.

### Verificar los contenedores

```bash
docker compose ps
```

### Consultar los logs

```bash
docker compose logs -f
```

### Detener los servicios

```bash
docker compose down
```

### Acceso a la API

Una vez iniciados los servicios:

- **API:** http://localhost:8080
- **PostgreSQL:** localhost:5432

Los datos de PostgreSQL se almacenan en un volumen persistente llamado `postgres-data`.

## 🧪 Pruebas

El proyecto incorpora pruebas automatizadas utilizando:

- **JUnit:** ejecución de pruebas.
- **Mockito:** simulación de dependencias.
- **MockMvc:** pruebas de endpoints HTTP.
- **Testcontainers:** pruebas de integración con PostgreSQL en contenedores.

## 🔗 Repositorio

[GitHub – Biblioteca API](https://github.com/diegorojasfaundez139/biblioteca-api)
