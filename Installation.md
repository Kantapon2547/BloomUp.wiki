# BloomUp Installation Guide

## Installation Steps

Follow these steps to get the project running locally:
---

## Prerequisites
Before starting, make sure you have the following installed:

- **Node.js** (>= 16.x recommended)  
- **npm** (comes with Node.js)  
- **Docker** (>= 20.x)  
- **Docker Compose** (>= 2.x)  

---
### 1. Clone the Repository
```bash
git clone https://github.com/Kantapon2547/BloomUp.git
cd BloomUp
```
### 2. Install Dependencies
```bash
# Install required packages
pip install -r requirements.txt
```

### 3. Run with Docker Compose
Build and start all services (API, Client, PostgreSQL, and pgAdmin):

```bash
docker compose up --build
```
To stop the containers, press CTRL + C or run:

```bash
docker compose down
```

To remove containers, networks, and volumes:

```bash
docker compose down -v
```

### Alternative: Run Frontend Manually

If you only want to run the React frontend without Docker:

```bash
cd frontend
npm install
npm start
```

### 4. Access the Services

- 🌐 Frontend (React Client): http://localhost:3000