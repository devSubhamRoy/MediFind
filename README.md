# MediFind — Emergency Healthcare Locator

> A full-stack web application that helps users locate nearby hospitals, clinics, and ambulance services with real-time filtering and geolocation support.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Overview

MediFind solves a critical gap in emergency healthcare access — quickly finding the right facility when it matters most. Users can search by location, filter by specialization, and access emergency contact details without needing an account.

---

## Features

- **Geolocation-based search** — locate hospitals, clinics, and ambulance services by proximity
- **Specialization filters** — filter providers by medical department or service type
- **Emergency contact directory** — direct-access contact details for urgent situations
- **Secure authentication** — user registration, login, and session management
- **Normalized database schema** — optimized MySQL design for fast queries across provider data
- **Responsive UI** — mobile-first layout using Bootstrap and AJAX for smooth interactions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x, Laravel 10.x |
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript, AJAX, jQuery |
| Database | MySQL, Eloquent ORM |
| Auth | Laravel Auth (session-based) |
| Version Control | Git, GitHub |

---

## Project Structure

```
medifind/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AuthController.php
│   │   │   ├── HospitalController.php
│   │   │   └── EmergencyController.php
│   │   └── Middleware/
│   ├── Models/
│   │   ├── Hospital.php
│   │   ├── Clinic.php
│   │   └── User.php
├── database/
│   └── migrations/
├── resources/
│   └── views/
├── routes/
│   └── web.php
└── public/
```

---

## Database Schema (Simplified)

```
hospitals       — id, name, address, lat, lng, specializations, phone, created_at
clinics         — id, name, address, lat, lng, type, phone
emergency_contacts — id, name, phone, category, region
users           — id, name, email, password_hash, created_at
```

---

## Installation

> **Requirements:** PHP 8.x, Composer, MySQL, Node.js (for assets)

```bash
# 1. Clone the repository
git clone https://github.com/devsubhamroy/medifind.git
cd medifind

# 2. Install PHP dependencies
composer install

# 3. Copy environment file and configure
cp .env.example .env

# 4. Set your database credentials in .env
DB_DATABASE=medifind
DB_USERNAME=root
DB_PASSWORD=your_password

# 5. Generate application key
php artisan key:generate

# 6. Run migrations and seed data
php artisan migrate --seed

# 7. Serve the application
php artisan serve
```

Open `http://localhost:8000` in your browser.

---
<!--
## Screenshots

> _Add screenshots here after UI is ready._

| Home / Search | Hospital Listing | Emergency Contacts |
|---|---|---|
| ![home](screenshots/home.png) | ![listing](screenshots/listing.png) | ![emergency](screenshots/emergency.png) |

---
-->
## Application Routes

### User Panel Routes

#### Public Routes
| Method | Route | Description |
|---|---|---|
| GET | `/` | Redirects to `/medifind` (home page) |
| GET | `/medifind` | Homepage / User dashboard index |
| GET | `/medifind/login` | Display user login form |
| POST | `/medifind/login-check` | Authenticate user credentials |
| GET | `/medifind/signup` | Display user registration form |
| POST | `/medifind/store` | Store newly registered user details |
| POST | `/medifind/send-otp` | Send OTP for email verification during signup |
| GET | `/medifind/verify` | Display OTP verification page |
| POST | `/medifind/verify-otp` | Verify the submitted OTP |
| GET | `/medifind/logout` | Log out the authenticated user |
| GET | `/medifind/forgot-password` | Display forgot password request form |
| POST | `/send-otp` | Send OTP for password reset verification |
| POST | `/verify-otp` | Verify OTP for password reset |
| POST | `/reset-password` | Process password reset and update credentials |
| GET | `/medifind/about` | Display About Us page |
| GET | `/medifind/emergency` | Display emergency quick-contacts directory |
| GET | `/medifind/contact` | Display contact form page |

#### Authenticated Routes (Protected by `user-loginCheck` middleware)
| Method | Route | Description |
|---|---|---|
| GET | `/medifind/profile` | Display user profile page |
| POST | `/medifind/profile/update` | Update user profile details |
| POST | `/medifind/profile/change-password` | Change authenticated user password |
| GET | `/medifind/hospitals` | Browse and filter list of hospitals |
| GET | `/medifind/hospital-details/{id}` | View details of a specific hospital |
| GET | `/medifind/doctors` | Browse and filter list of doctors |
| GET | `/medifind/doctor-details/{id}` | View details of a specific doctor |
| GET | `/medifind/ambulances` | Browse and search ambulance service listings |
| GET | `/medifind/ambulance-search` | Search/filter ambulance services |

