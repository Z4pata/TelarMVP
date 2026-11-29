# TelarMVP

TelarMVP es una API REST para la gestion de finanzas personales. Esta construida con Java 17 y Spring Boot 4, y usa MySQL para almacenar usuarios, cuentas, categorias, tipos de cuenta, tipos de movimiento, presupuestos y movimientos financieros.

La aplicacion expone sus endpoints bajo el prefijo `/api`, usa Spring Security con JWT para proteger las operaciones privadas y ofrece documentacion interactiva con Swagger/OpenAPI.

## Caracteristicas

- Registro, consulta, actualizacion y eliminacion de usuarios.
- Inicio y cierre de sesion mediante un JWT almacenado en una cookie `HttpOnly`.
- Administracion de cuentas financieras y sus tipos.
- Administracion de categorias y tipos de movimiento.
- Creacion y consulta de presupuestos.
- Registro de ingresos y egresos.
- Advertencia cuando un egreso supera el presupuesto activo.
- Respuestas de errores centralizadas y validacion de solicitudes.

## Tecnologias

- Java 17
- Spring Boot 4
- Spring Web MVC
- Spring Security y OAuth2 Resource Server
- JWT Nimbus
- Spring Data JPA
- Spring JDBC
- MySQL 8
- Gradle
- SpringDoc OpenAPI / Swagger UI
- JUnit 5

## Requisitos

- JDK 17 o superior.
- MySQL 8 o compatible.
- Variables de entorno para la conexion a la base de datos.

## Configuracion de la base de datos

1. Inicie MySQL.

2. Cree la base de datos y las tablas ejecutando [`DATABASE.sql`](DATABASE.sql):

   ```bash
   mysql -u root -p < DATABASE.sql
   ```

   El script crea la base `finanzas_personales`, sus tablas y sus relaciones.

3. Cree un usuario de MySQL con permisos sobre esa base. Ejemplo:

   ```sql
   CREATE USER 'telar_app'@'localhost'
     IDENTIFIED BY 'cambie_esta_contrasena';

   GRANT ALL PRIVILEGES ON finanzas_personales.*
     TO 'telar_app'@'localhost';

   FLUSH PRIVILEGES;
   ```

4. Configure las variables de entorno antes de iniciar la API.

Linux/macOS:

```bash
export DB_URL='jdbc:mysql://localhost:3306/finanzas_personales?useSSL=false&serverTimezone=America/Bogota&allowPublicKeyRetrieval=true'
export DB_USERNAME='telar_app'
export DB_PASSWORD='cambie_esta_contrasena'
```

PowerShell:

```powershell
$env:DB_URL='jdbc:mysql://localhost:3306/finanzas_personales?useSSL=false&serverTimezone=America/Bogota&allowPublicKeyRetrieval=true'
$env:DB_USERNAME='telar_app'
$env:DB_PASSWORD='cambie_esta_contrasena'
```

Tambien puede consultar `.env.example` como referencia. Spring Boot no carga automaticamente un archivo `.env`; las variables deben exportarse en la terminal o configurarse en el IDE.

## Configuracion opcional

El archivo [`application.yaml`](src/main/resources/application.yaml) define:

- Puerto HTTP: `8080`.
- Prefijo de API: `/api`.
- Perfil activo: `dev`.
- Conexion JDBC y autenticacion a partir de variables de entorno.
- Clave JWT por defecto para desarrollo.
- `ddl-auto: update` para actualizar el modelo JPA al iniciar.

Configuracion recomendada para produccion:

- Reemplace `jwt.secret` por una clave secreta propia de al menos 32 caracteres.
- Defina `jwt.cookie.secure=true` cuando la aplicacion se sirva por HTTPS.
- Evite usar valores de conexion o secretos versionados.
- Revise `ddl-auto=update` y controle los cambios de esquema mediante migraciones en un entorno real.

## Ejecutar el proyecto

Linux/macOS:

```bash
./gradlew test
./gradlew bootRun
```

Windows:

```powershell
.\gradlew.bat test
.\gradlew.bat bootRun
```

La API quedara disponible en:

