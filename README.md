# quickstart-project

A comprehensive project template with quick start, Docker, and deployment instructions.

## Quick Start

### Prerequisites

- Node.js 18+ or Python 3.8+
- Git
- Your preferred code editor

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/notaibut/quickstart-project.git
   cd quickstart-project
   ```

2. Install dependencies:
   ```bash
   # For Node.js projects
   npm install
   
   # For Python projects
   pip install -r requirements.txt
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. Run the application:
   ```bash
   # For Node.js
   npm start
   
   # For Python
   python app.py
   ```

5. Open your browser and navigate to `http://localhost:3000`

## Docker

### Building the Docker Image

```bash
# Build the image
docker build -t quickstart-project .

# Run the container
docker run -p 3000:3000 quickstart-project
```

### Using Docker Compose

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### Development with Docker

```bash
# Run in development mode with volume mounting
docker run -p 3000:3000 -v $(pwd):/app quickstart-project:dev

# Or use the development compose file
docker-compose -f docker-compose.dev.yml up
```

## Deployment

### Production Environment Setup

1. **Environment Configuration**:
   ```bash
   # Set production environment variables
   export NODE_ENV=production
   export DATABASE_URL=your_production_database_url
   export SECRET_KEY=your_production_secret_key
   ```

2. **Build for Production**:
   ```bash
   # For Node.js
   npm run build
   
   # For Python
   pip install -r requirements.txt --no-dev
   ```

### Deployment Options

#### Option 1: Traditional Server Deployment

```bash
# 1. SSH into your server
ssh user@your-server.com

# 2. Clone and setup the project
git clone https://github.com/notaibut/quickstart-project.git
cd quickstart-project

# 3. Install dependencies and start
npm install --production
npm start
```

#### Option 2: Docker Deployment

```bash
# 1. Build and push to registry
docker build -t your-registry/quickstart-project:latest .
docker push your-registry/quickstart-project:latest

# 2. Deploy on target server
docker pull your-registry/quickstart-project:latest
docker run -d -p 80:3000 \
  --name quickstart-project \
  --restart unless-stopped \
  your-registry/quickstart-project:latest
```

#### Option 3: Cloud Platform Deployment

**Heroku:**
```bash
# Install Heroku CLI and login
heroku create quickstart-project-app
heroku config:set NODE_ENV=production
git push heroku main
```

**AWS EC2:**
```bash
# Use AWS CLI or console to create EC2 instance
# SSH into instance and follow traditional deployment steps
```

**DigitalOcean:**
```bash
# Create droplet via API or console
# Use Docker deployment option
```

### Production Checklist

- [ ] Environment variables configured
- [ ] Database connection tested
- [ ] SSL/TLS certificates installed
- [ ] Domain name configured
- [ ] Monitoring and logging setup
- [ ] Backup strategy implemented
- [ ] Security headers configured
- [ ] Performance optimization applied

### Monitoring

```bash
# Check application health
curl http://your-domain.com/health

# Monitor logs
tail -f /var/log/app.log

# Check system resources
top
df -h
```

### Troubleshooting

#### Common Issues

1. **Port already in use**:
   ```bash
   lsof -ti:3000 | xargs kill -9
   ```

2. **Database connection failed**:
   - Check database credentials
   - Verify database server is running
   - Test connection manually

3. **Docker container won't start**:
   ```bash
   docker logs container_name
   docker exec -it container_name /bin/bash
   ```

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -am 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@example.com or create an issue in this repository.
