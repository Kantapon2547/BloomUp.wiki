# BloomUp Installation Guide

## Prerequisites

Before starting, make sure you have the following installed:

- **Node.js** (>= 16.x recommended)
- **npm** (comes with Node.js)
- **Docker** (>= 20.x)
- **Docker Compose** (>= 2.x)

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/Kantapon2547/BloomUp.git
cd BloomUp
```

### 2. Set Up Environment Variables

#### Create `.env` file in the `backend` directory

Navigate to the backend folder and create a `.env` file with the following content:

```bash
# Backend Database (Docker)
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_DB=BloomUp_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=YOUR_POSTGRES_PASSWORD_HERE

# JWT Configuration
# Generate your own secret key in production
JWT_SECRET=YOUR_JWT_SECRET_KEY_HERE

# Google OAuth
GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID_HERE
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET_HERE

# Frontend API Endpoint
NEXT_PUBLIC_API_URL=http://localhost:8000
REACT_APP_API_URL=http://localhost:8000
```

**Steps to create the file:**
1. Open a terminal and navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Create the `.env` file:
   - **Windows**: `type nul > .env`
   - **macOS/Linux**: `touch .env`
3. Open the file in your text editor and paste the content above
4. Replace the placeholder values with your actual credentials:
   - `YOUR_POSTGRES_PASSWORD_HERE`: Create a secure password
   - `YOUR_JWT_SECRET_KEY_HERE`: Generate a random secret (e.g., run `openssl rand -base64 32`)
   - `YOUR_GOOGLE_CLIENT_ID_HERE`: Get from [Google Cloud Console](https://console.cloud.google.com)
   - `YOUR_GOOGLE_CLIENT_SECRET_HERE`: Get from Google Cloud Console

---

## Installation & Running the Application

### Option A: Using Docker (Recommended)

**1. Build and start all services:**
```bash
docker compose up --build
```

This will start:
- Frontend (React) on `http://localhost:3000`
- Backend API on `http://localhost:8000`
- PostgreSQL database on `localhost:5432`
- pgAdmin on `http://localhost:5051`

**2. Stop the application:**
```bash
docker compose down
```

**3. Remove containers, networks, and volumes:**
```bash
docker compose down -v
```

---

### Option B: Without Docker (Manual Setup)

#### Backend Setup

**1. Navigate to backend directory:**
```bash
cd backend
```

**2. Create and activate virtual environment:**

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Install Python dependencies:**
```bash
pip install -r requirements.txt
```

**4. Run the backend server:**
```bash
python manage.py runserver
```
The backend will run on `http://localhost:8000`

#### Frontend Setup

**1. Navigate to frontend directory (open a new terminal):**
```bash
cd frontend
```

**2. Install Node dependencies:**
```bash
npm install
```

**3. Start the frontend:**
```bash
npm start
```
The frontend will run on `http://localhost:3000`
