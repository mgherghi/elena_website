# 🚀 CleanMatch - Docker Deployment

Complete Docker setup for the CleanMatch cleaning services marketplace.

## ⚡ Quick Start (3 Steps)

```bash
# 1. Make scripts executable
chmod +x start-docker.sh

# 2. Start everything
./start-docker.sh

# 3. Open your browser
open http://localhost:3000
```

**That's it!** 🎉

---

## 📋 What You Get

- ✅ **Frontend** - React app with Romanian localization (port 3000)
- ✅ **Backend** - FastAPI REST API (port 8001)
- ✅ **Database** - MongoDB 7.0 (port 27017)
- ✅ **Auto-restart** - Services restart on failure
- ✅ **Health checks** - Ensures services are ready
- ✅ **Data persistence** - MongoDB data preserved

---

## 🎯 Available Scripts

### Start Everything
```bash
./start-docker.sh
```
This will:
- Check Docker installation
- Stop any existing containers
- Build images (first time takes ~5 minutes)
- Start all services
- Show status and access URLs

### Stop Everything
```bash
./stop-docker.sh
```

### View Logs
```bash
# All services
./logs-docker.sh

# Specific service
./logs-docker.sh frontend
./logs-docker.sh backend
./logs-docker.sh mongodb
```

---

## 🌐 Access Your Application

Once started, access:

| Service | URL | Description |
|---------|-----|-------------|
| **Frontend** | http://localhost:3000 | Main application |
| **Backend API** | http://localhost:8001/api/ | REST API |
| **API Docs** | http://localhost:8001/docs | Swagger UI |
| **MongoDB** | mongodb://localhost:27017 | Database |

---

## 📦 What's Inside?

### Services Configuration

```yaml
Frontend (cleanmatch-frontend)
├── Port: 3000 → 80
├── Built with: React + Tailwind + Shadcn
├── Served by: Nginx
└── Features: Romanian UI, Responsive design

Backend (cleanmatch-backend)
├── Port: 8001
├── Built with: FastAPI + Python 3.11
├── API: RESTful endpoints
└── Features: CORS enabled, Health checks

MongoDB (cleanmatch-mongodb)
├── Port: 27017
├── Version: 7.0
├── Database: cleanmatch_db
└── Persistence: Docker volume
```
