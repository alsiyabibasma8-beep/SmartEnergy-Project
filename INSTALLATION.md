# Smart Energy System - Installation Guide

**Version:** 1.0.0  
**Author:** Basma Al Siyabi  
**Supervisor:** Ms Dhanalakshmi Venugopal  
**Semester:** Spring 2026

---

## 📋 Prerequisites

Before installing Smart Energy, ensure you have:

- **XAMPP** (Apache 2.4+, MySQL 8.0+, PHP 8.0+)
- **Web Browser** (Chrome, Firefox, Safari, or Edge)
- **Text Editor** (VS Code, Sublime Text, or Notepad++)
- **Basic knowledge** of PHP and MySQL

---

## 🚀 Installation Steps

### Step 1: Download and Extract

1. Download the `smartenergy_xampp` folder
2. Extract it to your XAMPP htdocs directory:
   - **Windows:** `C:\xampp\htdocs\smartenergy_xampp`
   - **Linux:** `/opt/lampp/htdocs/smartenergy_xampp`
   - **macOS:** `/Applications/XAMPP/htdocs/smartenergy_xampp`

### Step 2: Start XAMPP Services

#### Windows:
1. Open XAMPP Control Panel
2. Click "Start" for Apache
3. Click "Start" for MySQL

#### Linux:
```bash
sudo /opt/lampp/lampp start
```

#### macOS:
```bash
sudo /Applications/XAMPP/xamppfiles/bin/xamppctl start
```

### Step 3: Create Database

#### Method A: Using phpMyAdmin (Recommended)

1. Open browser and go to `http://localhost/phpmyadmin`
2. Click on "Import" tab
3. Click "Choose File" and select `database_schema.sql`
4. Click "Go" to import
5. Wait for completion message

#### Method B: Using MySQL Command Line

```bash
# Connect to MySQL
mysql -u root -p

# Paste the contents of database_schema.sql
# Or use:
mysql -u root -p < /path/to/database_schema.sql
```

#### Method C: Manual SQL Execution

1. Open phpMyAdmin
2. Click on "SQL" tab
3. Copy all contents from `database_schema.sql`
4. Paste into the SQL editor
5. Click "Go"

### Step 4: Verify Installation

1. Open browser
2. Navigate to: `http://localhost/smartenergy_xampp/pages/login.php`
3. You should see the Smart Energy login page

### Step 5: Login with Default Credentials

**Admin Account:**
- Username: `admin`
- Password: `admin123`

**Analyst Account:**
- Username: `analyst1`
- Password: `analyst123`

**Viewer Account:**
- Username: `viewer1`
- Password: `viewer123`

---

## 📁 Project Structure

```
smartenergy_xampp/
├── api/                          # API endpoints
│   ├── auth.php                 # Authentication API
│   ├── data.php                 # Data management API
│   ├── devices.php              # Device management API
│   └── alerts.php               # Alerts management API
│
├── includes/                     # Core files
│   ├── config.php               # Configuration & database connection
│   └── ForecastEngine.php       # AI forecasting algorithms
│
├── pages/                        # Web pages
│   ├── login.php                # Login page
│   ├── signup.php               # Registration page
│   ├── dashboard.php            # Main dashboard
│   ├── devices.php              # Device management
│   ├── upload.php               # CSV upload
│   ├── forecast.php             # Forecasting
│   ├── analytics.php            # Analytics
│   ├── alerts.php               # Alerts
│   └── settings.php             # Settings
│
├── assets/                       # Static assets
│   ├── css/
│   │   └── style.css            # Main stylesheet
│   ├── js/
│   │   └── app.js               # JavaScript utilities
│   └── images/                  # Images and icons
│
├── uploads/                      # CSV file uploads
├── logs/                         # Application logs
├── cache/                        # Cached data
├── database_schema.sql           # Database creation script
├── index.php                     # Entry point
├── README.md                     # Documentation
└── INSTALLATION.md              # This file
```

---

## 🔧 Configuration

### Database Connection

Edit `includes/config.php`:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');          // Leave empty if no password
define('DB_NAME', 'smartenergy');
define('DB_PORT', 3306);
```

### Application Settings

Modify these constants in `config.php`:

```php
// Session timeout (in seconds)
define('SESSION_TIMEOUT', 3600);

// Password requirements
define('PASSWORD_MIN_LENGTH', 8);

