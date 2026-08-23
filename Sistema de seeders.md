# Sistema de seeders

Sistema propio de seeders con Faker, inspirado en el de Laravel, para poblar la base de datos con datos de prueba. Keel provee únicamente la clase base `Seeder` — los seeders concretos (`UserSeeder`, `DatabaseSeeder`, etc.) y el CLI que los invoca son responsabilidad de cada app consumidora, no del framework.

## Requisitos

```bash
composer require --dev fakerphp/faker
```

## Estructura (dentro del framework)

```
src/Database/
├── Migration/
├── Schema/
├── Seed/
│   └── Seeder.php              # clase base abstracta, la única pieza que provee el framework
└── Migrator.php
bin/
└── migrate.php
```

Una app consumidora agrega sus propios `Seed/UserSeeder.php`, `Seed/DatabaseSeeder.php` y un `bin/seed.php` que los orquesta, todos extendiendo/usando la clase base `Seeder` de Keel.

## Clase base `Seeder`

Todo seeder extiende de `Keel\Database\Seed\Seeder`, que ya inicializa `$this->faker` (instancia de `Faker\Generator`) y recibe la conexión `PDO`:

```php
<?php

declare(strict_types=1);

namespace Keel\Database\Seed;

use Faker\Factory;
use Faker\Generator;
use PDO;

abstract class Seeder
{
    protected Generator $faker;

    public function __construct(protected PDO $pdo)
    {
        $this->faker = Factory::create();
    }

    abstract public function run(): void;
}
```

## Ejemplo de seeder (código de la app, no del framework)

```php
<?php

declare(strict_types=1);

namespace Keel\Database\Seed;

class UserSeeder extends Seeder
{
    public function run(): void
    {
        $this->createUser('admin@test.com', 'password123', 'Admin');

        for ($i = 0; $i < 20; $i++) {
            $this->createUser(
                $this->faker->unique()->safeEmail(),
                'password123',
                $this->faker->name(),
            );
        }

        echo "UserSeeder: 21 usuarios creados.\n";
    }

    private function createUser(string $email, string $password, string $name): void
    {
        $stmt = $this->pdo->prepare(
            'INSERT INTO users (email, password, name) VALUES (?, ?, ?)'
        );
        $stmt->execute([$email, password_hash($password, PASSWORD_DEFAULT), $name]);
    }
}
```

## Métodos de Faker más usados

| Método | Genera |
|---|---|
| `$faker->name()` | Nombre completo |
| `$faker->firstName()` / `lastName()` | Nombre / apellido por separado |
| `$faker->safeEmail()` | Email con dominio reservado para pruebas (`@example.com`) |
| `$faker->unique()->...` | Garantiza que el valor no se repita en la misma ejecución |
| `$faker->phoneNumber()` | Teléfono según locale |
| `$faker->address()` / `city()` | Dirección / ciudad |
| `$faker->sentence()` / `paragraph()` | Texto random |
| `$faker->boolean()` | `true`/`false` random |
| `$faker->numberBetween(1, 100)` | Entero en un rango |
| `$faker->dateTimeBetween('-1 year', 'now')` | Fecha random en un rango |
| `$faker->randomElement([...])` | Un elemento random de un array |

El locale (idioma/región de los datos generados) se configura en `Factory::create('es_MX')` dentro de `Seeder.php`.

## `DatabaseSeeder` — orquestador (también código de la app)

Corre los seeders en el orden definido (importante si hay dependencias entre tablas). Cada app define el suyo, con sus propios seeders:

```php
<?php

declare(strict_types=1);

namespace Keel\Database\Seed;

use PDO;

class DatabaseSeeder
{
    public function __construct(private PDO $pdo) {}

    public function run(): void
    {
        $seeders = [
            UserSeeder::class,
            // PostSeeder::class,
        ];

        foreach ($seeders as $seederClass) {
            (new $seederClass($this->pdo))->run();
        }
    }
}
```

## Comandos disponibles

`composer seed` no viene del framework — cada app lo agrega en su propio `composer.json`, apuntando a su propio `bin/seed.php`:

```bash
# Corre todos los seeders (vía DatabaseSeeder)
composer seed

# Corre un seeder específico
composer seed UserSeeder
```

## Evitar duplicados al re-sembrar

Para poder correr un seeder varias veces sin chocar con constraints (`UNIQUE`, etc.), truncar la tabla al inicio de `run()`:

```php
$this->pdo->exec('SET FOREIGN_KEY_CHECKS = 0');
$this->pdo->exec('TRUNCATE TABLE users');
$this->pdo->exec('SET FOREIGN_KEY_CHECKS = 1');
```

`FOREIGN_KEY_CHECKS = 0` es necesario si la tabla tiene relaciones por foreign key con otras tablas.

## Equivalencia con Laravel

| Este sistema | Laravel |
|---|---|
| `Seeder` (clase base) | `Illuminate\Database\Seeder` |
| `UserSeeder extends Seeder` | Igual |
| `DatabaseSeeder` | Igual, mismo nombre y propósito |
| `composer seed` | `php artisan db:seed` |
| `composer seed UserSeeder` | `php artisan db:seed --class=UserSeeder` |
| `$faker->name()` | Idéntico — misma librería (`fakerphp/faker`) por debajo |

---

← [Sistema de migraciones](Sistema-de-migraciones) | [Sistema de configuración](Sistema-de-configuracion) →