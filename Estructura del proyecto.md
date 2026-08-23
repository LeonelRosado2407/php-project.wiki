# Estructura del proyecto

## Árbol de carpetas

```
keel/
├── .github/
│   └── workflows/
│       └── ci.yml
├── bin/
│   ├── migrate.php
│   └── make-migration.php
├── src/
│   ├── Config/
│   │   ├── Settings.php
│   │   ├── config.php
│   │   ├── container.php
│   │   └── middleware.php
│   ├── Database/
│   │   ├── Migration/
│   │   │   └── 2026_08_16_000001_create_users_table.php
│   │   ├── Schema/
│   │   │   ├── Blueprint.php
│   │   │   ├── ColumnDefinition.php
│   │   │   ├── ForeignKeyDefinition.php
│   │   │   └── SchemaBuilder.php
│   │   ├── Seed/
│   │   │   └── Seeder.php
│   │   └── Migrator.php
│   ├── DTO/
│   │   └── LoginRequestDTO.php
│   ├── Exception/
│   │   ├── EmailAlreadyExistsException.php
│   │   ├── InvalidCredentialsException.php
│   │   ├── UserNotFoundException.php
│   │   └── ValidationException.php
│   ├── Factory/
│   │   └── LoggerFactory.php
│   ├── Http/
│   │   └── JsonResponder.php
│   ├── Middleware/
│   │   ├── AuthMiddleware.php
│   │   ├── ErrorHandler.php
│   │   └── RequiresPermission.php
│   ├── Model/
│   │   ├── User.php
│   │   ├── Role.php
│   │   └── Permission.php
│   ├── Repository/
│   │   ├── Contract/
│   │   │   ├── UserRepositoryInterface.php
│   │   │   └── PermissionRepositoryInterface.php
│   │   └── PermissionRepository.php
│   ├── Service/
│   │   ├── AuthorizationService.php
│   │   └── JwtService.php
│   ├── Validation/
│   │   └── LoginValidator.php
│   └── helpers.php
├── tests/
│   ├── Fake/
│   │   └── FakePermissionRepository.php
│   ├── Integration/
│   └── Unit/
│       ├── Config/
│       │   └── SettingsTest.php
│       ├── LoginValidatorTest.php
│       └── Service/
│           └── AuthorizationServiceTest.php
├── temp/
│   └── log/
├── .env
├── .env.example
├── composer.json
├── composer.lock
├── phpstan.neon
├── phpunit.xml
└── README.MD
```

- **`src/`** — Todo el código fuente del framework. No hay `public/` ni punto de entrada HTTP propio: Keel se consume como dependencia de Composer dentro de una app, que es quien expone las rutas y el `index.php`.
- **`tests/`** — Pruebas automatizadas, separadas del código del framework.
- **`bin/`** — Scripts ejecutables desde terminal (migraciones), distintos del código del framework.
- **`temp/`** — Archivos generados en tiempo de ejecución (logs), no versionados en git.

## Dentro de `src/`

