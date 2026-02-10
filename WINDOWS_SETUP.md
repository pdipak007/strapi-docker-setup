# Quick Start Guide for Windows

## Prerequisites Check

1. **Install Docker Desktop for Windows**
   - Download from: https://www.docker.com/products/docker-desktop
   - Install and restart your computer
   - Open Docker Desktop and ensure it's running

2. **Verify Installation**
   ```cmd
   docker --version
   docker-compose --version
   ```

## Step-by-Step Setup

### 1. Create Project Folder
```cmd
mkdir strapi-docker-setup
cd strapi-docker-setup
```

### 2. Download/Create Files
Place these files in your project folder:
- `docker-compose.yml`
- `nginx.conf`
- `README.md`
- `.env.example` (optional)
- `.gitignore` (optional)

### 3. Start Docker Desktop
- Make sure Docker Desktop is running (check system tray)
- Wait until Docker Desktop shows "Running"

### 4. Open Command Prompt or PowerShell
```cmd
cd path\to\strapi-docker-setup
```

### 5. Start All Containers
```cmd
docker-compose up -d
```

### 6. Monitor Progress
```cmd
docker-compose logs -f strapi
```

Press `Ctrl+C` to stop following logs (containers keep running)

### 7. Wait for Initialization
- First time: 2-5 minutes
- Look for: "Server started successfully" message

### 8. Access Strapi Admin
- Open browser: http://localhost/admin
- Create your admin account

## Common Windows Issues

### Port 80 Already in Use
If you get "port 80 is already in use":

**Option 1: Stop IIS (if installed)**
```cmd
# Run as Administrator
net stop w3svc
```

**Option 2: Use Different Port**
Edit `docker-compose.yml`, change:
```yaml
nginx:
  ports:
    - "8080:80"  # Changed from "80:80"
```
Then access: http://localhost:8080/admin

### Docker Desktop Not Starting
1. Restart computer
2. Run Docker Desktop as Administrator
3. Check WSL 2 is installed (required for Docker Desktop)

### WSL 2 Installation
If Docker Desktop asks for WSL 2:
```cmd
# Run in PowerShell as Administrator
wsl --install
```
Restart computer after installation.

### Firewall Issues
Allow Docker Desktop through Windows Firewall:
1. Windows Security → Firewall & network protection
2. Allow an app through firewall
3. Find Docker Desktop and check both Private and Public

## Useful Windows Commands

### Check Port Usage
```cmd
netstat -ano | findstr :80
netstat -ano | findstr :1337
netstat -ano | findstr :5432
```

### Kill Process on Port (if needed)
```cmd
# Find PID from netstat output, then:
taskkill /PID [PID_NUMBER] /F
```

### View Running Containers
```cmd
docker ps
```

### Stop Everything
```cmd
docker-compose down
```

### Complete Cleanup
```cmd
docker-compose down -v
docker system prune -a
```

## Testing the Setup

1. **Check all containers are running:**
   ```cmd
   docker-compose ps
   ```
   You should see 3 containers: postgres, strapi, nginx

2. **Test Nginx reverse proxy:**
   - http://localhost (should redirect to Strapi)
   - http://localhost/admin (Strapi admin)

3. **Check network:**
   ```cmd
   docker network ls
   ```
   You should see `strapi-docker-setup_strapi-net`

## Recording Loom Video

### What to Show:
1. Open Command Prompt/PowerShell
2. Navigate to project folder
3. Run `docker-compose ps` to show containers
4. Run `docker network ls` to show network
5. Open browser to http://localhost/admin
6. Show Strapi admin registration page
7. Create admin account
8. Show Strapi dashboard
9. Explain the architecture (3 containers, 1 network)

### Loom Setup:
1. Install Loom desktop app or Chrome extension
2. Choose "Screen + Camera" recording
3. Select the window or screen
4. Start recording
5. Follow the demo script above
6. Stop recording and copy the link

## Next Steps

1. Create a GitHub repository
2. Commit all files (except .env if created)
3. Create a Pull Request
4. Record Loom video
5. Post in team channel with PR and Loom links

## Success Checklist

- [ ] Docker Desktop installed and running
- [ ] All 3 containers running (`docker-compose ps`)
- [ ] Network created (`strapi-net`)
- [ ] Can access http://localhost/admin
- [ ] Created admin user successfully
- [ ] Data persists after restart
- [ ] README.md completed
- [ ] Loom video recorded
- [ ] PR created
- [ ] Posted in team channel

Good luck! 🚀
