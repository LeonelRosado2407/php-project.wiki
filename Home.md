# Keel

**Autor:** Leonel Rosado

## Objetivo

Keel es un framework PHP construido desde cero sobre Slim4, sin ningún framework "todo en uno" — el contenedor de dependencias, el sistema de migraciones, el de seeders y el mecanismo de roles/permisos están hechos a mano para entender qué hace Laravel (y frameworks similares) por debajo. Se consume como dependencia de Composer en una app; no expone rutas HTTP ni un punto de entrada propio.

## Requisitos del sistema

- PHP >= 8.2
- MySQL >= 8.0 (o MariaDB >= 10.6), para las apps que usen el Migrator/Schema
- Composer >= 2.x

## Instalación rápida (como dependencia)

```bash
composer config repositories.keel vcs https://github.com/LeonelRosado2407/keel-php.git
composer require leonel/keel:^0.1
```

## Páginas de esta Wiki

- [Estructura del proyecto](Estructura-del-proyecto)
- [Sistema de migraciones](Sistema-de-migraciones)
- [Sistema de seeders](Sistema-de-seeders)
- [Sistema de configuración](Sistema-de-configuracion)

> Próximamente: tests de integración reales, extensión de blog/forum.
>
> *(Blueprint avanzado — índices, foreign keys, `ALTER TABLE` — ya está implementado; falta documentarlo en una página aparte.)*