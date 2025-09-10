# My Personal Red Hat Developer Hub (RHDH) Local Setup

Welcome to my personal RHDH Local setup - customized for my development workflow and learning!

## 🎯 What's Included

This repository contains my personalized Red Hat Developer Hub Local configuration with:

- **Python Flask App** - My personal web service with full API documentation
- **ULP Platform System** - My development platform organization
- **Custom Catalog Entities** - My services and APIs properly documented
- **Personal Configuration** - Tailored for my development needs

## 🚀 Quick Start

### Prerequisites
- Docker and Docker Compose
- Basic knowledge of containers

### Running RHDH Local

```bash
# Clone this repository
git clone https://github.com/YOUR_USERNAME/rhdh-local-personal.git
cd rhdh-local-personal

# Start RHDH Local
docker compose up -d

# Access RHDH
open http://localhost:7007
```

### Access
- **URL**: http://localhost:7007
- **Login**: Use "GUEST" for now
- **Catalog**: Browse my services and APIs

## 📋 My Services

### Python Flask App
- **Type**: Web Service
- **Endpoints**: `/`, `/hello`, `/health`, `/datetime`, `/time`, `/date`
- **API Documentation**: Full OpenAPI 3.0 specification
- **Health Check**: http://localhost:8080/health

### ULP Platform
- **Type**: Development Platform
- **Contains**: All my personal services and tools
- **Owner**: Me (user:default/user)

## 🔧 Customization

### Adding New Services
1. Edit `configs/catalog-entities/components.override.yaml`
2. Add your service definition
3. Restart RHDH: `docker compose restart rhdh`

### Configuration Files
- `configs/app-config/app-config.local.yaml` - Local app configuration
- `configs/catalog-entities/components.override.yaml` - My custom services
- `configs/catalog-entities/users.override.yaml` - User management

## 🛠️ Management Commands

```bash
# Start RHDH
docker compose up -d

# Stop RHDH
docker compose down

# Restart RHDH
docker compose restart rhdh

# View logs
docker compose logs rhdh

# Check status
docker compose ps
```

## 📚 Learning RHDH

This setup is perfect for learning Red Hat Developer Hub:

1. **Service Catalog** - See how services are organized
2. **API Documentation** - Understand how APIs are documented
3. **System Organization** - Learn about system grouping
4. **Search** - Explore the search capabilities
5. **TechDocs** - Documentation management (when added)

## 🔄 Updates from Upstream

To get updates from the original RHDH Local:

```bash
# Add upstream remote
git remote add upstream https://github.com/redhat-developer/rhdh-local.git

# Fetch updates
git fetch upstream

# Merge updates (be careful with conflicts)
git merge upstream/main
```

## 📝 Notes

- This is my personal development setup
- Based on Red Hat Developer Hub Local
- Customized for my learning and development needs
- Not for production use
- Full control over all configurations

## 🤝 Contributing

This is my personal repository, but I'm happy to share learnings and improvements!

---

**Original RHDH Local**: https://github.com/redhat-developer/rhdh-local
**Red Hat Developer Hub**: https://red.ht/rhdh