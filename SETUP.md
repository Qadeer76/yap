# Backend Setup Guide

## Prerequisites
- PHP 8.1 or higher
- Composer
- MySQL 5.7+
- Node.js (for asset building)

## Installation Steps

### 1. Install Dependencies
```bash
cd backend
composer install
```

### 2. Configure Environment
```bash
cp .env.example .env
```

Edit `.env` file with your database credentials:
```
DB_DATABASE=yap_ngo
DB_USERNAME=root
DB_PASSWORD=yourpassword
```

### 3. Generate Application Key
```bash
php artisan key:generate
```

### 4. Run Migrations
```bash
php artisan migrate
```

This will create all necessary tables in your database.

### 5. Create Admin User (Optional Seeder)
```bash
php artisan tinker
```

Then in the Tinker shell:
```php
App\Models\User::create([
    'name' => 'Admin',
    'email' => 'admin@yapngo.pk',
    'password' => Hash::make('password'),
    'role' => 'admin',
    'is_active' => true
]);
exit
```

### 6. Create Storage Symlink
```bash
php artisan storage:link
```

### 7. Start Development Server
```bash
php artisan serve
```

The API will be available at `http://localhost:8000/api`

## API Endpoints

### Public Endpoints
- `GET /api/projects` - Get all projects
- `GET /api/projects/{id}` - Get single project
- `GET /api/events` - Get all events
- `GET /api/blogs` - Get all blog posts
- `GET /api/gallery` - Get gallery images
- `POST /api/donations` - Create donation
- `POST /api/contacts` - Submit contact form
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login

### Protected Endpoints (Admin)
- `POST /api/admin/projects` - Create project
- `PUT /api/admin/projects/{id}` - Update project
- `DELETE /api/admin/projects/{id}` - Delete project
- `POST /api/admin/events` - Create event
- `POST /api/admin/blogs` - Create blog post
- `POST /api/admin/gallery` - Upload gallery image
- `GET /api/admin/donations` - View donations
- `GET /api/admin/dashboard/stats` - Get dashboard stats

## Database Tables

The following tables are created:
- `users` - Admin users
- `projects` - NGO projects
- `donations` - Donation records
- `donors` - Donor information
- `events` - Events
- `blogs` - Blog posts
- `gallery` - Gallery images
- `sponsors` - Project sponsors
- `contacts` - Contact form submissions
- `campaigns` - Donation campaigns

## Security

- All passwords are hashed with bcrypt
- CSRF tokens are required for state-changing requests
- File uploads are stored in `storage/app/public`
- Sanctum is used for API authentication
- Admin operations are protected by middleware

## Troubleshooting

### Database Connection Error
Make sure MySQL is running and credentials in `.env` are correct.

### Permission Denied on Storage
```bash
chmod -R 755 storage
chmod -R 755 bootstrap/cache
```

### Migrations Not Found
```bash
composer dump-autoload
php artisan migrate
```

## Production Deployment

1. Set `APP_ENV=production` in `.env`
2. Set `APP_DEBUG=false`
3. Run `php artisan config:cache`
4. Run `php artisan route:cache`
5. Ensure proper file permissions
6. Use a production database
7. Configure a web server (Apache/Nginx)
