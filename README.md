# Shadi Asaan · Wedding Venues

A wedding venue platform with separate customer and vendor APIs for discovery, venue galleries and enquiries.

**Stack** · Laravel 9 · PHP 8 · Laravel Mix

## Follow the code

- [`routes/customer-api.php`](routes/customer-api.php) defines customer-facing requests.
- [`routes/vendor-api.php`](routes/vendor-api.php) defines vendor-facing requests.
- [`app/Http/Controllers/Api/Customer/FilterController.php`](app/Http/Controllers/Api/Customer/FilterController.php) handles discovery filters.
- [`app/Http/Controllers/Api/Vendor/VenueGalleryController.php`](app/Http/Controllers/Api/Vendor/VenueGalleryController.php) manages venue gallery content.

## Local walkthrough

Create a fictional venue with sample images. Review the vendor gallery routes, then switch to a customer account and follow the filtering and enquiry flow.

## Development setup

Use a compatible PHP runtime with Composer and a disposable database. Review the project scripts before installing dependencies. Copy the example environment file only on a fresh checkout.

```sh
composer install
cp .env.example .env
php artisan key:generate
```

Point the local environment at the empty database. Use synthetic records and keep external services disconnected.

```sh
php artisan migrate
php artisan route:list
npm ci
npm run dev
php artisan serve
```

Run `php artisan test` with a separate test database. Keep local credentials and database exports outside version control.
