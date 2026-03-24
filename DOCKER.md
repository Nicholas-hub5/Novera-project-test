# Docker Setup Guide

This project includes Docker configuration for containerized deployment. The setup includes:
- **Backend**: Python Flask API running with Gunicorn
- **Frontend**: React/TypeScript app built with Vite and served with Nginx
- **Database**: PostgreSQL database

## Prerequisites

- Docker Desktop (or Docker Engine)
- Docker Compose v1.29+

## Quick Start

### 1. Clone Environment Variables
```bash
cp .env.example .env
```

Edit `.env` and update the values for your environment.

### 2. Build and Start Containers
```bash
docker-compose up -d
```

This will:
- Create and start a PostgreSQL database
- Build and start the backend API (port 5000)
- Build and start the frontend (port 80)

### 3. Initialize Database (if needed)
```bash
docker-compose exec backend alembic upgrade head
```

### 4. Access the Application
- **Frontend**: http://localhost
- **API**: http://localhost:5000
- **Database**: localhost:5432

## Common Commands

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

### Stop Containers
```bash
docker-compose down
```

### Stop and Remove Data
```bash
docker-compose down -v
```

### Rebuild Images
```bash
docker-compose build --no-cache
```

### Run Backend Tests
```bash
docker-compose run backend pytest
```

### Execute Commands in Running Container
```bash
# Backend
docker-compose exec backend python -c "import sys; print(sys.version)"

# Frontend
docker-compose exec frontend npm list
```

## Development Mode

To run in development mode with hot reloading:

1. Update `docker-compose.yml` - change backend and frontend services to use development commands
2. For backend, modify the CMD to: `CMD ["flask", "run", "--host", "0.0.0.0"]`
3. For frontend, modify the CMD to use vite dev server instead of nginx

Or simply run services locally without Docker during development.

## Production Considerations

Before deploying to production:

1. **Security**:
   - Change `SECRET_KEY` in `.env`
   - Use strong `DB_PASSWORD`
   - Enable HTTPS/SSL in Nginx configuration
   - Use environment-specific `.env` files

2. **Performance**:
   - Adjust Gunicorn workers based on your CPU cores
   - Consider using a reverse proxy (Nginx/HAProxy)
   - Add caching headers in Nginx config

3. **Database**:
   - Regular backups of `postgres_data` volume
   - Monitor database logs
   - Run migrations before deployment

4. **Monitoring**:
   - Add health checks
   - Set up logging aggregation
   - Monitor container resource usage

## Troubleshooting

### Port Already in Use
```bash
# Find and kill process on port
lsof -ti:5000 | xargs kill -9
lsof -ti:80 | xargs kill -9
```

### Database Connection Issues
```bash
# Test database connection
docker-compose exec backend psql -U taskapp_user -d taskapp_db -h db -c "SELECT 1"
```

### Frontend Not Updating
```bash
# Rebuild frontend
docker-compose build --no-cache frontend
docker-compose up -d frontend
```

### View Container Details
```bash
docker-compose ps
docker-compose inspect backend
```

## File Structure
```
- docker-compose.yml       # Orchestrates all services
- .dockerignore           # Files to exclude from Docker build context
- .env.example            # Example environment variables
- taskapp_backend/Dockerfile    # Backend service definition
- taskapp_frontend/Dockerfile   # Frontend service definition
```

## Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Flask with Gunicorn](https://flask.palletsprojects.com/en/2.3.x/deploying/wsgi-gunicorn/)
- [Nginx in Docker](https://hub.docker.com/_/nginx)
