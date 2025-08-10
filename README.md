cat > README.md << 'EOF'
# VIP Safety API

Backend API for Very Individual Protection App – built with Django & Django REST Framework

## 🚀 Features

- **User Authentication**: Clerk integration for secure user management
- **Subscription Management**: Stripe integration for payment processing
- **Emergency Services**: Real-time emergency contact and location services
- **Admin Dashboard**: Comprehensive admin interface
- **RESTful API**: Clean, documented API endpoints
- **Security**: JWT authentication, CORS, and security middleware

## 🛠️ Tech Stack

- **Framework**: Django 4.2+ with Django REST Framework
- **Database**: PostgreSQL
- **Authentication**: Clerk
- **Payments**: Stripe
- **Task Queue**: Celery with Redis
- **Deployment**: AWS (Docker containers)

## 📋 Prerequisites

- Python 3.9+
- PostgreSQL 13+
- Redis 6+
- Node.js 18+ (for admin dashboard)

## 🔧 Installation

1. Clone the repository:
```bash
git clone https://github.com/Brian-Opindi/vip-safety-api.git
cd vip-safety-api