# CargoTrace Web Application

CargoTrace is a web-based shipment visibility and exception-tracking application built with **Laravel 12**. It is designed to help users monitor shipment progress, review tracking events, manage shipment exceptions, and access shipment information through a web interface and REST API.

## Main Features

- User roles and role-based access control (admin, operator, and customer).
- Shipment lifecycle and status-transition validation.
- Shipment tracking events and shipment history.
- Estimated arrival and delay calculations.
- Shipment exception management.
- Dashboard summaries and shipment insights.
- Search, filtering, sorting, and pagination.
- Shipment location map using Leaflet and OpenStreetMap.
- Notifications and audit logs.
- REST API secured with Laravel Sanctum.
- Postman collection included in the `postman/` directory.

## Technology Stack

- PHP 8.2+
- Laravel 12
- SQLite (default local setup) or MySQL
- Laravel Sanctum
- Vite
- JavaScript and Tailwind CSS
- Leaflet and OpenStreetMap

## Project Structure

```text
CargoTrace-Web-Application/
├── app/
├── bootstrap/
├── config/
├── database/
├── docs/
├── postman/
├── public/
├── resources/
├── routes/
├── tests/
├── .env.example
├── artisan
├── composer.json
├── package.json
├── README.md
├── setup.bat
└── jalankan.bat
```

## Requirements

Install the following tools before running the application:

- PHP 8.2 or newer
- Composer
- Node.js and npm

## Installation (Windows)

1. Download or clone this repository.
2. Extract the project folder.
3. Open the project directory.
4. Run `setup.bat` for the initial setup.
5. After setup is complete, run `jalankan.bat` to start the application.

The setup script installs dependencies and prepares the local application environment. An internet connection is required during dependency installation.

## Manual Installation

From the project directory, run:

```bash
composer install
npm install
npm run build
```

Prepare the environment file if needed:

```bash
copy .env.example .env
php artisan key:generate
```

Then configure the database in `.env` and run:

```bash
php artisan migrate --seed
php artisan serve
```

Open the local URL shown by Laravel, usually `http://127.0.0.1:8000`.

## Demo Accounts

The project documentation provides demo accounts using the password `password`:

- `admin@cargotrace.test`
- `operator@cargotrace.test`
- `customer@cargotrace.test`

Use these accounts only in a local/demo environment. Change credentials before deploying an application publicly.

## API and Postman

A Postman collection is included at:

```text
postman/CARGOTRACE.postman_collection.json
```

Import this file into Postman to review and test the available API requests. API access and authorization depend on the configured authentication flow.

## Tests

Run the test suite with:

```bash
php artisan test
```

**Important:** The source project documentation indicates that the application had not yet been executed by its original preparer. Run the application and tests in your own environment, and verify the results before using or presenting it as a tested deployment.

## Notes

- The existing application source code and features are retained in this renamed project package.
- The `.env` file may contain local environment settings. Do not publish real credentials, private keys, or production secrets to a public GitHub repository.
- For deployment, configure environment variables, database access, application key, and other production settings securely.

## License

The project metadata declares the MIT license. Add or retain the corresponding `LICENSE` file in the repository if you intend to distribute the project under that license.
