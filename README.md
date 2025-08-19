CHALLENGE LITERALURA BACKEND - Farid

API REST desarrollada en Java con Spring Boot para gestionar libros y autores. Esta implementación forma parte del challenge de Alura Latam / Oracle ONE, adaptada y personalizada por Farid.

📌 Tecnologías usadas

Java 21+

Spring Boot (Spring Web, Spring Data JPA)

PostgreSQL

HttpClient

Jackson para manejar JSON

Maven como gestor de dependencias

🚀 Descripción del proyecto

Este backend permite:

Consumir la Gutendex API para obtener información sobre libros y autores.

Guardar los datos en una base de datos PostgreSQL local.

Exponer endpoints para:

Buscar y guardar libros por título.

Listar todos los libros.

Listar todos los autores y sus libros.

Filtrar libros por idioma.

Listar todos los idiomas disponibles.

Consultar autores que estaban vivos en un año específico.

🔗 Frontend del proyecto

El backend se complementa con un frontend en React, que consume esta API mediante peticiones GET:

👉 Frontend Challenge Literalura - Farid

Desde allí podrás explorar libros, autores y realizar búsquedas avanzadas de manera interactiva.

🛠️ Requisitos para correr el proyecto

Java 17 o superior

Maven 3.6+

PostgreSQL en funcionamiento

⚙️ Configuración paso a paso

Clona este repositorio:

git clone https://github.com/jccaychop/jccaychop-alura-challenge-literalura-back.git
cd jccaychop-alura-challenge-literalura-back


Crea una base de datos local, por ejemplo: literalura_farid

Duplica el archivo .env.template y renómbralo como .env

Configura tus variables locales en .env:

DB_HOST=localhost
DB_PORT=5432
DB_NAME=literalura_farid
DB_USER=postgres
DB_PASSWORD=123456

EXTERNAL_API_BASE=https://gutendex.com
EXTERNAL_API_TOKEN=

CORS_ALLOWED_ORIGINS=http://localhost:5173,http://192.168.18.12:8080


Configura también src/main/resources/application.properties si lo necesitas.

En IntelliJ IDEA, vamos a vincular el .env:

Haz clic en los 3 puntos al lado de “Run Configuration”

Selecciona Edit Configurations

En Environment variables, haz clic en el icono de carpeta y selecciona tu .env

Marca Enable EnvFile, luego Apply y OK

Ejecuta la aplicación desde LiteraluraApplication (clic derecho → Run)

📄 Endpoints disponibles
Método	Ruta	Qué hace
POST	/books?title=<título>	Busca un libro en Gutendex y lo guarda si no existe
GET	/books	Lista todos los libros
GET	/books/lang/{lang}	Filtra libros por idioma (en, es, etc.)
GET	/languages	Lista todos los idiomas disponibles
GET	/authors	Lista todos los autores con sus libros
GET	/authors/alive?year={aaaa}	Muestra autores que estaban vivos en ese año
🧾 Documentación de la API

Cuando la app esté corriendo, puedes acceder a la documentación Swagger:

http://localhost:8080/swagger-ui.html


Desde allí puedes:

Explorar todos los endpoints

Ver detalles de cada operación

Probar peticiones directamente en tu navegador

📘 ¿Es realmente REST?

Sí. Esta API sigue los principios RESTful:

Recursos accesibles mediante URLs claras y semánticas

Uso correcto de métodos HTTP (principalmente GET)

Comunicación stateless

Respuestas en formato JSON

Actualmente es solo lectura para obtener datos de libros y autores.

📚 Licencia

Este proyecto está bajo MIT License.