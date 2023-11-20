# Project Structure

The structure of the project follows the default [Laravel 10.x application structure](https://laravel.com/docs/10.x/structure). 

## The Casts Directory

Path: `app/Casts`

Contains custom Eloquent casts classes that define how attributes are cast when retrieved or stored in the database.

## The Filament Directory

Path: `app/Filament`

Contains resources and components for the Filament admin panel.

Subdirectories: 

- Plugins
- Resources

### Plugins

Contains helper classes for using Filament plugins.

### Resources

Contains Filament resources and components for the Filament admin panel.

## The Models Directory

Path: `app/Models`

Contains Eloquent model classes representing database tables.

Subdirectories: 

- Listeners
- Relationships
- Scopes

### Listeners

Contains traits which [register closures](https://laravel.com/docs/10.x/eloquent#events-using-closures) that execute when various model events are dispatched. 

### Relationships

Contains traits which define [relationships](https://laravel.com/docs/10.x/eloquent-relationships) and provide associated attributes, [local scopes](https://laravel.com/docs/10.x/eloquent#local-scopes), and methods to models.

### Scopes

Contains [global scopes](https://laravel.com/docs/10.x/eloquent#global-scopes).

## The Data Directory

Path: `database/data`

Contains data files, such as seed data used during database seeding.

## The Factories Directory

Path: `database/factories`

Contains factory classes used to create records with random data.

## The Migrations Directory

Path: `database/migrations`

Contains database migration files that define the structure of database tables and their relationships.

## The Seeders Directory

Path: `database/seeders`

Contains seeder classes responsible for populating the database with initial data.

## The Feature Tests Directory

Path: `tests/Feature`

Contains feature tests, which test the application's features by interacting with the application as a user would.

## The Unit Tests Directory

Path: `tests/Unit`

Contains unit tests, which test application-independent pieces of code, such as algorithms. 