- API: `http://localhost:8080/api`
- Swagger UI: `http://localhost:8080/api/swagger`
- Documentacion OpenAPI: `http://localhost:8080/api/openapi`

El prefijo `/api` no se incluye en las rutas de Swagger indicadas arriba.

## Autenticacion

La aplicacion permite crear usuarios e iniciar sesion sin autenticacion previa.

Iniciar sesion:

```bash
curl -i -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"laura@example.com","password":"ClaveSegura123"}'
```

La respuesta establece una cookie `HttpOnly` llamada `telar_session`. Esta cookie contiene el JWT y es enviada automaticamente por los navegadores en las solicitudes posteriores.

Cerrar sesion:

```bash
curl -i -X POST http://localhost:8080/api/auth/logout
```

Todas las operaciones protegidas requieren el JWT. `CookieBearerTokenResolver` permite leerlo desde `telar_session`; Swagger tambien acepta el esquema HTTP Bearer.

## Endpoints principales

Todas las rutas estan bajo `/api`.

| Metodo | Ruta | Acceso | Descripcion |
| --- | --- | --- | --- |
| `POST` | `/auth/login` | Publico | Valida credenciales y crea la cookie de sesion |
| `POST` | `/auth/logout` | Publico | Elimina la cookie de sesion |
| `GET` | `/usuarios` | JWT | Lista usuarios |
| `GET` | `/usuarios/{id}` | JWT | Busca un usuario |
| `POST` | `/usuarios` | Publico | Crea un usuario |
| `PUT` | `/usuarios/{id}` | JWT | Actualiza un usuario |
| `DELETE` | `/usuarios/{id}` | JWT | Elimina un usuario |
| `GET` | `/tipos-cuenta` | JWT | Lista tipos de cuenta |
| `POST` | `/tipos-cuenta` | JWT | Crea un tipo de cuenta |
| `GET` | `/tipos-cuenta/{id}` | JWT | Busca un tipo de cuenta |
| `GET` | `/tipos-cuenta/nombre/{nombre}` | JWT | Busca un tipo de cuenta por nombre |
| `PUT` | `/tipos-cuenta/{id}` | JWT | Actualiza un tipo de cuenta |
| `DELETE` | `/tipos-cuenta/{id}` | JWT | Elimina un tipo de cuenta |
| `GET` | `/cuentas/usuario` | JWT | Lista las cuentas del usuario autenticado |
| `GET` | `/cuentas/{id}` | JWT | Busca una cuenta del usuario autenticado |
| `POST` | `/cuentas` | JWT | Crea una cuenta para el usuario autenticado |
| `PUT` | `/cuentas/{id}` | JWT | Actualiza una cuenta propia |
| `DELETE` | `/cuentas/{id}` | JWT | Elimina una cuenta propia |
| `GET` | `/categorias` | JWT | Lista categorias |
| `POST` | `/categorias` | JWT | Crea una categoria |
| `GET` | `/categorias/{id}` | JWT | Busca una categoria |
| `GET` | `/categorias/nombre/{nombre}` | JWT | Busca una categoria por nombre |
| `PUT` | `/categorias/{id}` | JWT | Actualiza una categoria |
| `DELETE` | `/categorias/{id}` | JWT | Elimina una categoria |
| `GET` | `/tipos-movimiento` | JWT | Lista tipos de movimiento |
| `POST` | `/tipos-movimiento` | JWT | Crea un tipo de movimiento |
| `GET` | `/tipos-movimiento/{id}` | JWT | Busca un tipo de movimiento |
| `GET` | `/tipos-movimiento/nombre/{nombre}` | JWT | Busca un tipo por nombre |
| `PUT` | `/tipos-movimiento/{id}` | JWT | Actualiza un tipo de movimiento |
| `DELETE` | `/tipos-movimiento/{id}` | JWT | Elimina un tipo de movimiento |
| `POST` | `/movimientos` | JWT | Crea un movimiento financiero |
| `GET` | `/movimientos/cuenta/{cuentaId}` | JWT | Lista movimientos de una cuenta propia |
| `GET` | `/movimientos/usuario/total/{tipoMovimientoId}` | JWT | Suma movimientos del tipo dentro del presupuesto actual |
| `POST` | `/presupuestos` | JWT | Crea un presupuesto para el usuario autenticado |
| `GET` | `/presupuestos/actual` | JWT | Consulta el presupuesto activo del usuario autenticado |

