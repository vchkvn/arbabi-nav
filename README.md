# 📍 سامانه مدیریت مأموریت‌های روزانه

وب‌اپلیکیشن ساده برای ثبت و مدیریت مأموریت‌های روزانه روی نقشه، با مرتب‌سازی بر اساس فاصله، ناوبری به اپلیکیشن‌های مسیریابی و ثبت دستی قیمت.

> **Note for AI assistants:** This project uses Laravel (Vue Starter Kit) + Vue 3 + Inertia + Leaflet + OpenStreetMap. Auth is Laravel Built-in (Fortify). All location data is served via internal Laravel API (`/api/locations`). Prices are entered manually by the user (no automatic pricing). Navigation opens the user-selected external map app. Completed missions are hidden from map and list via `is_done` flag.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel (official Vue Starter Kit) |
| Frontend | Vue 3 + Inertia |
| Map | Leaflet + OpenStreetMap |
| Auth | Laravel Built-in (Fortify) |
| Database | MySQL |

---

## ✨ Features

- Register mission locations with name, address, phone, coordinates, and **manual price**
- Display locations on Leaflet map
- **Auto-sort by distance** from current user position
- **Free choice of navigation app** (Google Maps, Waze, Apple Maps, Neshan, Balad)
- Direct call button (`tel:`)
- Mark as "done" → auto-remove from map and list
- Internal Laravel API (no external service)
- Full authentication (login, register, password reset)

---

## 📦 Requirements

- PHP >= 8.1
- Composer
- Node.js >= 18
- MySQL
- Domain with HTTPS (required for `tel:` and geolocation on mobile)

---

## 🚀 Installation

### 1. Create project

```bash
laravel new mission-map --vue
cd mission-map
```

When prompted, choose **Laravel Built-in** as Auth Provider.

### 2. Install Leaflet

```bash
npm install leaflet
```

### 3. Configure database

Edit `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=mission_map
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Create locations table

```bash
php artisan make:model Location -m
```

In the migration file:

```php
Schema::create('locations', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('address');
    $table->string('phone');
    $table->decimal('lat', 10, 7);
    $table->decimal('lng', 10, 7);
    $table->unsignedInteger('price');
    $table->date('mission_date');
    $table->boolean('is_done')->default(false);
    $table->timestamps();
});
```

Then:

```bash
php artisan migrate
```

### 5. Model `Location`

```php
protected $fillable = [
    'name','address','phone','lat','lng','price','mission_date','is_done'
];
```

### 6. Internal API

In `routes/api.php`:

```php
Route::get('/locations', function () {
    return Location::where('mission_date', today())
        ->where('is_done', false)
        ->get(['id','name','address','phone','lat','lng','price']);
});

Route::post('/locations', function (Request $request) {
    $data = $request->validate([
        'name' => 'required|string',
        'address' => 'required|string',
        'phone' => 'required|string',
        'lat' => 'required|numeric',
        'lng' => 'required|numeric',
        'price' => 'required|integer|min:0',
        'mission_date' => 'required|date',
    ]);
    return Location::create($data);
});

Route::patch('/locations/{location}/done', function (Location $location) {
    $location->update(['is_done' => true]);
    return response()->json(['ok' => true]);
});
```

### 7. Run project

```bash
npm run dev
php artisan serve
```

---

## 🗺 Usage

### Register a new mission

Form fields: name, address, phone, coordinates (lat/lng), **manual price**, mission date. After submit, the location appears on the map and in the list.

### Sort by distance

Locations are auto-sorted by distance from current user position (or start point). Distance is calculated with Leaflet's `L.latLng().distanceTo()`.

### Navigation

Click "ناوبری" and choose an app from the dropdown:

| App | URL pattern |
|---|---|
| Google Maps | `https://www.google.com/maps/dir/?api=1&origin=...&destination=...` |
| Waze | `https://waze.com/ul?ll=...&navigate=yes` |
| Apple Maps | `https://maps.apple.com/?saddr=...&daddr=...` |
| Neshan | `https://neshan.org/maps/directions/...` |
| Balad | `https://balad.ir/directions?origin=...&destination=...` |

> ⚠️ Verify exact URL parameters of each app against its official docs before production use.

### Mark as done

Clicking "انجام شد" sets `is_done = true`; the record is removed from the list and its marker is removed from the map.

---

## 📁 Project Structure

```
resources/
├── js/
│   ├── pages/
│   │   └── page.vue          # Main map + list component
│   └── app.js
└── views/
    └── page.blade.php
routes/
├── web.php
└── api.php                   # Internal locations API
app/
└── Models/
    └── Location.php
database/
└── migrations/
    └── ..._create_locations_table.php
```

---

## 🌐 Deployment

### Recommended: local build + upload

**1. Local build:**

```bash
npm run build
composer install --no-dev --optimize-autoloader
```

**2. Upload code to server** (excluding `node_modules` and `.git`). The `public/build/` folder must be included.

**3. On server:**

```bash
composer install --optimize-autoloader --no-dev
php artisan key:generate
php artisan migrate --force
chown -R www-data:www-data storage bootstrap/cache
chmod -R 775 storage bootstrap/cache
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

**4. Nginx config** — Document Root must point to `public/`:

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/your-project/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

**5. Enable HTTPS** (required for `tel:` and geolocation on mobile):

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```

### Shared hosting (cPanel)

- Run `composer install` and `npm run build` **locally**
- Point domain Document Root to `public_html/laravel-app/public`
- Or move `public` contents to `public_html` and edit `index.php` paths

---

## 🔒 Security Notes

- Never commit `.env` to Git
- Set `APP_DEBUG=false` in production
- HTTPS must be enabled
- Protect API routes with `auth:sanctum` middleware if needed

---

## 🐛 Troubleshooting

| Issue | Fix |
|---|---|
| Map renders partially | Call `map.invalidateSize()` with a delay after mount |
| Markers not showing | Ensure `lat`/`lng` are numbers, not strings |
| Navigation doesn't open | URL must start with `api=1`; coordinates separated by comma |
| `tel:` not working on desktop | Desktop may call default app or do nothing; normal on mobile |
| Geolocation fails | Environment must be HTTPS |

---

## 📄 License

Free sample project.