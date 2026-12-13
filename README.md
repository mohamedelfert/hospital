# Health Center (Hospital)

A health center / hospital website with online **doctor reservations**, built with **Laravel 7**. Patients browse specialties and doctors, check schedules and examination prices, find a doctor, and book a reservation; admins manage doctors, specialties, workdays, prices, reservations, and contact messages.

## Features

### Patient side

- **Home, about, specialties, doctors, and schedule pages**.
- **Find a doctor** with search (`/find-doctor`, `POST /search`).
- **Reservations** — book an appointment (`POST /reservations`) and view reservation details; doctor/day lookups power the booking form (`/doctors`, `/days`).
- **Contact** — send messages through the contact page.
- **Maintenance mode** — site can be closed from settings, showing a maintenance page.

### Admin side

- Manage **doctors**, **specialties**, **examinations**, **workdays**, and **price lists**.
- Review **reservations** and **contact messages**.
- Roles & permissions (Spatie Laravel Permission), translatable content (Spatie Translatable), site settings, toast notifications.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.2.5+ / 8.0+, Laravel 7 |
| Frontend | Blade, Bootstrap 4, jQuery, Laravel Mix |
| Auth | Laravel UI (registration disabled) |
| Permissions | Spatie Laravel Permission |
| Localization | `mcamara/laravel-localization`, Spatie Translatable |
| Images | Intervention Image |
| Database | MySQL (via Eloquent migrations) |

## Data model

Core tables: `users`, `specialties`, `doctors`, `examinations`, `workdays`, `list_prices`, `reservations`, `contacts`, `settings`, plus Spatie permission tables.

## Getting started

### Requirements

- PHP 7.2.5 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/hospital.git
cd hospital

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate --seed
php artisan storage:link
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000` to browse doctors and book a reservation.

## Testing

```bash
php artisan test
```
