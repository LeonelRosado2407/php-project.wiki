# php

**Autor:** Leonel Rosado

## Objetivo

Proyecto para reforzar conocimientos de PHP y cómo se estructura un proyecto serio. Es una API REST construida con Slim4, sin ningún framework "todo en uno" — el contenedor de dependencias, el sistema de migraciones y el de seeders están hechos a mano para entender qué hace Laravel (y frameworks similares) por debajo.

## Requisitos del sistema

- PHP >= 8.2
- MySQL >= 8.0 (o MariaDB >= 10.6)
- Composer >= 2.x

## Instalación rápida

```bash
composer install
cp .env.example .env
composer migrate up
composer seed
```

## Páginas de esta Wiki

- [Estructura del proyecto](Estructura-del-proyecto)
- [Sistema de migraciones](Sistema-de-migraciones)
- [Sistema de seeders](Sistema-de-seeders)
- [Sistema de configuración](Sistema-de-configuracion)

> Próximamente: tests de integración reales, extensión de blog/forum.
>
> *(Blueprint avanzado — índices, foreign keys, `ALTER TABLE` — ya está implementado; falta documentarlo en una página aparte.)*