# Strapi Docker Setup
Dockerized Strapi CMS with PostgreSQL and Nginx reverse proxy.

## Architecture
- PostgreSQL: Database (port 5432)
- Strapi: CMS application (port 1337)
- Nginx: Reverse proxy (port 80)
- Network: strapi-net (custom bridge network)

## Quick Start
### 1.Start all containers
```
docker-compose up -d
```
### 2.Check status
```
docker-compose ps
```
### 3.View logs
```
docker-compose logs -f strapi
```
### 4.Stop containers
```
docker-compose down
```
## Access
- Strapi Admin: ``` http://localhost/admin ```
- Direct Access:``` http://localhost:1337/admin ```

## Configuration
### Database (PostgreSQL)
- Database: strapi_db
- User: strapi
- Password: strapi_password
### Docker Network
- Name: strapi-net
- Type: Bridge
### Files
- docker-compose.yml - Container orchestration
- nginx.conf - Reverse proxy configuration
- .env.example - Environment variables template
### First Time Setup
- Start containers: docker-compose up -d
- Wait 5 minutes for Strapi installation
- Access: ``` http://localhost/admin ```
- Create admin account

## Troubleshooting
### 1.View all logs
```
docker-compose logs
```
### 2.Restart a container
```
docker-compose restart strapi
```
### 3.Clean restart
```
docker-compose down -v
docker-compose up -d
```
## Screenshots
<img width="1915" height="1016" alt="Screenshot 2026-02-10 170415" src="https://github.com/user-attachments/assets/90f4e927-4d76-40ee-9e2d-ca36e18d0818" />
<img width="1919" height="1019" alt="Screenshot 2026-02-10 170321" src="https://github.com/user-attachments/assets/1d118770-460a-4a2d-ac15-d1caecf69e11" />
<img width="1919" height="1017" alt="Screenshot 2026-02-10 170356" src="https://github.com/user-attachments/assets/df5f10f5-dbb6-4b64-8d85-819760e7b1fe" />
