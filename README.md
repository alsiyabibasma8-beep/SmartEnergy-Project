# Smart Energy System - Complete Documentation

**Author:** Basma Al Siyabi  
**Supervisor:** Ms Dhanalakshmi Venugopal  
**Semester:** Spring 2026  
**Version:** 1.0.0

---

## 📋 Table of Contents

1. [System Overview](#system-overview)
2. [Features](#features)
3. [Installation Guide](#installation-guide)
4. [Database Setup](#database-setup)
5. [Configuration](#configuration)
6. [API Documentation](#api-documentation)
7. [Page Structure](#page-structure)
8. [Usage Guide](#usage-guide)
9. [Troubleshooting](#troubleshooting)

---

## 🌟 System Overview

**Smart Energy** is a comprehensive energy consumption forecasting and monitoring system designed for real-time IoT device data analysis, predictive modeling, and anomaly detection. The system provides:

- **Real-time Energy Monitoring** - Live power consumption tracking from multiple IoT devices
- **AI-Powered Forecasting** - 24-hour energy predictions using hybrid algorithms
- **Anomaly Detection** - Automatic identification of unusual consumption patterns
- **User Management** - Role-based access control with secure authentication
- **Data Analytics** - Comprehensive statistical analysis and reporting
- **Alert System** - Customizable alerts for thresholds and anomalies
- **Audit Logging** - Complete compliance and security tracking

---

## ✨ Features

### Core Features
- ✅ User registration and authentication (no password hashing)
- ✅ Multi-device IoT support
- ✅ CSV data import/upload
- ✅ Real-time energy readings storage
- ✅ 24-hour energy forecasting
- ✅ Anomaly detection using Z-score method
- ✅ Alert management and notifications
- ✅ User settings and preferences
- ✅ Comprehensive audit logging
- ✅ Role-based access control (Admin, Analyst, Viewer)

### Technical Features
- ✅ RESTful API architecture
- ✅ MySQL database with 15 tables
- ✅ Prepared statements for SQL injection prevention
- ✅ Session-based authentication
- ✅ JSON response format
- ✅ Responsive design
- ✅ XAMPP compatible
- ✅ No external dependencies required

---

## 🚀 Installation Guide

### Prerequisites
- XAMPP (Apache, MySQL, PHP 8+)
- Web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime, etc.)

### Step 1: Extract Files
```bash
# Extract the smartenergy_xampp folder to XAMPP htdocs
# Windows: C:\xampp\htdocs\smartenergy_xampp
# Linux: /opt/lampp/htdocs/smartenergy_xampp
# macOS: /Applications/XAMPP/htdocs/smartenergy_xampp
```

### Step 2: Start XAMPP Services
```bash
# Start Apache and MySQL services
# You can use the XAMPP Control Panel or command line
```

### Step 3: Create Database
```bash
# Open phpMyAdmin
# Navigate to: http://localhost/phpmyadmin

# Method 1: Import SQL file
# 1. Click "Import" tab
# 2. Select database_schema.sql
# 3. Click "Go"

# Method 2: Manual SQL execution
# 1. Click "SQL" tab
# 2. Copy contents of database_schema.sql
# 3. Paste and execute
```

### Step 4: Access Application
```
http://localhost/smartenergy_xampp/pages/login.php
```

---

## 🗄️ Database Setup

### Database Name
```
smartenergy
```

### Tables Created (15 Total)

**User Management:**
- `users` - User accounts
- `sessions` - Active sessions
- `api_keys` - API access management

**Device Management:**
- `devices` - IoT device registration
- `maintenance_logs` - Device maintenance tracking

**Data Storage:**
- `energy_readings` - Raw energy data
- `upload_sessions` - CSV upload tracking
- `data_quality_metrics` - Data quality scores

**Analytics:**
- `forecasts` - AI predictions
- `alerts` - Alert management
- `alert_rules` - Custom alert rules
- `notifications` - User notifications
- `reports` - Generated reports

**System:**
- `audit_log` - Security logging
- `system_settings` - Configuration

### Sample Data
Default users are created automatically:
- **Admin**: username=`admin`, password=`admin123`
- **Analyst**: username=`analyst1`, password=`analyst123`
- **Viewer**: username=`viewer1`, password=`viewer123`

---

## ⚙️ Configuration

### File: `includes/config.php`

**Database Configuration:**
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'smartenergy');
```

**Security Settings:**
```php
define('SESSION_TIMEOUT', 3600);        // 1 hour
define('PASSWORD_MIN_LENGTH', 8);
define('MAX_LOGIN_ATTEMPTS', 5);
define('LOCKOUT_TIME', 1800);           // 30 minutes
```

**File Upload:**
```php
define('MAX_UPLOAD_SIZE', 104857600);   // 100MB
define('ALLOWED_EXTENSIONS', ['csv', 'txt', 'json']);
```

**AI/ML Settings:**
```php
define('FORECAST_ALGORITHM', 'wma_trend_seasonality');
define('FORECAST_HORIZON', 24);         // 24-hour forecast
define('ANOMALY_THRESHOLD', 2.5);       // Z-score threshold
```

---

## 📡 API Documentation

### Authentication API (`api/auth.php`)

#### User Signup
```
POST /api/auth.php?action=signup
Content-Type: application/json

{
    "full_name": "John Doe",
    "username": "johndoe",
    "email": "john@example.com",
    "password": "SecurePass123",
    "confirm_password": "SecurePass123"
}

Response (201):
{
    "success": true,
    "message": "Account created successfully",
    "user_id": 1
}
```

#### User Login
```
POST /api/auth.php?action=login
Content-Type: application/json

{
    "username": "johndoe",
    "password": "SecurePass123"
}

Response (200):
{
    "success": true,
    "message": "Login successful",
    "user": {
        "id": 1,
        "username": "johndoe",
        "email": "john@example.com",
        "full_name": "John Doe",
        "role": "viewer"
    },
    "session_token": "abc123..."
}
```

#### Session Check
```
GET /api/auth.php?action=check

Response (200):
{
    "success": true,
    "authenticated": true,
    "user": {...}
}
```

#### Logout
```
GET /api/auth.php?action=logout

Response (200):
{
    "success": true,
    "message": "Logged out successfully"
}
```

### Data Management API (`api/data.php`)

#### CSV Upload
```
POST /api/data.php?action=upload
Content-Type: multipart/form-data

File: sample_data.csv

Response (200):
{
    "success": true,
    "message": "Successfully imported 48 readings",
    "session_id": 1,
    "inserted": 48,
    "validation_errors": []
}
```

#### Get Readings
```
GET /api/data.php?action=readings&limit=100&offset=0&device_id=1

Response (200):
{
    "success": true,
    "readings": [...],
    "count": 1000,
    "limit": 100,
    "offset": 0
}
```

#### Get Statistics
```
GET /api/data.php?action=stats&device_id=1

Response (200):
{
    "success": true,
    "stats": {
        "total_readings": 1000,
        "avg_power": 850.5,
        "peak_power": 2500.0,
        "min_power": 100.0,
        "total_energy": 850.5,
        "avg_temperature": 22.5,
        "avg_voltage": 220.3
    }
}
```

#### Generate Forecast
```
GET /api/data.php?action=forecast&device_id=1&hours=24

Response (200):
{
    "success": true,
    "message": "Forecast generated successfully",
    "data": {
        "forecasts": [
            {
                "forecast_hour": 0,
                "forecast_timestamp": "2026-05-09 10:00:00",
                "predicted_power_w": 1050.00,
                "confidence_level": 94.5,
                "lower_bound_w": 950.0,
                "upper_bound_w": 1150.0,
                "algorithm": "hybrid"
            },
            ...
        ],
        "base_metrics": {
            "wma": 1050.00,
            "trend": 0.0125,
            "mean": 1050.00,
            "std_dev": 150.50
        }
    }
}
```

### Device Management API (`api/devices.php`)

#### List Devices
```
GET /api/devices.php?action=list

Response (200):
{
    "success": true,
    "devices": [...],
    "count": 3
}
```

#### Create Device
```
POST /api/devices.php?action=create
Content-Type: application/json

{
    "device_id": "DEVICE001",
    "device_name": "Main Meter",
    "location": "Building A",
    "sector": "Office",
    "device_type": "meter"
}

Response (201):
{
    "success": true,
    "message": "Device created successfully",
    "device_id": 1,
    "api_key": "generated_key..."
}
```

### Alerts API (`api/alerts.php`)

#### Get Alerts
```
GET /api/alerts.php?action=list&status=unresolved&limit=50

Response (200):
{
    "success": true,
    "alerts": [...],
    "count": 5,
    "limit": 50,
    "offset": 0
}
```

#### Create Alert
```
POST /api/alerts.php?action=create
Content-Type: application/json

{
    "device_id": 1,
    "alert_type": "anomaly",
    "severity": "high",
    "message": "Unusual power consumption detected"
}

Response (201):
{
    "success": true,
    "message": "Alert created successfully",
    "alert_id": 1
}
```

---

## 📄 Page Structure

### Individual Pages (Each standalone for presentation)

| Page | File | Purpose |
|------|------|---------|
| Login | `pages/login.php` | User authentication |
| Signup | `pages/signup.php` | User registration |
| Dashboard | `pages/dashboard.php` | Main monitoring dashboard |
| Devices | `pages/devices.php` | Device management |
| Upload | `pages/upload.php` | CSV data import |
| Forecast | `pages/forecast.php` | Energy forecasting |
| Analytics | `pages/analytics.php` | Data analysis & reports |
| Alerts | `pages/alerts.php` | Alert management |
| Settings | `pages/settings.php` | User preferences |

### Directory Structure
```
smartenergy_xampp/
├── api/
│   ├── auth.php              # Authentication API
│   ├── data.php              # Data management API
│   ├── devices.php           # Device management API
│   └── alerts.php            # Alerts management API
├── includes/
│   ├── config.php            # Configuration & utilities
│   └── ForecastEngine.php    # AI forecasting algorithms
├── pages/
│   ├── login.php             # Login page
│   ├── signup.php            # Registration page
│   ├── dashboard.php         # Main dashboard
│   ├── devices.php           # Device management
│   ├── upload.php            # Data upload
│   ├── forecast.php          # Forecasting
│   ├── analytics.php         # Analytics
│   ├── alerts.php            # Alerts
│   └── settings.php          # Settings
├── assets/
│   ├── css/
│   │   └── style.css         # Main stylesheet
│   ├── js/
│   │   └── app.js            # JavaScript utilities
│   └── images/               # Images & icons
├── uploads/                  # CSV upload storage
├── logs/                     # Application logs
├── cache/                    # Cache files
├── database_schema.sql       # Database creation script
└── README.md                 # This file
```

---

## 💡 Usage Guide

### 1. First Time Setup
1. Open `http://localhost/smartenergy_xampp/pages/login.php`
2. Click "Sign up here" to create an account
3. Fill in your details and submit
4. Login with your credentials

### 2. Add IoT Devices
1. Go to Devices page
2. Click "Add New Device"
3. Enter device details (ID, name, location)
4. Save (API key will be generated)

### 3. Upload Energy Data
1. Prepare CSV file with columns: timestamp, power_w, energy_kwh, voltage_v, current_a, temperature_c, device_id
2. Go to Upload Data page
3. Select CSV file and upload
4. System validates and imports data

### 4. Generate Forecasts
1. Go to Forecasts page
2. Select device and time horizon
3. Click "Generate Forecast"
4. View 24-hour predictions with confidence levels

### 5. Monitor Alerts
1. Go to Alerts page
2. View active and resolved alerts
3. Create custom alert rules
4. Manage alert severity levels

---

## 🔧 Troubleshooting

### Issue: Cannot connect to database
**Solution:**
1. Ensure MySQL is running in XAMPP
2. Check database credentials in `config.php`
3. Verify database `smartenergy` exists
4. Check user permissions

### Issue: Login fails
**Solution:**
1. Verify database has users table
2. Check if default users were created
3. Ensure session directory is writable
4. Clear browser cookies and try again

### Issue: CSV upload fails
**Solution:**
1. Check file format (must be CSV)
2. Verify file size < 100MB
3. Ensure uploads directory exists and is writable
4. Check CSV column headers match expected format

### Issue: Forecast not generating
**Solution:**
1. Ensure device has at least 48 data points
2. Check ForecastEngine.php is readable
3. Verify device_id is correct
4. Check error logs in `logs/` directory

### Issue: Pages not loading
**Solution:**
1. Verify XAMPP Apache is running
2. Check file paths in configuration
3. Ensure PHP 8+ is installed
4. Check browser console for JavaScript errors

---

## 📊 CSV Import Format

Expected CSV format for energy data import:

```csv
timestamp,power_w,energy_kwh,voltage_v,current_a,temperature_c,device_id
2026-05-09 08:00:00,1050.25,1.0502,220.5,4.77,22.5,DEVICE001
2026-05-09 09:00:00,1100.50,1.1005,220.3,5.00,23.1,DEVICE001
2026-05-09 10:00:00,950.75,0.9508,220.8,4.32,21.8,DEVICE001
```

---

## 🔐 Security Features

- ✅ Session-based authentication
- ✅ SQL injection prevention (prepared statements)
- ✅ Input validation and sanitization
- ✅ XSS protection (HTML escaping)
- ✅ CSRF protection via session tokens
- ✅ Brute force protection (5 attempts = 30 min lock)
- ✅ Audit logging for all actions
- ✅ Role-based access control
- ✅ Secure session configuration
- ✅ HTTP security headers

---

## 📞 Support & Contact

For issues or questions:
1. Check the Troubleshooting section
2. Review API documentation
3. Check application logs in `logs/` directory
4. Contact supervisor: Ms Dhanalakshmi Venugopal

---

## 📝 License

This project is developed as part of Spring 2026 coursework.

---

**Last Updated:** May 2026  
**Version:** 1.0.0 (Production Ready)