---

### Admin Panel Routes

#### Public Routes
| Method | Route | Description |
|---|---|---|
| GET | `/admin-dashboard/header` | Render standard admin dashboard header component |
| GET | `/admin-dashboard/header1` | Render alternative admin dashboard header component |
| GET | `/admin-dashboard/signup` | Display admin registration/signup form |
| POST | `/admin-dashboard/sendOTP` | Send OTP for admin signup verification |
| GET | `/admin-dashboard/OTP-page` | Display OTP page for admin verification |
| POST | `/admin-dashboard/OTP-verify` | Verify OTP code for admin registration |
| GET | `/admin-dashboard/login` | Display admin login form |
| POST | `/admin-dashboard/login-check` | Authenticate admin credentials |
| GET | `/admin-dashboard/logout` | Log out from admin session |

#### Authenticated Routes (Protected by `admin-loginCheck` middleware)
| Method | Route | Description |
|---|---|---|
| GET | `/admin-dashboard` | Admin Dashboard landing page index |
| GET | `/admin-dashboard/user` | View admin users layout |
| GET | `/admin-dashboard/profile` | Display admin profile details page |
| POST | `/admin-dashboard/profile` | Update admin profile details |
| POST | `/admin-dashboard/profile/change-password` | Change admin password |
| GET | `/admin-dashboard/users` | List and manage registered system users |
| POST | `/admin-dashboard/users/{user}` | Toggle user activation status |
| GET | `/admin-dashboard/delete/{user}` | Delete a user account from database |
| GET | `/admin-dashboard/hospitals` | View list of managed hospitals |
| GET | `/admin-dashboard/hospitals/create` | Display form to add a new hospital |
| POST | `/admin-dashboard/hospitals/store` | Save a new hospital record |
| GET | `/admin-dashboard/hospitals/edit/{id}` | Display edit form for a hospital |
| POST | `/admin-dashboard/hospitals/update/{id}` | Update details of a hospital |
| GET | `/admin-dashboard/hospitals/destroy/{id}` | Delete a hospital record |
| GET | `/admin-dashboard/doctors` | View list of managed doctors |
| GET | `/admin-dashboard/doctors/create` | Display form to add a new doctor |
| POST | `/admin-dashboard/doctors` | Save a new doctor record |
| GET | `/admin-dashboard/doctors/edit/{id}` | Display edit form for a doctor |
| POST | `/admin-dashboard/doctors/{id}` | Update details of a doctor |
| GET | `/admin-dashboard/doctors/{id}` | Delete a doctor record |
| GET | `/admin-dashboard/doctors/test` | Test route for doctor operations |
| GET | `/admin-dashboard/ambulances` | View list of managed ambulance services |
| GET | `/admin-dashboard/ambulances/create` | Display form to add an ambulance service |
| POST | `/admin-dashboard/ambulances/store` | Save a new ambulance record |
| POST | `/admin-dashboard/ambulances/view/{id}` | View detailed ambulance info |
| GET | `/admin-dashboard/ambulances/edit/{id}` | Display edit form for an ambulance |
| POST | `/admin-dashboard/ambulances/update/{id}` | Update ambulance record details |
| GET | `/admin-dashboard/ambulances/destroy/{id}` | Delete an ambulance record |
| GET | `/admin-dashboard/services` | View system services listing |
| GET | `/admin-dashboard/services/create` | Display form to create a service |
| GET | `/admin-dashboard/services/edit/{id}` | Display edit form for a service |
| POST | `/admin-dashboard/services/update/{id}` | Update service details |
| GET | `/admin-dashboard/services/{id}` | Delete a service record |

---

## Roadmap

- [ ] Google Maps integration for visual map view
- [ ] Real-time availability status for facilities
- [ ] SMS-based emergency alerts
- [ ] Admin panel for hospital data management

---

## Author

**Subham Roy** — [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/subhamroyavi)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:devsubhamroy@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=githubpages&logoColor=white)](https://devsubhamroy.github.io/subham-roy/)
![Profile Views](https://komarev.com/ghpvc/?username=devsubhamroy&style=flat-square&color=4B5563&label=Profile+Views)

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
