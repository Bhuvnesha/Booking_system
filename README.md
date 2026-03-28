# 📅 BookEase — Full-Stack Booking & Reservation System

A production-grade, multi-purpose booking and reservation platform built with **Laravel 11**, **Livewire 3**, and **Bootstrap 5**. Supports hotels, doctor appointments, and event seats with real-time availability, email/SMS reminders, and separate admin & user dashboards.

---

## 🌟 Features

### User-Facing
- 🔍 Browse & search bookable services (Hotels, Doctors, Events)
- 📅 Interactive calendar availability picker
- ⏰ Time slot management with conflict detection
- 📧 Email & SMS reminders (Laravel Notifications + Twilio)
- 👤 User dashboard: upcoming & past bookings
- ❌ Booking cancellation with configurable policies

### Admin-Facing
- 📊 Admin dashboard with analytics & KPIs
- 🏨 Manage services (hotels, doctors, event seats)
- 🗓️ Manage availability calendars & time slots
- ✅ Approve/reject/cancel bookings
- 👥 User management
- 🔔 Send manual reminders

### Technical
- ⚡ Livewire 3 reactive components (no page reloads)
- 🔒 Laravel Policies & Gates for authorization
- 📱 Fully responsive Bootstrap 5 UI
- 🧪 PHPUnit feature tests
- 🌱 Database seeders with realistic fake data

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 11 |
| Frontend | Livewire 3 |
| CSS Framework | Bootstrap 5.3 |
| Database | MySQL / PostgreSQL |
| Auth | Laravel Breeze (Livewire stack) |
| Email | Laravel Mail (SMTP / Mailgun) |
| SMS | Twilio (via laravel-notification-channels/twilio) |
| Queue | Laravel Queue (Redis/DB) |
| Scheduling | Laravel Task Scheduler |
| Testing | PHPUnit + Pest |

---

## 📁 Project Structure

```
booking-system/
├── app/
│   ├── Http/
│   │   └── Livewire/
│   │       ├── Admin/
│   │       │   ├── Dashboard.php
│   │       │   ├── ManageServices.php
│   │       │   ├── ManageBookings.php
│   │       │   ├── ManageSlots.php
│   │       │   └── ManageUsers.php
│   │       ├── User/
│   │       │   ├── BookingWizard.php
│   │       │   ├── MyBookings.php
│   │       │   └── ServiceBrowser.php
│   │       └── Auth/
│   │           ├── Login.php
│   │           └── Register.php
│   ├── Models/
│   │   ├── User.php
│   │   ├── Service.php
│   │   ├── Booking.php
│   │   ├── TimeSlot.php
│   │   └── Availability.php
│   ├── Notifications/
│   │   ├── BookingConfirmed.php
│   │   ├── BookingReminder.php
│   │   └── BookingCancelled.php
│   └── Policies/
│       ├── BookingPolicy.php
│       └── ServicePolicy.php
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php
│       │   └── admin.blade.php
│       ├── livewire/
│       │   ├── admin/
│       │   └── user/
│       └── components/
├── routes/
│   └── web.php
└── tests/
    └── Feature/
```

---

## 🚀 Installation

### Prerequisites
- PHP 8.2+
- Composer
- Node.js 18+
- MySQL 8+ or PostgreSQL 14+
- Redis (optional, for queues)

### Step-by-Step Setup

```bash
# 1. Clone / create project
composer create-project laravel/laravel booking-system
cd booking-system

# 2. Install Livewire
composer require livewire/livewire

# 3. Install Laravel Breeze (Livewire stack)
composer require laravel/breeze --dev
php artisan breeze:install livewire

# 4. Install additional packages
composer require laravel-notification-channels/twilio
composer require spatie/laravel-permission

# 5. Install frontend dependencies
npm install && npm run build

# 6. Configure environment
cp .env.example .env
php artisan key:generate

# 7. Configure .env
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=booking_system
# DB_USERNAME=root
# DB_PASSWORD=

# MAIL_MAILER=smtp
# MAIL_HOST=smtp.mailtrap.io
# MAIL_PORT=2525
# MAIL_USERNAME=your_username
# MAIL_PASSWORD=your_password
# MAIL_FROM_ADDRESS=noreply@bookease.com
# MAIL_FROM_NAME=BookEase

# TWILIO_SID=your_twilio_sid
# TWILIO_AUTH_TOKEN=your_auth_token
# TWILIO_FROM=+1234567890

# QUEUE_CONNECTION=database

# 8. Run migrations & seeders
php artisan migrate --seed

# 9. Start queue worker (in separate terminal)
php artisan queue:work

# 10. Start scheduler (in separate terminal)
php artisan schedule:work

# 11. Serve
php artisan serve
```