// File upload limits
define('MAX_UPLOAD_SIZE', 104857600);  // 100MB

// Forecasting settings
define('FORECAST_HORIZON', 24);        // 24-hour forecast
define('ANOMALY_THRESHOLD', 2.5);      // Z-score threshold
```

---

## 🧪 Testing the Installation

### Test 1: Database Connection

1. Create a test file `test.php` in the project root:

```php
<?php
require_once 'includes/config.php';

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

echo "Database connection successful!";
$conn->close();
?>
```

2. Open `http://localhost/smartenergy_xampp/test.php`
3. You should see: "Database connection successful!"

### Test 2: API Endpoints

Test the signup API:

```bash
curl -X POST http://localhost/smartenergy_xampp/api/auth.php?action=signup \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Test User",
    "username": "testuser",
    "email": "test@example.com",
    "password": "TestPass123",
    "confirm_password": "TestPass123"
  }'
```

### Test 3: Login

1. Go to `http://localhost/smartenergy_xampp/pages/login.php`
2. Enter credentials: `admin` / `admin123`
3. Click Login
4. You should be redirected to dashboard

---

## 🐛 Troubleshooting

### Issue: "Connection refused" error

**Solution:**
1. Ensure MySQL is running in XAMPP
2. Check if port 3306 is not in use
3. Verify MySQL credentials in `config.php`

### Issue: "Database not found" error

**Solution:**
1. Verify `database_schema.sql` was imported
2. Check database name in `config.php`
3. Manually create database:
   ```sql
   CREATE DATABASE smartenergy;
   ```

### Issue: Login fails with correct credentials

**Solution:**
1. Clear browser cookies
2. Check if `users` table exists
3. Verify default users were inserted
4. Check PHP error logs

### Issue: CSV upload fails

**Solution:**
1. Ensure `uploads/` directory exists and is writable
2. Check file permissions: `chmod 755 uploads/`
3. Verify file size is under 100MB
4. Check CSV format matches expected columns

### Issue: Pages not loading

**Solution:**
1. Verify Apache is running
2. Check file paths in configuration
3. Ensure PHP 8+ is installed
4. Check browser console for JavaScript errors

### Issue: Forecast not generating

**Solution:**
1. Ensure device has at least 48 data points
2. Upload sample CSV data
3. Check `ForecastEngine.php` is readable
4. Verify device_id is correct

---

## 📊 Sample CSV Data

Create a test file `sample_data.csv`:

```csv
timestamp,power_w,energy_kwh,voltage_v,current_a,temperature_c,device_id
2026-05-09 08:00:00,1050.25,1.0502,220.5,4.77,22.5,DEVICE001
2026-05-09 09:00:00,1100.50,1.1005,220.3,5.00,23.1,DEVICE001
2026-05-09 10:00:00,950.75,0.9508,220.8,4.32,21.8,DEVICE001
2026-05-09 11:00:00,1200.00,1.2000,220.2,5.45,24.0,DEVICE001
2026-05-09 12:00:00,1150.75,1.1508,220.6,5.23,23.5,DEVICE001
```

---

## 🔐 Security Recommendations

1. **Change default passwords** immediately after installation
2. **Enable HTTPS** in production environment
3. **Set proper file permissions:**
   ```bash
   chmod 755 uploads/
   chmod 755 logs/
   chmod 755 cache/
   chmod 644 includes/config.php
   ```
4. **Backup database regularly**
5. **Keep PHP and MySQL updated**
6. **Disable directory listing:**
   ```
   # Add to .htaccess
   Options -Indexes
   ```

---

## 📞 Support

For issues or questions:

1. Check the README.md file
2. Review the Troubleshooting section
3. Check application logs in `logs/` directory
4. Contact supervisor: Ms Dhanalakshmi Venugopal

---

## ✅ Installation Checklist

- [ ] XAMPP installed and running
- [ ] Project extracted to htdocs
- [ ] Database created and imported
- [ ] Can access login page
- [ ] Can login with default credentials
- [ ] Can view dashboard
- [ ] Can create devices
- [ ] Can upload CSV data
- [ ] Can generate forecasts
- [ ] All pages are accessible

---

**Installation Complete!** 🎉

You're now ready to use the Smart Energy system. Start by logging in and exploring the dashboard.

---

**Last Updated:** May 2026  
**Version:** 1.0.0 (Production Ready)
