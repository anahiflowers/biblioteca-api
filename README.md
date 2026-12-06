# API REST de Biblioteca Digital

## Descripción del proyecto

Este proyecto consiste en el desarrollo de una API REST para administrar una biblioteca digital mediante Node.js, Express y SQLite.

El sistema permite registrar, consultar, actualizar y eliminar libros, así como gestionar los préstamos y devoluciones. También incorpora validaciones para evitar errores, controlar la disponibilidad de los libros y mantener la integridad de la información.

## Tecnologías utilizadas

- **Node.js:** entorno de ejecución de JavaScript.
- **Express:** framework para desarrollar la API REST.
- **SQLite:** sistema de gestión de base de datos.
- **better-sqlite3:** biblioteca para conectar Node.js con SQLite.
- **dotenv:** permite gestionar variables de entorno.
- **Nodemon:** reinicia automáticamente el servidor durante el desarrollo.
- **Git y GitHub:** control de versiones y almacenamiento del proyecto.

## Instalación

Para ejecutar el proyecto localmente, es necesario tener instalado Node.js y Git.

1. Descargar o clonar el repositorio.
2. Abrir una terminal dentro de la carpeta del proyecto.
3. Instalar las dependencias:

```bash
npm install
```

4. Crear un archivo `.env` en la raíz del proyecto con la siguiente configuración:

```env
PORT=3000
DB_FILE=biblioteca.db
```

## Ejecución

Para iniciar el servidor en modo desarrollo:

```bash
npm run dev
```

Para iniciar el servidor en modo normal:

```bash
npm start
```

La API estará disponible en:

`http://localhost:3000`

La base de datos se crea automáticamente cuando se inicia la aplicación.

## Estructura del proyecto

```text
biblioteca-api/
│
├── src/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── libros.controller.js
│   │   └── prestamos.controller.js
│   ├── middlewares/
│   │   ├── errorHandler.js
│   │   └── logger.js
│   ├── models/
│   │   ├── libros.model.js
│   │   └── prestamos.model.js
│   ├── routes/
│   │   ├── libros.routes.js
│   │   └── prestamos.routes.js
│   ├── utils/
│   │   └── httpError.js
│   ├── app.js
│   └── server.js
│
├── requests.http
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Endpoints de libros

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/libros` | Consultar todos los libros. |
| GET | `/api/libros?autor=Gabriel` | Filtrar libros por autor. |
| GET | `/api/libros/:id` | Consultar un libro por ID. |
| POST | `/api/libros` | Registrar un libro. |
| PUT | `/api/libros/:id` | Actualizar un libro. |
| DELETE | `/api/libros/:id` | Eliminar un libro. |

## Endpoints de préstamos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/prestamos` | Consultar todos los préstamos. |
| POST | `/api/prestamos` | Registrar un préstamo. |
| PUT | `/api/prestamos/:id/devolver` | Registrar la devolución de un préstamo. |

## Validaciones y manejo de errores

La API implementa diferentes validaciones para garantizar el funcionamiento correcto del sistema.

- **400 Bad Request:** cuando faltan datos obligatorios.
- **404 Not Found:** cuando no existe el libro o préstamo solicitado.
- **409 Conflict:** cuando se intenta registrar un ISBN duplicado, prestar un libro que no está disponible o realizar una operación incompatible con su estado.

También cuenta con un middleware para registrar las solicitudes recibidas y otro para manejar los errores de la aplicación.

## Pruebas

Las pruebas de los endpoints se encuentran en el archivo `requests.http`, que permite ejecutar solicitudes HTTP desde Visual Studio Code mediante la extensión REST Client.

Se incluyen pruebas para registrar, consultar, actualizar y eliminar libros, además de registrar préstamos y realizar devoluciones. También se comprueban diferentes escenarios de error.

## Autor
Anahi Flores Ontiveros
Proyecto académico desarrollado como práctica de construcción de una API REST utilizando Node.js, Express y SQLite.