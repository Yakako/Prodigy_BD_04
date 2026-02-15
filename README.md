# Project 04: Redis Caching for API Performance Optimization

## 📋 Overview

This project demonstrates the implementation of Redis caching to optimize API performance in a Flask-based authentication system. It builds upon the JWT authentication system from Task 03 and adds comprehensive caching strategies to significantly reduce response times for frequently accessed endpoints.

## ✨ Features

### Core Caching Functionality
- **Redis Integration**: High-performance in-memory caching
- **Configurable Cache Timeouts**: Different TTLs for different data types
- **Automatic Cache Invalidation**: When data changes, cache is automatically cleared
- **Pattern-based Cache Keys**: Organized and manageable cache structure

### Performance Optimizations
- **Response Time Reduction**: Up to 95% faster responses for cached endpoints
- **Database Load Reduction**: Fewer queries to the database
- **Scalability**: Handle more concurrent users with same resources
- **Graceful Degradation**: System works even if Redis is unavailable

### Monitoring & Management
- **Cache Statistics**: Track hits, misses, and memory usage
- **Performance Testing**: Built-in tools to measure improvements
- **Admin Controls**: Clear cache, view stats, run benchmarks

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────┐     ┌─────────────┐
│   Client    │────▶│   API    │────▶│  Database   │
└─────────────┘     └──────────┘     └─────────────┘
                          │
                          ▼
                    ┌──────────┐
                    │  Redis   │
                    │  Cache   │
                    └──────────┘
```

### Caching Strategy

| Endpoint | Cache Key Pattern | TTL | Invalidation Trigger |
|----------|------------------|-----|----------------------|
| GET /users | `cache:get_all_users:*` | 60s | User create/update/delete |
| GET /users/stats | `stats:get_user_stats:*` | 300s | User create/update/delete |
| GET /user/<id> | `user:get_user:*<id>*` | 120s | User update/delete |

## 🚀 Installation

### Prerequisites
- Python 3.8+
- Redis Server (or Docker)
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd project-04-redis-caching
```

### Step 2: Set Up Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Start Redis (Choose One)

**Option A: Using Docker (Recommended)**
```bash
docker-compose up -d
# Redis will be available at localhost:6379
# Redis Commander UI at http://localhost:8081
```

**Option B: Native Installation**
```bash
# Ubuntu/Debian
sudo apt-get install redis-server
sudo systemctl start redis-server

# macOS
brew install redis
brew services start redis

# Windows
# Download from https://github.com/microsoftarchive/redis/releases
```

### Step 5: Run the Application
```bash
python app_with_cache.py
```

The server will start at `http://localhost:5000`

## 📚 API Documentation

### Public Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | API information and cache status |
| POST | `/register` | Register a new user |
| POST | `/login` | Login and get JWT token |

### Protected Endpoints (Authentication Required)

| Method | Endpoint | Description | Required Role | Cached |
|--------|----------|-------------|---------------|--------|
| GET | `/users` | Get all users | Admin | ✅ 60s |
| GET | `/users/stats` | Get user statistics | Admin | ✅ 300s |
| GET | `/user/<id>` | Get specific user | Admin or Owner | ✅ 120s |
| PUT | `/user/<id>` | Update user | Admin or Owner | ❌ (invalidates cache) |
| DELETE | `/user/<id>` | Delete user | Admin or Owner | ❌ (invalidates cache) |

### Admin Cache Management

| Method | Endpoint | Description | Required Role |
|--------|----------|-------------|---------------|
| POST | `/cache/clear` | Clear all cache | Admin |
| GET | `/cache/stats` | Get cache statistics | Admin |
| GET | `/performance-test` | Run performance benchmarks | Admin |

## 🎯 Usage Examples

### 1. Register a User
```bash
curl -X POST http://localhost:5000/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "Password@123"
  }'
```

### 2. Login
```bash
curl -X POST http://localhost:5000/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "Admin@123"
  }'
```

### 3. Access Cached Endpoint
```bash
# First request (cache miss - slower)
curl -X GET http://localhost:5000/users \
  -H "Authorization: Bearer <your-token>"

# Second request (cache hit - much faster)
curl -X GET http://localhost:5000/users \
  -H "Authorization: Bearer <your-token>"
```

### 4. View Cache Statistics
```bash
curl -X GET http://localhost:5000/cache/stats \
  -H "Authorization: Bearer <admin-token>"
```

### 5. Clear Cache
```bash
curl -X POST http://localhost:5000/cache/clear \
  -H "Authorization: Bearer <admin-token>"
```

## 📊 Performance Benchmarks

Run the performance test suite:
```bash
python test_performance.py
```

### Expected Results

