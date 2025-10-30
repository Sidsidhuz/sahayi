# 🌐 Sahayi — Local Job Marketplace (Under Development)

**Sahayi** is a local marketplace web application that connects **job providers** with **skilled local workers** (“Sahayi”).  
Providers can post what help they need, while workers create profiles listing their **skills, rates, and availability**.  
The system supports **geolocation-based matching**, **token-based payments**, and an **admin panel** for live monitoring.

---

## 🚀 Features

### 👥 User Roles
- **Visitor:** Sign up / Login (email-only authentication).
- **Worker:** Create and edit profile with photo, skills, rates, and showcase images/videos.
- **Provider:** Post jobs or requests; system automatically matches nearby workers using **Geopy + Nominatim**.

### 🔄 Booking Lifecycle
1. Provider sends a booking request → Notification sent to worker.  
2. Worker accepts → Booking status becomes `Accepted`, and a 5-minute token payment window opens.  
3. Provider pays token → Tokens are transferred (`provider.tokens -= amount; worker.tokens += amount`), status → `Token Paid`.  
4. Worker completes task → Admin or Provider confirms → Booking closed.  
5. Notifications and AJAX endpoints keep both sides updated.

### 🧠 Admin Panel
- Separate module: `monitor.py`  
- Displays all users, workers, bookings, and payments.  
- Supports CSV exports and live database monitoring.  
- Runs on **port 5001** by default.

---

## 🗄️ Data & Storage

| Component | Description |
|------------|-------------|
| **Database** | SQLite (`jobconnect.db`) |
| **Models** | User, WorkerProfile, Skill, Job, Booking, Notification, ShowcaseImage, Rating |
| **Uploads** | Local file storage (`/uploads/`) |
| **Admin** | Reads same DB using SQLAlchemy automap |

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| **Backend** | Python, Flask, Flask-SQLAlchemy, Flask-Login |
| **Frontend** | Bootstrap, Jinja Templates, AJAX |
| **Location Services** | Geopy, Nominatim |
| **Admin Panel** | Flask + SQLAlchemy Automap |
| **Database** | SQLite |

---

## ⚙️ Quick Start (Developer Setup)

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Sidsidhuz/sahayi_django.git
cd sahayi_django