| Carpeta | Qué guarda | Por qué existe separada |
|---|---|---|
| **`Config/`** | `Settings.php` (acceso por dot-notation) + `config.php` (valores leídos de `.env`), `container.php` (definiciones del contenedor DI) y `middleware.php` (qué middlewares globales corren) | Es la configuración de *arranque* de la app — cómo se conecta todo, no lógica de negocio. Ver [Sistema de configuración](Sistema-de-configuracion) |
| **`Database/`** | Sistema de `Migration/` (esquema versionado), `Schema/` (Blueprint/SchemaBuilder) y `Seed/` (clase base `Seeder` con Faker) | Versiona la estructura de la BD igual que se versiona el código — reproducible en cualquier ambiente |
| **`DTO/`** | Objetos simples y tipados que representan los datos de entrada de un endpoint (`LoginRequestDTO`) | Evita pasar arrays sueltos (`$data['email']`) entre capas — da tipos, autocompletado, y un solo lugar donde se "parsea" el request |
| **`Exception/`** | Excepciones custom con nombre semántico (`InvalidCredentialsException`, `ValidationException`) | Comunican *qué* salió mal de forma explícita e imposible de ignorar, en vez de retornar `null` o valores ambiguos |
| **`Factory/`** | Clases cuya única responsabilidad es construir objetos complejos (`LoggerFactory`) | Separa el "cómo se arma algo" (lógica) de "qué se usa" (la definición en `container.php`) |
| **`Http/`** | Utilidades para dar forma a la respuesta HTTP (`JsonResponder`) | Centraliza cómo se serializa una respuesta JSON, en vez de repetir `json_encode`/headers en cada Controller de la app consumidora |
| **`Middleware/`** | Clases PSR-15 que interceptan la petición antes/después de la ruta (`AuthMiddleware`, `ErrorHandler`, `RequiresPermission`) | Lógica transversal reusable entre apps (auth, manejo de errores, chequeo de permisos) |
| **`Model/`** | Representación de una entidad de datos (`User`, `Role`, `Permission`) — propiedades, sin lógica de negocio | Es solo "la forma de los datos", reutilizable entre Repository, Service y la app consumidora |
| **`Repository/`** | Clases que hablan con la base de datos y regresan Modelos (`PermissionRepository`) | Aísla el SQL/PDO del resto de la app — si cambia el motor de BD, solo se toca aquí |
| **`Repository/Contract/`** | Interfaces que definen el contrato de un repositorio (`UserRepositoryInterface`, `PermissionRepositoryInterface`) | Permite que `Service` dependa del contrato, no de la implementación — se puede intercambiar MySQL, cache, o un fake de test sin tocar el Service. `UserRepositoryInterface` es el contrato: la app consumidora provee la implementación concreta y su propio binding en `container.php` |
| **`Service/`** | Lógica de negocio del framework (`AuthorizationService`, `JwtService`) — no sabe nada de HTTP ni de SQL directo | Es el corazón del framework: reglas reusables y testeables de forma aislada |
| **`Validation/`** | Reglas de validación de datos de entrada (`LoginValidator`) | Separa "¿los datos tienen la forma correcta?" de "¿la lógica de negocio es válida?" — son preguntas distintas |

## Dentro de `tests/`

| Carpeta | Qué guarda | Por qué |
|---|---|---|
| **`Unit/`** | Tests que prueban una clase aislada (ej. `AuthorizationServiceTest`), usando fakes/mocks | Rápidos, no tocan BD ni red — prueban lógica pura |
| **`Integration/`** | Tests que prueban el flujo completo contra BD real o de prueba | Verifican que las piezas trabajen juntas correctamente, no solo aisladas |
| **`Fake/`** | Implementaciones falsas de las interfaces (`FakePermissionRepository`) | Permite testear `Service` sin infraestructura real, gracias a que dependen de interfaces |

## Regla mental para saber dónde va algo nuevo

- ¿Habla de HTTP (Request/Response)? → `Http/` o `Middleware/`
- ¿Es una regla de negocio? → `Service/`
- ¿Habla con la base de datos? → `Repository/`
- ¿Es solo la forma de un dato? → `Model/` (si viene de BD) o `DTO/` (si viene de un request)
- ¿Define un contrato que varias clases pueden cumplir? → `Contract/` dentro de la carpeta correspondiente
- ¿Construye un objeto complicado? → `Factory/`
- ¿Es configuración de arranque de la app? → `Config/`

## Validation vs. Exception — la diferencia clave

| | Validation | Exception (de dominio) |
|---|---|---|
| Pregunta que responde | "¿Los datos tienen la forma correcta?" | "¿La operación de negocio se pudo completar?" |
| Cuándo ocurre | **Antes** de tocar la lógica de negocio | **Durante** la ejecución de la lógica de negocio |
| Ejemplo | "el email está vacío", "el password mide 3 caracteres" | "el usuario no existe en la BD", "la contraseña no coincide" |
| Quién la dispara | Una capa dedicada solo a esto (`LoginValidator`) | Cualquier clase de negocio (`AuthorizationService`, etc.) cuando algo no se puede completar |
| Analogía Laravel | `FormRequest` con `rules()` | `abort(404)` o `throw new ModelNotFoundException()` |

Una excepción interrumpe el flujo normal y obliga a que alguien más arriba decida qué hacer — a diferencia de un `return null`, que puede ignorarse por accidente. Guzzle sigue el mismo patrón: `ConnectException`, `ClientException`, `ServerException`, etc., para que el código que las atrapa pueda reaccionar distinto según qué salió mal exactamente.

---

← [Home](Home) | [Sistema de migraciones](Sistema-de-migraciones) →