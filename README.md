<div align="center">

# 🚗 ParkEasy

### Professional Parking Slot Booking System

*Amazon-inspired UI meets BookMyShow-style seat selection*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.x-green.svg)](https://flask.palletsprojects.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1-purple.svg)](https://getbootstrap.com/)

[Features](#features) • [Quick Start](#quick-start) • [API Reference](#api-reference) • [Deploy](#deployment) • [Contributing](#contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Deployment](#deployment)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

**ParkEasy** is a modern, full-stack parking reservation system that combines the professional aesthetics of Amazon with the interactive booking experience of BookMyShow. Built with Flask and SQLite, it offers a complete solution for parking management with user authentication, real-time slot booking, and an intuitive admin panel.

### Why ParkEasy?

- **Professional Design**: Amazon-inspired UI with clean, trustworthy interface
- **Interactive Booking**: BookMyShow-style seat selection for intuitive parking slot choice
- **Multi-tier Pricing**: VIP, Executive, and Standard parking options
- **Real-time Updates**: Instant slot availability and booking confirmation
- **Admin Dashboard**: Complete control over bookings and statistics
- **Production Ready**: Built with security and scalability in mind

### Quick Demo

**Get running in 2 minutes:**


```powershell
git clone <repo-url>
cd "PARKING V3"
pip install -r requirements.txt
python app.py
# Open http://127.0.0.1:5000
```

---

## ✨ Features

### 🎨 **User Interface**
- **Amazon-Inspired Design**: Professional, clean, and trustworthy interface
- **BookMyShow Seat Selection**: Interactive parking slot selection with real-time updates
- **Responsive Layout**: Works seamlessly on desktop, tablet, and mobile devices
- **Dark Navigation**: Professional Amazon-style navigation bar
- **Real-time Feedback**: Instant visual feedback on slot selection and booking

### 🔐 **Authentication & Security**
- **User Registration & Login**: Secure account creation and authentication
- **Admin Panel**: Separate admin authentication and management interface
- **Session Management**: Secure Flask session handling
- **Password Hashing**: SHA256 password encryption
- **Protected Routes**: Role-based access control

### 🅿️ **Parking Management**
- **Multi-tier Pricing**:
  - 🏆 **VIP Parking**: ₹500 (Premium valet service, covered area)
  - 💼 **Executive Parking**: ₹350 (Covered, 24/7 security)
  - 🚗 **Standard Parking**: ₹320 (Affordable, secure)
- **Dynamic Pricing**: Platform fees and night surcharges
- **121 Total Slots**: 10 VIP + 100 Executive + 11 Standard
- **Real-time Availability**: Live slot status updates
- **Booking References**: Unique booking IDs with QR codes

### 📊 **Admin Features**
- **Booking Statistics**: View bookings by category
- **Reset Functionality**: Clear all bookings for testing/demo
- **User Management**: View and manage user accounts
- **Revenue Tracking**: Monitor total bookings and revenue

### 💰 **Pricing System**
- **Base Pricing**: Category-based slot pricing
- **Platform Fee**: ₹18 per booking
- **Night Surcharge**: ₹12 for bookings between midnight and 5 AM
- **Transparent Breakdown**: Clear pricing details before confirmation

---

## 📸 Screenshots

### Home Page (Amazon-Style)
Professional product cards with clear pricing and features

### Interactive Seat Selection (BookMyShow-Style)
Cinema-style slot selection with real-time availability

### Booking Summary
Clean, Amazon-inspired checkout experience

### User Dashboard
Manage your bookings with QR code access

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Virtual environment (recommended)

### Installation

#### 1️⃣ Clone the Repository

```powershell
git clone <repo-url>
cd "PARKING V3"
```

#### 2️⃣ Create Virtual Environment (Recommended)

```powershell
# Create virtual environment
python -m venv .venv

# Activate on Windows PowerShell
.\.venv\Scripts\Activate.ps1

# Activate on Windows CMD
.venv\Scripts\activate.bat

# Activate on macOS/Linux
source .venv/bin/activate
```

#### 3️⃣ Install Dependencies

```powershell
pip install -r requirements.txt
```

#### 4️⃣ Run the Application

```powershell
python app.py
```

The application will start on `http://127.0.0.1:5000`

### 🔑 Default Credentials

**Admin Access:**
- Email: `admin@parkeasy.com`
- Password: `admin123`

**Test User:**
- Create your own account via the registration page

---

## ⚙️ Configuration

### Environment Variables

Set these for development (PowerShell):

```powershell
# Development mode
$env:FLASK_ENV = 'development'
$env:FLASK_DEBUG = '1'

# Secret key for sessions (change in production)
$env:SECRET_KEY = 'your-secure-random-string-here'

# Database path (optional, defaults to parking.db)
$env:DATABASE_PATH = 'parking.db'
```

### Pricing Configuration

Edit pricing in `app.py`:

```python
# Platform fees
PLATFORM_FEE = 18
NIGHT_SURCHARGE = 12  # Applied between midnight and 5 AM

# Parking slot pricing
parking_data = {
    'vip': {
        'price': 500,
        'slots': ['V1', 'V2', ..., 'V10'],
        'booked': []
    },
    'executive': {
        'price': 350,
        'slots': ['E1', 'E2', ..., 'E100'],
        'booked': []
    },
    'normal': {
        'price': 320,
        'slots': ['N1', 'N2', ..., 'N11'],
        'booked': []
    }
}
```

### Database Configuration

The system uses SQLite by default. Database file: `parking.db`

To reset the database:


```python
# Delete the database file
import os
if os.path.exists('parking.db'):
    os.remove('parking.db')

# Restart the application
python app.py
```

---

## 📡 API Reference

### Base URL
```
http://127.0.0.1:5000
```

### Authentication

Most endpoints require user authentication via Flask sessions. Include session cookies in requests.

---

### 🔓 Public Endpoints

#### Get Parking Status
```http
GET /api/parking-status
```

**Description**: Get all parking slots with availability status

**Response**:
```json
{
  "vip": {
    "price": 500,
    "slots": ["V1", "V2", "V3", ...],
    "booked": ["V1"]
  },
  "executive": {
    "price": 350,
    "slots": ["E1", "E2", ...],
    "booked": []
  },
  "normal": {
    "price": 320,
    "slots": ["N1", "N2", ...],
    "booked": []
  }
}
```

#### User Registration
```http
POST /api/register
Content-Type: application/json
```

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "full_name": "John Doe",
  "phone": "1234567890"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Registration successful"
}
```

#### User Login
```http
POST /api/login
Content-Type: application/json
```

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Login successful"
}
```

---

### 🔐 User Endpoints (Authentication Required)

#### Book Parking Slots
```http
POST /api/book-slots
Content-Type: application/json
```

**Request Body**:
```json
{
  "type": "vip",
  "slots": ["V1", "V2"]
}
```

**Response**:
```json
{
  "success": true,
  "pricing": {
    "base_amount": 1000,
    "platform_fee": 18,
    "night_surcharge": 0,
    "total_fees": 18,
    "grand_total": 1018,
    "is_night_time": false
  },
  "booked_slots": ["V1", "V2"],
  "booking_reference": "BK2025102612345"
}
```

#### Calculate Fees
```http
POST /api/calculate-fees
Content-Type: application/json
```

**Request Body**:
```json
{
  "base_amount": 1000
}
```

**Response**:
```json
{
  "base_amount": 1000,
  "platform_fee": 18,
  "night_surcharge": 12,
  "total_fees": 30,
  "grand_total": 1030,
  "is_night_time": true
}
```

#### Get My Bookings
```http
GET /api/my-bookings
```

**Response**:
```json
[
  {
    "booking_reference": "BK2025102612345",
    "booking_time": "2025-10-26 14:30:00",
    "status": "active",
    "total_amount": 1018,
    "slots": [
      {
        "slot_name": "V1",
        "slot_type": "vip"
      }
    ]
  }
]
```

---

### 🔧 Admin Endpoints (Admin Authentication Required)

#### Reset All Bookings
```http
POST /api/reset-bookings
```

**Response**:
```json
{
  "success": true,
  "message": "All bookings have been reset"
}
```

#### Get Booking Statistics
```http
GET /api/booking-stats
```

**Response**:
```json
{
  "vip": {
    "total_slots": 10,
    "booked_slots": 3,
    "available_slots": 7,
    "revenue": 1500
  },
  "executive": {
    "total_slots": 100,
    "booked_slots": 45,
    "available_slots": 55,
    "revenue": 15750
  },
  "normal": {
    "total_slots": 11,
    "booked_slots": 8,
    "available_slots": 3,
    "revenue": 2560
  }
}
```

---

### 📝 cURL Examples

**Book a VIP slot:**
```bash
curl -X POST http://127.0.0.1:5000/api/book-slots \
  -H "Content-Type: application/json" \
  -H "Cookie: session=your-session-cookie" \
  -d '{"type": "vip", "slots": ["V1", "V2"]}'
```

**Get parking status:**
```bash
curl http://127.0.0.1:5000/api/parking-status
```

**Calculate fees:**
```bash
curl -X POST http://127.0.0.1:5000/api/calculate-fees \
  -H "Content-Type: application/json" \
  -d '{"base_amount": 1000}'
```

---

## 📁 Project Structure

```
PARKING V3/
├── 📄 app.py                      # Main Flask application and routes
├── 📄 auth.py                     # Authentication logic
├── 📄 database.py                 # Database operations (SQLite)
├── 📄 database_postgres.py        # PostgreSQL adapter (optional)
├── 📄 requirements.txt            # Python dependencies
├── 📄 README.md                   # This file
├── 📄 .gitignore                  # Git ignore rules
├── 📁 templates/                  # HTML templates (Jinja2)
│   ├── index.html                 # Home page (Amazon-style)
│   ├── select_seats.html          # Seat selection (BookMyShow-style)
│   ├── login.html                 # User login
│   ├── register.html              # User registration
│   ├── dashboard.html             # User dashboard
│   ├── admin_login.html           # Admin login
│   ├── admin.html                 # Admin panel
│   └── parking.html               # Parking overview
├── 📁 static/                     # Static assets
│   ├── 📁 css/
│   │   └── style.css              # Amazon-inspired styling
│   └── 📁 js/
│       └── [JavaScript files]
├── 📄 parking.db                  # SQLite database (auto-created)
└── 📄 parking_data.json           # Demo data backup
```

### Key Files Explained

| File | Purpose |
|------|---------|
| `app.py` | Main application entry point, routes, and API endpoints |
| `auth.py` | User authentication, registration, and session management |
| `database.py` | SQLite database operations and queries |
| `templates/` | HTML templates using Jinja2 templating engine |
| `static/css/style.css` | Amazon-inspired professional styling |
| `requirements.txt` | Python package dependencies |

---

## 🛠️ Tech Stack

### Backend
- **Framework**: Flask 2.x
- **Database**: SQLite (with PostgreSQL adapter available)
- **Authentication**: Flask Sessions + SHA256
- **Python**: 3.8+

### Frontend
- **UI Framework**: Bootstrap 5.1
- **CSS**: Custom Amazon-inspired design system
- **JavaScript**: Vanilla JS for interactivity
- **Icons**: Font Awesome 6.0

### Additional Libraries
- **QR Code**: QRCode.js for booking QR codes
- **HTTP**: Flask built-in server (development)
- **JSON**: Native JSON handling for API responses

### Design Principles
- **Amazon UI**: Professional, clean, trustworthy interface
- **BookMyShow UX**: Interactive seat selection experience
- **Responsive**: Mobile-first design approach
- **Accessible**: WCAG compliant color contrasts

---

## 🚢 Deployment

### Local Development

Already covered in [Quick Start](#-quick-start)

### Production Deployment

#### Option 1: Traditional Server (Ubuntu/Linux)

```bash
# Install system dependencies
sudo apt update
sudo apt install python3 python3-pip python3-venv nginx

# Clone and setup
git clone <repo-url>
cd PARKING-V3
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Install production server
pip install gunicorn

# Run with Gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

#### Option 2: Docker

Create `Dockerfile`:

```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000
CMD ["python", "app.py"]
```

Build and run:

```bash
docker build -t parkeasy .
docker run -p 5000:5000 parkeasy
```

#### Option 3: Vercel (Serverless)

Create `vercel.json`:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "app.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "app.py"
    }
  ]
}
```

Deploy:

```bash
npm i -g vercel
vercel
```

**Note**: For Vercel, migrate to PostgreSQL or use a managed database service.

#### Option 4: Heroku

```bash
# Create Procfile
echo "web: gunicorn app:app" > Procfile

# Deploy
heroku create parkeasy-app
git push heroku main
```

### Environment Variables for Production

```bash
export FLASK_ENV=production
export SECRET_KEY=<generate-secure-random-key>
export DATABASE_URL=<postgres-url>  # If using PostgreSQL
```

---

## 💻 Development

### Development Setup

```powershell
# Install dev dependencies
pip install -r requirements.txt

# Run in debug mode
$env:FLASK_ENV = 'development'
$env:FLASK_DEBUG = '1'
python app.py
```

### Code Style

- **Python**: Follow PEP 8 style guide
- **HTML**: Use proper indentation (2 spaces)
- **CSS**: BEM methodology for class naming
- **JavaScript**: ES6+ features, use const/let

### Testing

Create test file `test_app.py`:

```python
import unittest
from app import app

class TestParkEasy(unittest.TestCase):
    def setUp(self):
        self.app = app.test_client()
        self.app.testing = True
    
    def test_home_page(self):
        result = self.app.get('/')
        self.assertEqual(result.status_code, 200)
    
    def test_parking_status(self):
        result = self.app.get('/api/parking-status')
        self.assertEqual(result.status_code, 200)

if __name__ == '__main__':
    unittest.main()
```

Run tests:

```powershell
python -m unittest test_app.py
```

### Database Migrations

Reset database:

```python
import os
if os.path.exists('parking.db'):
    os.remove('parking.db')
```

### Adding New Features

1. Create feature branch
2. Update relevant files (`app.py`, templates, CSS)
3. Test locally
4. Update documentation
5. Submit pull request

---

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### 📋 Contribution Guidelines

1. **Fork the Repository**
   ```bash
   # Click "Fork" on GitHub
   git clone https://github.com/YOUR-USERNAME/parkeasy.git
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feat/amazing-feature
   # or
   git checkout -b fix/bug-description
   ```

3. **Make Your Changes**
   - Write clean, documented code
   - Follow existing code style
   - Test your changes locally

4. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Add amazing feature: brief description"
   ```

5. **Push to Your Fork**
   ```bash
   git push origin feat/amazing-feature
   ```

6. **Open a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Describe your changes clearly

### 📝 Pull Request Template

```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Changes Made
- Change 1
- Change 2

## Testing
- [ ] Tested locally
- [ ] All existing features work
- [ ] Added tests (if applicable)

## Screenshots (if applicable)
Add screenshots here
```

### 🐛 Reporting Issues

Found a bug? Please create an issue with:
- **Clear title**: "Bug: Brief description"
- **Steps to reproduce**
- **Expected behavior**
- **Actual behavior**
- **Screenshots** (if applicable)
- **Environment**: OS, Python version, Browser

### 💡 Feature Requests

Have an idea? Create an issue with:
- **Feature description**
- **Use case / problem it solves**
- **Proposed solution**
- **Alternative solutions considered**

---

## 📜 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2025 ParkEasy

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgments

- **Design Inspiration**: Amazon's professional UI patterns
- **Booking UX**: BookMyShow's interactive seat selection
- **Framework**: Flask and Bootstrap teams
- **Icons**: Font Awesome
- **Community**: All contributors and users

---

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/YOUR-USERNAME/parkeasy/issues)
- **Discussions**: [GitHub Discussions](https://github.com/YOUR-USERNAME/parkeasy/discussions)

---

## 🗺️ Roadmap

### Version 2.0 (Planned)
- [ ] PostgreSQL integration
- [ ] Payment gateway integration (Stripe/Razorpay)
- [ ] Email notifications
- [ ] SMS alerts
- [ ] Mobile app (React Native)
- [ ] Advanced analytics dashboard
- [ ] Multi-location support
- [ ] Reservation calendar
- [ ] User reviews and ratings
- [ ] Loyalty program

### Version 1.5 (Current)
- [x] Amazon-inspired UI redesign
- [x] BookMyShow-style seat selection
- [x] QR code generation
- [x] Real-time slot updates
- [ ] Booking history export (PDF)
- [ ] Password reset functionality

---

## 📊 Project Statistics

- **Total Slots**: 121 (10 VIP + 100 Executive + 11 Standard)
- **Pricing Range**: ₹320 - ₹500 per slot
- **Languages**: Python, JavaScript, HTML, CSS
- **Lines of Code**: ~3000+
- **API Endpoints**: 15+

---

## 🔐 Security

### Reporting Security Issues

Please **do not** report security vulnerabilities through public GitHub issues.

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Security Best Practices

- Passwords are hashed using SHA256
- Session-based authentication
- SQL injection prevention via parameterized queries
- XSS protection via template escaping
- CSRF protection recommended for production

---

## ❓ FAQ

### Q: Can I use this for commercial purposes?
**A**: Yes! This is MIT licensed, free for commercial use.

### Q: Does this work with PostgreSQL?
**A**: Yes, there's a `database_postgres.py` adapter included.

### Q: Can I customize the pricing?
**A**: Absolutely! Edit the pricing in `app.py`.

### Q: Is this production-ready?
**A**: It's a solid foundation. For production, add:
- SSL/HTTPS
- Production database (PostgreSQL)
- Proper secret key management
- Email/SMS notifications
- Payment processing
- Monitoring and logging

### Q: How do I add more parking slots?
**A**: Modify the `parking_data` dictionary in `app.py`.

### Q: Can I change the UI colors?
**A**: Yes! Edit CSS variables in `static/css/style.css`.

---

## 🎓 Learning Resources

If you're new to the technologies used:

- **Flask**: [Official Flask Tutorial](https://flask.palletsprojects.com/tutorial/)
- **Bootstrap**: [Bootstrap Documentation](https://getbootstrap.com/docs/)
- **SQLite**: [SQLite Tutorial](https://www.sqlitetutorial.net/)
- **Python**: [Python.org Documentation](https://docs.python.org/)

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

Made with ❤️ by the ParkEasy Team

[Report Bug](https://github.com/YOUR-USERNAME/parkeasy/issues) · [Request Feature](https://github.com/YOUR-USERNAME/parkeasy/issues)

</div>
# 🚗 ParkEasy — Parking Slot Booking System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.x-green.svg)](https://flask.palletsprojects.com/)

Compact, actionable README inspired by the gitdocify style: short intro, quick start, configuration, API reference, and contribution guidelines.

TL;DR — Run locally:

```powershell
git clone <repo-url>
cd "Parking-beta"
pip install -r requirements.txt
python app.py
# open http://127.0.0.1:5000
```

## What is this

ParkEasy is a demo parking-slot booking app built with Flask. It exposes a simple booking UI (cinema-style seat selection), a few JSON APIs, and a small data layer used for development.

Why this README: gitdocify-style docs are short, scannable, and focused on getting you running quickly.

## Quick links

- Source: `app.py`, `database.py`, `templates/`, `static/`
- Demo (local): `http://127.0.0.1:5000`
- Config: environment variables and a small pricing table in `app.py`

## Quick start (Windows / PowerShell)

1. Clone the repo

```powershell
git clone <repo-url>
cd "Parking-beta"
```

2. Create a virtualenv (optional, recommended)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies

```powershell
pip install -r requirements.txt
```

4. Run

```powershell
python app.py
```

Open your browser at http://127.0.0.1:5000

## Configuration

Set these environment variables for development (PowerShell):

```powershell
$env:FLASK_ENV = 'development'
$env:FLASK_DEBUG = '1'
# $env:SECRET_KEY = 'a-secure-random-string'
```

Pricing is configured in `app.py` (search for `parking_data`, `PLATFORM_FEE`, `NIGHT_SURCHARGE`).

## Minimal API reference

Endpoints that matter for local development: brief examples.

- GET / — Home page
- GET /select-seats — Booking UI
- GET /parking — Parking layout
- GET /api/parking-status — JSON status of all slots
- POST /api/book-slots — Book slots (body: { type: string, slots: [string] })
- POST /api/calculate-fees — Compute fees (body: { base_amount })
- POST /api/reset-bookings — Reset demo bookings (admin/test)

Example response for `/api/parking-status`:

```json
{
  "vip": { "price": 500, "slots": ["V1","V2"], "booked": [] },
  "executive": { "price": 350, "slots": [], "booked": [] },
  "normal": { "price": 320, "slots": [], "booked": [] }
}
```

Notes:
- The project uses JSON files / in-memory structures for demo persistence. For production, swap to a real DB.
- The fee structure includes a platform fee and night surcharge; see `app.py` for exact values.

## Project layout

Top-level files you’ll care about:

- `app.py` — Flask app and routing
- `database.py` — small persistence helpers used by the demo
- `parking_data.json`, `parking_data1.json` — demo data
- `templates/` — Jinja2 templates (UI)
- `static/` — CSS and client assets

## Development notes

- Follow PEP8 for Python changes.
- Add tests when you change logic (there are currently no automated tests in the repo).
- Use the `/api/reset-bookings` endpoint while developing to reset demo state.

## Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feat/your-feature`
3. Commit and push
4. Open a PR with a short description

Please include: motivation, summary of changes, and any manual steps to test.

## License

MIT — see the `LICENSE` file.

---

If you want, I can also:

- add a short `CONTRIBUTING.md` with a PR checklist
- add PowerShell-friendly dev tasks in a `Makefile` or `tasks.json`

Changes made: trimmed and reorganized the original README into a short, developer-friendly, gitdoc-style README.
