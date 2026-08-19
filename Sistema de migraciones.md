# Sistema de migraciones

Sistema propio de migraciones inspirado en el de Laravel, construido sobre PDO. Permite describir cambios de esquema en PHP (en vez de SQL crudo), rastrear qué migraciones ya se ejecutaron, y revertirlas por lotes (*batches*).

> **Nota:** esta página documenta la versión base del sistema. El Blueprint se ha expandido desde entonces (índices compuestos, foreign keys, `ALTER TABLE`) — eso se documentará en una página aparte (`Blueprint-avanzado`) cuando esté listo.

## Estructura

```
src/Database/
├── Migration/
│   ├── 2026_08_16_000001_create_users_table.php
│   └── 2026_08_16_000002_create_posts_table.php
├── Schema/
│   ├── Blueprint.php       # describe columnas de una tabla
│   └── SchemaBuilder.php   # ejecuta el CREATE/DROP contra la BD
└── Migrator.php            # orquesta up/rollback/status
bin/
└── migrate.php              # CLI de entrada
```

## Formato de una migración

Cada archivo regresa una clase anónima con los métodos `up()` (aplicar el cambio) y `down()` (revertirlo):

```php
<?php

declare(strict_types=1);

use Keel\Database\Schema\Blueprint;
use Keel\Database\Schema\SchemaBuilder;

return new class
{
    public function up(SchemaBuilder $schema): void
    {
        $schema->create('users', function (Blueprint $table) {
            $table->id();
            $table->string('email');
            $table->string('password');
            $table->string('name');
            $table->unique('email');
            $table->timestamps();
        });
    }

    public function down(SchemaBuilder $schema): void
    {
        $schema->drop('users');
    }
};
```

El nombre del archivo debe empezar con fecha (`YYYY_MM_DD_HHMMSS_descripcion`) para garantizar el orden de ejecución al ordenar alfabéticamente.

## Métodos disponibles en `Blueprint` (base)

| Método | Genera |
|---|---|
| `id(string $name = 'id')` | `INT AUTO_INCREMENT PRIMARY KEY` |
| `string(string $name, int $length = 255)` | `VARCHAR(length) NOT NULL` |
| `text(string $name)` | `TEXT NOT NULL` |
| `integer(string $name)` | `INT NOT NULL` |
| `boolean(string $name)` | `TINYINT(1) NOT NULL DEFAULT 0` |
| `timestamps()` | columnas `created_at` / `updated_at` |
| `unique(string $column)` | índice `UNIQUE` sobre la columna |

## Cómo funciona el tracking (tabla `migrations`)

El sistema crea automáticamente una tabla `migrations` con:

- `migration` — nombre del archivo ya ejecutado
- `batch` — número de "tanda" en la que se aplicó
- `executed_at` — fecha de ejecución

Cada vez que corres `up`, todas las migraciones pendientes en esa corrida comparten el mismo número de `batch`. Esto permite revertir "la última tanda completa" con un solo comando, en el orden inverso al que se aplicaron.

## Comandos disponibles

> El script `migrate` está registrado en `composer.json` bajo `scripts`, y recibe el subcomando como argumento.

```bash
# Aplica todas las migraciones pendientes (nuevo batch)
composer migrate up

# Revierte el último batch completo
composer migrate rollback

# Revierte los últimos N batches
composer migrate rollback 3

# Revierte una migración puntual, sin importar su batch
composer migrate rollback:file 2026_08_16_000001_create_users_table

# Corre una migración específica, aunque existan otras pendientes antes
composer migrate run 2026_08_16_000002_create_posts_table

# Muestra el estado de todas las migraciones (aplicadas / pendientes)
composer migrate status
```

> **Rollback por batch vs. por archivo:** `rollback N` revierte N *tandas completas* en orden inverso. `rollback:file <nombre>` revierte **una sola migración puntual**, sin importar en qué batch quedó — son operaciones distintas, no confundir.

## Equivalencia con Laravel Artisan

| Este sistema | Artisan |
|---|---|
| `composer migrate up` | `php artisan migrate` |
| `composer migrate rollback` | `php artisan migrate:rollback` |
| `composer migrate rollback 3` | `php artisan migrate:rollback --step=3` |
| `composer migrate status` | `php artisan migrate:status` |

---

← [Estructura del proyecto](Estructura-del-proyecto) | [Sistema de seeders](Sistema-de-seeders) →