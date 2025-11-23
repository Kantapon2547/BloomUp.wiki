# BloomUp Installation Guide

### Follow these steps to get the project running locally:


## Prerequisites
Before starting, make sure you have the following installed:

- **Node.js** (>= 16.x recommended)  
- **npm** (comes with Node.js)  
- **Docker** (>= 20.x)  
- **Docker Compose** (>= 2.x)  

---

## Installation Steps

### 1. Clone the Repository
c
git clone https://github.com/Kantapon2547/BloomUp.git
cd BloomUp
```
### 2. Manual Setup 

**Backend Setup**

1. Navigate to backend directory

```bash
cd backend
```

2. Create virtual environment:

```bash
python -m venv venv
# Activate the virtual environment
# macOS/Linux
source venv/bin/activate
# Windows
.venv\Scripts\activate
```

3. Install dependencies

```bash
# Install required packages
pip install -r requirements.txt
```

**Frontend Setup**

1. Navigate to frontend directory

```bash
cd frontend
```
2. Install dependencies

```bash
npm install
```


### 3. Running the Application 
Build and start all services (API, Client, PostgreSQL, and pgAdmin):

**With Docker**

```bash
docker compose up --build
```
To stop the containers, press CTRL + C or run:

```bash
docker compose down
```

**Without Docker (Run Services Individually)**

Frontend

```bash
cd frontend
npm install
npm start
```

Backend

```bash
docker-compose up db api
```

### 4. Access the Services

- 🌐 Frontend (React Client): http://localhost:3000
* 🗄️ pgAdmin : http://localhost:5051



### 5. Set up Guideline for .env file

Use this in .env:

```bash
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_NAME=BloomUp_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=mypassword
REACT_APP_GOOGLE_CLIENT_ID=846327272635-hnmgchffj7dja1pit529mt5oohtkl0vm.apps.googleusercontent.com

--- EMAIL SETTINGS ---
MAIL_USERNAME=kantapon.he@ku.th
MAIL_PASSWORD=wojehrlgswiygasg
MAIL_FROM=kantapon.he@ku.th
MAIL_PORT=587
MAIL_SERVER=smtp.gmail.com
MAIL_STARTTLS=True
MAIL_SSL_TLS=False
```
