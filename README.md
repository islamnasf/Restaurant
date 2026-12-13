# Restaurant Management System

A Laravel web application for a restaurant: the food menu, reservations, chefs, a cart and orders, on top of Laravel's own authentication.

## Features

- Authentication (Laravel UI / `laravel/ui` bootstrap scaffolding).
- Public pages for the restaurant and the menu.
- Food menu management: upload, update and delete items.
- Reservations: book, list and delete.
- Chefs: add, update and delete.
- Cart: add an item, show the cart, remove an item.
- Orders: confirm an order and control orders.
- Users: list and delete.

## Tech stack

- PHP 7.2.5+, Laravel 7
- MySQL (see `.env.example`)
- Blade views with Bootstrap
- `laravel/ui` for the auth scaffolding

## Main models

`Food`, `Chef`, `Reservation`, `Cart`, `Order`, `User`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
php artisan serve
```

Create a user account from `/register` to reach the admin pages behind `Auth::routes()`.