Los cuerpos exactos de entrada y salida estan disponibles en Swagger.

## Ejemplos rapidos

Crear un usuario:

```bash
curl -i -X POST http://localhost:8080/api/usuarios \
  -H 'Content-Type: application/json' \
  -d '{
    "nombre": "Laura Perez",
    "email": "laura@example.com",
    "password": "ClaveSegura123"
  }'
```

Crear una cuenta despues de iniciar sesion:

```bash
curl -i -X POST http://localhost:8080/api/cuentas \
  -H 'Content-Type: application/json' \
  -b 'telar_session=<JWT>' \
  -d '{
    "tipoCuentaId": 1,
    "entidad": "Bancolombia",
    "descripcion": "Cuenta principal"
  }'
```

Crear un movimiento:

```bash
curl -i -X POST http://localhost:8080/api/movimientos \
  -H 'Content-Type: application/json' \
  -b 'telar_session=<JWT>' \
  -d '{
    "categoriaId": 1,
    "cuentaId": 1,
    "tipoMovimientoId": 1,
    "descripcion": "Salario",
    "monto": 3000000,
    "fecha": "2026-11-29T09:00:00"
  }'
```

Las respuestas no incluyen la contraseña del usuario. Las contraseñas se almacenan como hash BCrypt.

## Arquitectura

```text
HTTP
  -> SecurityConfig / JWT
  -> Controller
  -> DTO / entity
  -> Service
  -> Repository
  -> JPA / MySQL
```

Ejemplo del flujo para movimientos financieros:

```text
MovimientoFinancieroController
  -> JwtService obtiene el usuario autenticado
  -> MovimientoFinancieroService valida y verifica la propiedad
  -> ProcesadorIngreso o ProcesadorEgreso aplica la regla del tipo
  -> MovimientoFinancieroRepository persiste o consulta
  -> MySQL
```

### Paquetes principales

- `config`: seguridad JWT, cookie de sesion, CORS y Swagger.
- `controllers`: contratos HTTP y respuestas.
- `dto`: solicitudes y respuestas validadas.
- `entities`: modelo de dominio persistido.
- `interfaces/Api`: definicion de rutas y documentacion de controladores.
- `interfaces/repository`: contratos de acceso a datos.
- `interfaces/service`: contratos de servicios.
- `repositories`: acceso a datos con Spring Data JPA.
- `services`: reglas de negocio y coordinacion.
- `exceptions`: excepciones de dominio y manejo global de errores.

El dominio usa principalmente repositorios JPA derivados o definidos con Spring Data. Tambien existen componentes JDBC en partes del proyecto, segun la implementacion de cada repositorio.

## Modelo de datos

Las entidades principales son:

- `Usuario`
- `Cuenta`
- `TipoCuenta`
- `Categoria`
- `TipoMovimiento`
- `Presupuesto`
- `MovimientoFinanciero`

La estructura completa y las restricciones de integridad estan definidas en [`DATABASE.sql`](DATABASE.sql). Los movimientos mantienen referencias a categoria, cuenta y tipo de movimiento; las cuentas pertenecen a un usuario y tienen un tipo; los presupuestos pertenecen a un usuario.

## Pruebas

Ejecute todas las pruebas:

```bash
./gradlew test
```

Windows:

```powershell
.\gradlew.bat test
```

Los reportes HTML se generan en `build/reports/tests/test/index.html`.

## Flujo de ramas recomendado

- Cree trabajo nuevo desde `develop`.
- Use ramas `feature/*` para funcionalidades.
- Realice commits pequenos y descriptivos.
- Abra un pull request hacia `develop`.
- Integre `develop` a `main` cuando el trabajo este estable.

## Documentacion adicional

- [`DATABASE.sql`](DATABASE.sql): esquema y datos iniciales de MySQL.
- [`.env.example`](.env.example): ejemplo de variables de entorno.
- [`build.gradle`](build.gradle): plugins y dependencias.
- [`application.yaml`](src/main/resources/application.yaml): configuracion general.