---

## 🗄️ Database Schema

### `users`
| Column | Type | Description |
|---|---|---|
| id | bigint | Primary key |
| name | string | Full name |
| email | string | Unique email |
| phone | string(nullable) | For SMS notifications |
| role | enum | `user`, `admin` |
| password | string | Hashed |

### `services`
| Column | Type | Description |
|---|---|---|
| id | bigint | Primary key |
| name | string | Service name |
| type | enum | `hotel`, `doctor`, `event` |
| description | text | Details |
| location | string | Address |
| price | decimal | Per booking/night |
| capacity | integer | Concurrent bookings |
| image | string(nullable) | Cover image path |
| is_active | boolean | Availability toggle |

### `availabilities`
| Column | Type | Description |
|---|---|---|
| id | bigint | Primary key |
| service_id | FK | Linked service |
| date | date | Available date |
| is_available | boolean | Open/closed |
| max_slots | integer | Max bookings that day |

### `time_slots`
| Column | Type | Description |
|---|---|---|
| id | bigint | Primary key |
| service_id | FK | Linked service |
| availability_id | FK | Linked date |
| start_time | time | Slot start |
| end_time | time | Slot end |
| is_booked | boolean | Reserved status |
| capacity | integer | People per slot |

### `bookings`
| Column | Type | Description |
|---|---|---|
| id | bigint | Primary key |
| user_id | FK | Who booked |
| service_id | FK | What was booked |
| time_slot_id | FK(nullable) | Specific slot |
| booking_date | date | Date of booking |
| check_out_date | date(nullable) | For hotels |
| guests | integer | Number of guests |
| status | enum | `pending`, `confirmed`, `cancelled`, `completed` |
| notes | text(nullable) | Special requests |
| confirmation_code | string | Unique ref |
| reminder_sent_at | timestamp | Last reminder |
| total_price | decimal | Computed total |

---

## 🔑 User Roles & Permissions

| Permission | User | Admin |
|---|---|---|
| Browse services | ✅ | ✅ |
| Create booking | ✅ | ✅ |
| Cancel own booking | ✅ | ✅ |
| View own bookings | ✅ | ✅ |
| View all bookings | ❌ | ✅ |
| Manage services | ❌ | ✅ |
| Manage time slots | ❌ | ✅ |
| Manage users | ❌ | ✅ |
| Send reminders | ❌ | ✅ |

---

## 📧 Notifications

### Email Notifications
- **BookingConfirmed** — sent when booking is created
- **BookingReminder** — sent 24h before appointment (via scheduler)
- **BookingCancelled** — sent when cancelled (by user or admin)

### SMS Notifications (Twilio)
- Same triggers as email, sent if user has a phone number

### Scheduling (in `app/Console/Kernel.php`)
```php
$schedule->command('bookings:send-reminders')->dailyAt('09:00');
```

---

## ⚡ Livewire Components

### User Components
| Component | Description |
|---|---|
| `ServiceBrowser` | Search, filter, browse services |
| `BookingWizard` | Multi-step booking flow (Service → Date → Slot → Confirm) |
| `MyBookings` | User's booking history with cancel action |

### Admin Components
| Component | Description |
|---|---|
| `Dashboard` | KPIs, charts, recent bookings |
| `ManageServices` | CRUD for hotels/doctors/events |
| `ManageSlots` | Calendar + time slot editor |
| `ManageBookings` | Approve/cancel bookings, search/filter |
| `ManageUsers` | List, edit, deactivate users |

---

## 🧪 Testing

```bash
# Run all tests
php artisan test

# Run specific test suites
php artisan test --filter BookingTest
php artisan test --filter AdminTest

# With coverage
php artisan test --coverage
```

### Key Test Scenarios
- User can browse and book a service
- Booking fails if slot is already taken
- Admin can approve/cancel bookings
- Reminder notifications are dispatched correctly
- Cancellation policy enforced (e.g. 24h notice)

---

## 🔧 Configuration

### `config/booking.php`
```php
return [
    'cancellation_hours' => 24,        // Hours notice for free cancellation
    'reminder_hours_before' => 24,     // When to send reminders
    'max_advance_days' => 90,          // Max days ahead to book
    'default_slot_duration' => 60,     // Minutes per slot
];
```

---

## 🚢 Deployment

```bash
# Production build
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Supervisor for queue worker
# /etc/supervisor/conf.d/bookease-worker.conf
[program:bookease-worker]
command=php /var/www/booking-system/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
```

---

## 📄 License

MIT License — free to use and modify.

---

## 👨‍💻 Author

Built with ❤️ using Laravel 11 + Livewire 3 + Bootstrap 5.
