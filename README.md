# Product Management System

A full-featured **Product / Inventory Management System** built with Laravel 8. It covers the complete
product lifecycle — categories, stock, suppliers, purchases, sales, reporting, users, roles & permissions —
with a ready-to-use admin dashboard.

## Features

- **Dashboard** — live overview with total purchases, suppliers, sales, categories, today's sales total,
  a purchases/suppliers/sales pie chart, and a low-stock / expired-product summary.
- **Categories** — create, edit, and manage product categories.
- **Products** — full CRUD with stock quantity, price, discount, expiry date, and image upload.
  Dedicated views for **out-of-stock** and **expired** products.
- **Suppliers** — manage supplier records linked to purchases.
- **Purchases** — record stock purchases per supplier with expiry tracking.
- **Sales** — point-of-sale style sales entry with automatic total price calculation.
- **Reports** — sales/purchase reporting.
- **Users, Roles & Permissions** — role-based access control powered by spatie/laravel-permission.
- **Notifications** — automatic low-stock alerts (StockAlert notification / ProductReachedLowStock event).
- **Settings** — configurable app name, currency, logo, and favicon from the admin panel
  (qcod/laravel-app-settings), so the whole system rebrands itself wherever the logo/app name is used.
- **Backups** — one-click database/file backups via spatie/laravel-backup.
- **Profile** — user profile and password management.
- **Authentication** — login, registration, and forgot-password flows.

## Tech Stack

- Laravel 8 (PHP ^7.3 / ^8.0)
- MySQL
- Laravel Mix, Bootstrap-based admin UI
- Chart.js (dashboard charts)
- Spatie Permission & Backup packages

## Getting Started

    composer install
    npm install && npm run dev

    cp .env.example .env   # if not already present
    php artisan key:generate

    # configure DB credentials in .env, then:
    php artisan migrate --seed
    php artisan storage:link

    php artisan serve

The seeder creates the roles/permissions and a super-admin user (see database/seeders/UserSeeder.php).
A ready-made SQL dump is also available at "database/full database.sql" if you prefer importing directly.

## Branding

The app name, logo, and favicon are **not hard-coded** — they are stored in the settings table and
can be changed any time from **Settings** in the admin panel. Until you upload your own, the app falls
back to the bundled Product Management System logo at public/assets/img/logo.png.

## License

MIT
