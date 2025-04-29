# Installation Guide

This guide will walk you through installing the Tempora C2 Framework on your system.

## Prerequisites

Before installing Tempora, ensure you have the following installed:

- Python 3.8 or higher
- Redis 6.0 or higher
- Node.js 14 or higher (for web interface)
- Docker and Docker Compose (optional)

## Installation Methods

### Method 1: Manual Installation

1. Clone the repository:
```bash
git clone https://github.com/sud0gh0st-pwn/T3mp0ra_C2.git
cd T3mp0ra_C2
```

2. Create and activate a virtual environment:
```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate
# On Unix or MacOS:
source .venv/bin/activate
```

3. Install Python dependencies:
```bash
pip install -r requirements.txt
```

4. Install Node.js dependencies (for web interface):
```bash
cd src/frontend
npm install
```

5. Create necessary directories:
```bash
mkdir -p logs data/redis
```

### Method 2: Docker Installation

1. Clone the repository:
```bash
git clone https://github.com/sud0gh0st-pwn/T3mp0ra_C2.git
cd T3mp0ra_C2
```

2. Build and start the containers:
```bash
docker-compose up -d
```

## Redis Setup

### Using System Redis

1. Install Redis:
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install redis-server

# CentOS/RHEL
sudo yum install redis
```

2. Start Redis service:
```bash
sudo systemctl start redis-server
sudo systemctl enable redis-server
```

### Using Docker Redis

```bash
docker run --name tempora-redis -p 6379:6379 -v $(pwd)/data/redis:/data -d redis:alpine redis-server --appendonly yes
```

## Configuration

1. Copy the example environment file:
```bash
cp .env.example .env
```

2. Edit the `.env` file with your configuration:
```bash
# Server Configuration
SERVER_HOST=0.0.0.0
SERVER_PORT=4444
REDIS_HOST=localhost
REDIS_PORT=6379

# Security Settings
ENCRYPTION_KEY=your_encryption_key
HMAC_KEY=your_hmac_key

# Web Interface
WEB_HOST=0.0.0.0
WEB_PORT=5001
```

## Verification

To verify your installation:

1. Start the Redis server if not running
2. Start the C2 server:
```bash
python src/server.py
```

3. Start the web interface:
```bash
cd src/frontend
python run.py
```

4. Access the web interface at `http://localhost:5001`

## Troubleshooting

If you encounter any issues during installation:

1. Check the [Troubleshooting Guide](../troubleshooting/common-issues.md)
2. Verify all prerequisites are installed correctly
3. Check the logs in the `logs` directory
4. Ensure Redis is running and accessible

## Next Steps

- [Quick Start Guide](../getting-started/quick-start.md)
- [Configuration Guide](../getting-started/configuration.md)
- [Security Best Practices](../security/best-practices.md) 