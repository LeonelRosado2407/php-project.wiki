# Sistema de configuración

Capa que centraliza la lectura de variables de entorno, inspirada en el helper
`env()` y el `config()` de Laravel. Antes, `container.php` y `middleware.php`
leían `$_ENV` directamente en varios lugares; ahora todo pasa por una sola capa.

## Estructura

```
src/
├── helpers.php          # función global env()
└── Config/
    ├── config.php        # array de config, construido con env()
    └── Settings.php       # envoltorio con acceso por dot-notation
```

## `env()` — lectura tipada de `$_ENV`

Definida en `src/helpers.php`, registrada vía `autoload.files` en `composer.json`
(por eso está disponible en cualquier archivo sin `use` ni `require`):

```php
function env(string $key, mixed $default = null): mixed
{
    if (!array_key_exists($key, $_ENV)) {
        return $default;
    }

    $value = $_ENV[$key];

    return match (true) {
        $value === 'true' => true,
        $value === 'false' => false,
        $value === 'null' => null,
        is_numeric($value) => $value + 0,
        default => $value,
    };
}
```

A diferencia de leer `$_ENV['X']` directo, `env()` castea tipos: `'true'`/`'false'`
se vuelven booleanos reales, `'3600'` se vuelve `int(3600)`, etc. — igual que el
`env()` de Laravel.

## `config.php` — los valores, agrupados por dominio

```php
return [
    'app' => [
        'env'   => env('APP_ENV', 'production'),
        'debug' => env('APP_ENV', 'production') === 'development',
    ],
    'db' => [
        'host'     => env('DB_HOST'),
        'port'     => env('DB_PORT'),
        'database' => env('DB_DATABASE'),
        'username' => env('DB_USERNAME'),
        'password' => env('DB_PASSWORD'),
    ],
    'jwt' => [
        'secret'     => env('JWT_SECRET'),
        'expiration' => env('JWT_EXPIRATION', 3600),
    ],
];
```

Es el equivalente a los archivos `config/app.php`, `config/database.php`, etc.
de Laravel, pero en un solo archivo dado el tamaño actual del proyecto.

## `Settings` — acceso por dot-notation

```php
namespace Keel\Config;

final class Settings
{
    public function __construct(private readonly array $items) {}

    public function get(string $key, mixed $default = null): mixed
    {
        $value = $this->items;

        foreach (explode('.', $key) as $segment) {
            if (!is_array($value) || !array_key_exists($segment, $value)) {
                return $default;
            }
            $value = $value[$segment];
        }

        return $value;
    }
}
```

Uso: `$settings->get('db.host')`, `$settings->get('jwt.expiration', 3600)`,
o incluso `$settings->get('db')` para traer el sub-array completo.

## Cómo se conecta al resto de la app

`container.php` registra `Settings::class` construido desde `config.php`, y
los bindings que antes leían `$_ENV` ahora usan `Settings::get()`:

```php
Settings::class => function () {
    return new Settings(require __DIR__ . '/config.php');
},

PDO::class => function (ContainerInterface $c) {
    $settings = $c->get(Settings::class);
    $host = $settings->get('db.host');
    // ...
},
```

`middleware.php` obtiene `Settings` del contenedor ya construido por Slim
(`$app->getContainer()->get(Settings::class)`), porque el registro de
middlewares corre antes de que exista un request al que inyectarle nada.

## Equivalencia con Laravel

| Este sistema | Laravel |
|---|---|
| `env('DB_HOST')` | `env('DB_HOST')` |
| `src/Config/config.php` | `config/database.php`, `config/app.php`, etc. |
| `Settings::get('db.host')` | `config('database.connections.mysql.host')` |
| Registro en `container.php` | Laravel resuelve `config()` como helper global, sin binding explícito |

## Pendiente / limitación conocida

`Settings::get()` no falla si falta una clave requerida (`db.host`, `jwt.secret`)
— devuelve `null` en silencio, y el error real aparece más abajo en la cadena
(`TypeError` al pasar `null` a un parámetro `string`, o un `PDOException` de
conexión). Falta un mecanismo de "config requerida" que falle fuerte y claro
al arrancar la app, como hace Laravel con `APP_KEY` faltante.

---

← [Sistema de seeders](Sistema-de-seeders) | [Home](Home) →