| Scenario | Without Cache | With Cache | Improvement |
|----------|--------------|------------|-------------|
| Get all users (first request) | ~1000ms | ~1000ms | Cache Miss |
| Get all users (subsequent) | ~1000ms | ~50ms | 20x faster |
| Get user stats | ~500ms | ~5ms | 100x faster |
| Get single user | ~200ms | ~10ms | 20x faster |
| 50 concurrent requests | ~2000ms | ~60ms | 33x faster |

### Sample Output
```
🚀 PERFORMANCE BENCHMARK SUITE
============================================================

📊 TEST 1: Get All Users (/users)
------------------------------------------------------------
🔵 With Caching:
  First request (cache miss): 1050.23ms
  Second request (cache hit): 52.14ms
  Improvement: 95.0%
  Speedup: 20.1x

📊 TEST 2: Get User Stats (/users/stats)
------------------------------------------------------------
  Cache Miss: 512.45ms
  Cache Hit: 4.23ms
  Improvement: 99.2%

📋 PERFORMANCE SUMMARY
============================================================
✅ Caching improved /users endpoint by 95.0%
✅ Average response time reduced from 1050ms to 52ms
```

## 🔧 Configuration

### Environment Variables
```bash
# Flask Configuration
export SECRET_KEY="your-secret-key-here"
export JWT_SECRET_KEY="your-jwt-secret-key"

# Redis Configuration
export REDIS_HOST="localhost"
export REDIS_PORT="6379"
export REDIS_DB="0"
export REDIS_PASSWORD=""

# Cache Configuration
export CACHE_DEFAULT_TIMEOUT="300"  # seconds
```

### Cache Timeouts
```python
CACHE_CONFIG = {
    'users_list': 60,      # 1 minute
    'user_stats': 300,      # 5 minutes
    'single_user': 120,     # 2 minutes
    'default': 300          # 5 minutes
}
```

## 📈 Monitoring with Redis Commander

Access the Redis web interface at `http://localhost:8081` to:
- View all cached keys
- Monitor memory usage
- Inspect cached values
- Delete specific keys
- Track cache statistics

## 🧪 Testing

### Unit Tests
```bash
python -m pytest tests/
```

### Performance Tests
```bash
python test_performance.py
```

### Load Testing with Apache Bench
```bash
# Test without cache
ab -n 100 -c 10 -H "Authorization: Bearer <token>" http://localhost:5000/users

# Test with cache (after warming)
ab -n 100 -c 10 -H "Authorization: Bearer <token>" http://localhost:5000/users
```

## 🏗️ Project Structure

```
project-04-redis-caching/
├── app_with_cache.py          # Main application with caching
├── test_performance.py        # Performance testing script
├── docker-compose.yml         # Docker setup for Redis
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── tests/
│   ├── test_cache.py          # Cache unit tests
│   └── test_api.py            # API endpoint tests
└── docs/
    ├── architecture.png       # Architecture diagram
    └── performance_graphs.png # Performance visualization
```

## 🎓 Key Concepts Learned

1. **Cache-Aside Pattern**: Application checks cache before database
2. **Write-Through Cache**: Updates go to both cache and database
3. **Cache Invalidation**: Strategies to keep cache consistent
4. **TTL Management**: Different timeouts for different data types
5. **Cache Performance Metrics**: Hit ratio, latency, memory usage

## 🔒 Security Considerations

- **Sensitive Data**: Never cache passwords or tokens
- **Authentication**: Cache only for authenticated requests
- **Data Isolation**: Different cache keys for different users
- **Cache Poisoning**: Validate data before caching

## 🚀 Production Deployment

### Using Gunicorn
```bash
gunicorn -w 4 -b 0.0.0.0:5000 app_with_cache:app
```

### Using Docker
```bash
# Build image
docker build -t api-with-cache .

# Run container
docker run -p 5000:5000 \
  -e REDIS_HOST=redis-server \
  --link redis:redis-server \
  api-with-cache
```

### Nginx Configuration
```nginx
upstream api_server {
    server 127.0.0.1:5000;
}

server {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://api_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 🐛 Troubleshooting

### Redis Connection Issues
```bash
# Check if Redis is running
redis-cli ping
# Should return "PONG"

# Check Redis logs
docker logs redis-cache

# Test connection from Python
python -c "import redis; redis.Redis().ping()"
```

### Cache Not Working
```bash
# Check cache keys
redis-cli keys "*"

# Check cache statistics
curl http://localhost:5000/cache/stats -H "Authorization: Bearer <token>"

# Clear cache and retry
curl -X POST http://localhost:5000/cache/clear -H "Authorization: Bearer <token>"
```

## Author
- Name: Pruonh Kimliya
- Email: kimliyapruonh@gmail.com

---
