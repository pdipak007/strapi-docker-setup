# Strapi Docker Setup with PostgreSQL and Nginx

This project sets up a complete Strapi CMS environment using Docker, with PostgreSQL as the database and Nginx as a reverse proxy.

## 📋 Prerequisites

- Docker Desktop installed on Windows
- Docker Compose (comes with Docker Desktop)
- At least 4GB of RAM available for Docker
- Ports 80, 1337, and 5432 available on your system

## 🏗️ Architecture

```
┌─────────────────┐
│   Browser       │
│ localhost:80    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Nginx         │
│   Port 80       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐      ┌──────────────────┐
│   Strapi        │◄────►│   PostgreSQL     │
│   Port 1337     │      │   Port 5432      │
└─────────────────┘      └──────────────────┘
         │                        │
         └────────┬───────────────┘
                  │
         ┌────────▼────────┐
         │  strapi-net     │
         │  Docker Network │
         └─────────────────┘
```

## 📁 Project Structure

```
project-root/
├── docker-compose.yml    # Docker Compose configuration
├── nginx.conf           # Nginx reverse proxy configuration
└── README.md            # This file
```

## 🚀 Setup Instructions

### Step 1: Clone or Create Project Directory

```bash
# Create a new directory for the project
mkdir strapi-docker-setup
cd strapi-docker-setup
```

### Step 2: Create Required Files

Create the following files in your project directory:
- `docker-compose.yml`
- `nginx.conf`

(Copy the content from this repository)

### Step 3: Start the Environment

```bash
# Start all containers in detached mode
docker-compose up -d

# Check if all containers are running
docker-compose ps
```

Expected output:
```
NAME                IMAGE                   STATUS
strapi-nginx        nginx:alpine            Up
strapi-app          strapi/strapi:latest    Up
strapi-postgres     postgres:15-alpine      Up (healthy)
```

### Step 4: Wait for Strapi to Initialize

Strapi needs time to initialize on first run (2-5 minutes). Monitor the logs:

```bash
# Follow Strapi logs
docker-compose logs -f strapi
```

Wait until you see messages like:
```
[YYYY-MM-DD HH:MM:SS.SSS] info: Server started successfully
```

### Step 5: Access Strapi Admin

1. Open your browser and navigate to: **http://localhost/admin**
2. You'll see the Strapi admin registration page
3. Create your first admin user:
   - First Name
   - Last Name
   - Email
   - Password (min 8 characters)

### Step 6: Verify the Setup

- **Admin Dashboard**: http://localhost/admin
- **API Endpoint**: http://localhost/api
- **Direct Strapi Access** (optional): http://localhost:1337

## 🔧 Configuration Details

### Docker Network

- **Network Name**: `strapi-net`
- **Driver**: bridge
- **Purpose**: Allows containers to communicate using service names

### PostgreSQL Configuration

- **Container Name**: strapi-postgres
- **Image**: postgres:15-alpine
- **Database**: strapi_db
- **Username**: strapi
- **Password**: strapi_password
- **Port**: 5432 (internal)
- **Volume**: postgres-data (persistent storage)

### Strapi Configuration

- **Container Name**: strapi-app
- **Image**: strapi/strapi:latest
- **Port**: 1337 (internal), exposed for testing
- **Volume**: strapi-data (persistent storage)
- **Database**: PostgreSQL (configured via environment variables)

### Nginx Configuration

- **Container Name**: strapi-nginx
- **Image**: nginx:alpine
- **Port**: 80 (mapped to host)
- **Config**: Custom nginx.conf for reverse proxy
- **Upstream**: strapi:1337

## 🛠️ Useful Commands

### View Logs

```bash
# All containers
docker-compose logs -f

# Specific container
docker-compose logs -f strapi
docker-compose logs -f postgres
docker-compose logs -f nginx
```

### Stop Containers

```bash
# Stop all containers
docker-compose stop

# Stop and remove containers
docker-compose down

# Stop, remove containers and volumes (WARNING: Deletes all data!)
docker-compose down -v
```

### Restart Containers

```bash
# Restart all
docker-compose restart

# Restart specific container
docker-compose restart strapi
```

### Access Container Shell

```bash
# Strapi container
docker exec -it strapi-app sh

# PostgreSQL container
docker exec -it strapi-postgres psql -U strapi -d strapi_db

# Nginx container
docker exec -it strapi-nginx sh
```

### Check Network

```bash
# List networks
docker network ls

# Inspect strapi-net
docker network inspect strapi-docker-setup_strapi-net
```

## 🔍 Troubleshooting

### Issue: Containers won't start

```bash
# Check Docker Desktop is running
# Check if ports 80, 1337, 5432 are available
netstat -ano | findstr :80
netstat -ano | findstr :1337
netstat -ano | findstr :5432

# Restart Docker Desktop
```

### Issue: Strapi shows database connection error

```bash
# Wait for PostgreSQL to be healthy
docker-compose ps

# Check PostgreSQL logs
docker-compose logs postgres

# Restart Strapi after PostgreSQL is ready
docker-compose restart strapi
```

### Issue: Cannot access http://localhost

```bash
# Check Nginx is running
docker-compose ps nginx

# Check Nginx configuration
docker exec -it strapi-nginx nginx -t

# Check Nginx logs
docker-compose logs nginx
```

### Issue: Port 80 already in use (Windows)

```bash
# Stop IIS or other services using port 80
# Or change nginx port in docker-compose.yml:
# ports:
#   - "8080:80"
# Then access via http://localhost:8080
```

## 🔒 Security Considerations

**⚠️ IMPORTANT FOR PRODUCTION:**

1. Change all default passwords in `docker-compose.yml`
2. Generate secure secrets for Strapi environment variables:
   - APP_KEYS
   - API_TOKEN_SALT
   - ADMIN_JWT_SECRET
   - TRANSFER_TOKEN_SALT
   - JWT_SECRET

3. Use environment files (.env) instead of hardcoded values
4. Enable HTTPS with SSL certificates
5. Restrict PostgreSQL port exposure
6. Implement firewall rules

## 📊 Monitoring

### Check Container Stats

```bash
docker stats
```

### Check Disk Usage

```bash
docker system df
```

## 🧹 Cleanup

```bash
# Remove everything (containers, networks, volumes)
docker-compose down -v

# Remove unused images
docker image prune -a
```

## 📚 Additional Resources

- [Strapi Documentation](https://docs.strapi.io/)
- [Docker Documentation](https://docs.docker.com/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## ✅ Success Criteria

- [ ] PostgreSQL container running and healthy
- [ ] Strapi container running and connected to PostgreSQL
- [ ] Nginx container running as reverse proxy
- [ ] All containers on `strapi-net` network
- [ ] Strapi admin accessible at http://localhost/admin
- [ ] Can create admin user and login
- [ ] Data persists after container restart

## 📝 Notes

- First startup takes 2-5 minutes as Strapi initializes
- Data persists in Docker volumes even after `docker-compose down`
- Use `docker-compose down -v` only if you want to delete all data
- Strapi will create its database schema automatically on first run

## 🎥 Demo Video

[Link to Loom video will be added here]

## 👤 Author

[Your Name]  
[Date: February 10, 2026]

## 📄 License

This project is for educational purposes.
