---
name: setup-locust-master-slave
description: Setup and configure Locust master-slave distributed load testing with Docker. Use when: scaling load tests across multiple workers, distributing load across containers, setting up CI/CD load testing pipelines, testing high-throughput APIs.
version: 1.0.0
author: bavithiranhardy14
license: MIT
tags: [locust, load-testing, docker, performance, distributed]
testingTypes: [performance]
frameworks: [locust]
languages: [python]
domains: [api]
agents: [github-copilot, cursor, claude-code]
---

# Locust Master-Slave Distributed Load Testing

## Overview



This skill guides you through setting up and running **Locust in master-slave mode** for distributed load testing. The master coordinates test execution while workers simulate concurrent users.

### Architecture

```
┌─────────────────────────────────────────┐
│      Locust Master (Web UI)             │
│      ├─ Coordinates test execution      │
│      ├─ Aggregates metrics              │
│      └─ Provides web dashboard (8089)   │
└────────────┬────────────────────────────┘
             │
    ┌────────┼────────┐
    │        │        │
┌───▼───┐┌──▼──┐  ┌──▼──┐
│Worker │Worker │  Worker│ (Multiple containers)
│  1-5  │ 6-10 │  ...   │ Each with concurrent users
└───────┴──────┘  └──────┘
```

## Prerequisites

- Python 3.11+
- Docker & Docker Compose
- Locust 2.42.1+
- Target API endpoint accessible from containers

## Quick Start (5 Minutes)

### 1. Verify Requirements File

```bash
# Ensure requirements.txt contains:
cat requirements.txt
# Should show:
# locust==2.42.1
# requests==2.32.2
# python-dotenv>=1.0.0
```

### 2. Start Distributed Load Test

```bash
# PowerShell
docker compose down
docker compose up --build -d

# Check containers are running
docker compose ps
```

### 3. Access Web Dashboard

Open browser: **http://localhost:8089**

---

## Complete Setup Guide

### Step 1: Create Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy project files
COPY . .

# Environment variable for API token
ENV LOCUSTFILE_PATH="/app/locustfile.py"

EXPOSE 8089

# Default entry (overridden by docker-compose)
CMD ["locust", "-f", "locustfile.py"]
```

### Step 2: Create docker-compose.yml

```yaml
version: "3.8"

services:
  locust-master:
    build: .
    image: rewardrally-locust:latest
    container_name: locust-master
    command: >
      locust -f locustfile.py
      --master
      --host https://ecom-extension.rewardrally.in
      --expect-workers 10
    ports:
      - "8089:8089"
    env_file:
      - .env
    volumes:
      - ./reports:/app/reports
      - ./body.json:/app/body.json:ro
      - ./locustfile.py:/app/locustfile.py:ro
      - ./locustfilecreateOrder.py:/app/locustfilecreateOrder.py:ro
      - ./locustfileStoreCredit.py:/app/locustfileStoreCredit.py:ro

  locust-worker:
    image: rewardrally-locust:latest
    deploy:
      replicas: 10
    command: >
      locust -f locustfile.py
      --worker
      --master-host locust-master
    env_file:
      - .env
    depends_on:
      - locust-master
    volumes:
      - ./body.json:/app/body.json:ro
      - ./locustfile.py:/app/locustfile.py:ro
      - ./locustfilecreateOrder.py:/app/locustfilecreateOrder.py:ro
      - ./locustfileStoreCredit.py:/app/locustfileStoreCredit.py:ro
```

### Step 3: Create .env File

```bash
# .env
API_BEARER_TOKEN=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ...
API_HOST=https://ecom-extension.rewardrally.in
SHOPIFY_WEBHOOK_URL=https://ecom-extension.rewardrally.in/webhooks/orders/create
SHOPIFY_APP_SECRET=db28a38b364c2caa4d8ba2279b9174a1
```

### Step 4: Create Locustfile

**locustfile.py**

```python
from locust import HttpUser, task, between
import os
import json

class WidgetCallsUser(HttpUser):
    wait_time = between(0.2, 0.5)

    def on_start(self):
        # Load token from environment
        self.token = os.getenv("API_BEARER_TOKEN", "")
        self.headers = {
            "Authorization": f"Bearer {self.token}",
            "Content-Type": "application/json"
        }
        self.user_ids = ["8867111108773"]
        self.app_id = "69553d0a6dc84d2688bdef65"
        self.gamification_user_id = "69aa9ba72c0a1a33c8fda48d"

    @task(1)
    def referral_api(self):
        """Test referral endpoint"""
        with self.client.get(
            f"/v1/referral/user/{self.gamification_user_id}",
            headers=self.headers,
            name="Referral API",
            catch_response=True
        ) as response:
            if response.status_code == 200:
                response.success()
            else:
                response.failure(f"Status: {response.status_code}")

    @task(10)
    def user_points(self):
        """Test user points endpoint"""
        import random
        payload = {
            "userId": random.choice(self.user_ids),
            "appId": self.app_id
        }
        with self.client.post(
            "/user-points",
            json=payload,
            headers=self.headers,
            name="User Points",
            catch_response=True
        ) as response:
            if response.status_code == 200:
                response.success()
            else:
                response.failure(f"Status: {response.status_code}")
```

---

## Running Distributed Tests

### Start All Services

```bash
# Build and start master + 10 workers
docker compose up --build -d

# View logs
docker compose logs -f locust-master

# View worker logs
docker compose logs -f locust-worker
```

### Scale to Different Worker Count

```bash
# Scale to 20 workers
docker compose up -d --scale locust-worker=20

# Scale back to 5 workers
docker compose up -d --scale locust-worker=5

# Check status
docker compose ps
```

### Stop Services

```bash
# Stop all containers (keep volumes)
docker compose stop

# Stop and remove all containers
docker compose down

# Stop and remove everything including volumes
docker compose down -v
```

---

## Web Dashboard Usage

### Access Dashboard

```
http://localhost:8089
```

### Dashboard Features

| Feature | Purpose |
|---------|---------|
| **Statistics** | View response times, request counts, failures |
| **Charts** | Real-time visualization of load metrics |
| **Current RPS** | Requests per second across all workers |
| **Response Times** | Min, max, median response times |
| **Failures** | Track failed requests and errors |

### Running a Test

1. **Click "New test run"**
2. **Set parameters:**
   - Number of users: 500 (start with smaller number)
   - Spawn rate: 10 (users per second)
   - Duration: 300 (seconds) - leave blank for continuous
3. **Click "Start swarming"**
4. **Monitor metrics** in real-time
5. **Stop test** when done or at duration end

---

## Command-Line Options Reference

### Master Options

```bash
locust -f locustfile.py \
  --master \                          # Run as master
  --host https://api.example.com \   # Target URL
  --expect-workers 10 \              # Expected worker count
  --web \                             # Enable web UI (default)
  --bind 0.0.0.0:8089                # Listen on all interfaces
```

### Worker Options

```bash
locust -f locustfile.py \
  --worker \                          # Run as worker
  --master-host locust-master \      # Master hostname
  --master-port 5557                 # Master port (default)
```

### Load Test Options

```bash
locust -f locustfile.py \
  -u 500 \                            # Number of users
  -r 10 \                             # Spawn rate (users/sec)
  -t 5m \                             # Test duration (5 minutes)
  --run-time 5m                       # Alternative duration format
```

---

## Performance Tuning

### Optimize for Load Testing

```yaml
# docker-compose.yml - Increase resources
services:
  locust-master:
    environment:
      - PYTHONUNBUFFERED=1
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G

  locust-worker:
    deploy:
      replicas: 20  # More workers
      resources:
        limits:
          cpus: '1'
          memory: 1G
```

### Locustfile Optimization

```python
from locust import HttpUser, task, between, events

class OptimizedUser(HttpUser):
    wait_time = between(0.5, 2)
    
    # Connection pooling for better performance
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Reuse connections
        self.client.verify = False  # Only for testing!

    @task
    def health_check(self):
        """Keep-alive task with low weight"""
        self.client.get("/health", name="Health Check")
```

---

## Troubleshooting

### Issue: Workers Not Connecting

```bash
# Check master is ready
docker compose logs locust-master

# Verify network
docker network ls
docker inspect rewardrally_loadtesting_default

# Restart all services
docker compose down -v && docker compose up -d
```

### Issue: High Memory Usage

```bash
# Limit worker memory
docker compose down
# Edit docker-compose.yml to add resource limits
# Then restart
docker compose up -d
```

### Issue: Connection Refused

```bash
# Verify target API is accessible from container
docker compose exec locust-master curl https://ecom-extension.rewardrally.in

# Check firewall/network policies
docker compose logs locust-worker | grep -i error
```

### Issue: Slow Response Times

```bash
# Increase spawn rate gradually
# Start with 50 users, increase by 50 every minute
# Monitor response times at each step

# Reduce verbosity for performance
# Edit locustfile.py to reduce logging
```

---

## Best Practices

### 1. Load Test Progression

```python
# Start small, increase gradually
# Users:    50  → 100 → 250 → 500 → 1000
# Duration: 5m → 10m  → 15m  → 20m  → 30m
# Monitor: Response time, CPU, Memory, Error rate
```

### 2. Realistic User Behavior

```python
from locust import HttpUser, task, between

class RealisticUser(HttpUser):
    wait_time = between(1, 5)  # User think time
    
    @task
    def workflow(self):
        # Simulate real user workflow
        self.login()
        self.browse_items()
        self.add_to_cart()
        self.checkout()
```

### 3. Monitoring

```bash
# Export results
docker cp locust-master:/app/reports reports

# Monitor in real-time
watch -n 5 'docker compose stats'

# Check logs
docker compose logs --tail=50 -f locust-master
```

### 4. Test Reports

```python
# In locustfile.py
from locust import events
import json

@events.test_stop.add_listener
def on_test_stop(environment, **kwargs):
    """Save results when test completes"""
    stats = environment.stats
    with open("reports/results.json", "w") as f:
        json.dump(stats.to_dict(), f)
```

---

## Advanced: Custom LoadTest Scenarios

### Scenario 1: Progressive Load

```yaml
# docker-compose.yml
services:
  locust-master:
    environment:
      - LOCUST_SCENARIO=progressive
    volumes:
      - ./scenarios/progressive.py:/app/progressive.py:ro
```

**scenarios/progressive.py**

```python
from locust import HttpUser, task, between
import time

class ProgressiveLoadUser(HttpUser):
    wait_time = between(1, 2)
    
    def on_start(self):
        # Get current time to calculate phases
        self.start_time = time.time()
        self.phase_duration = 60  # 1 minute per phase
    
    def get_current_phase(self):
        elapsed = time.time() - self.start_time
        return int(elapsed // self.phase_duration)
    
    @task
    def api_call(self):
        phase = self.get_current_phase()
        # Vary behavior based on phase
        if phase == 0:
            self.light_load()
        elif phase == 1:
            self.medium_load()
        else:
            self.heavy_load()
    
    def light_load(self):
        self.client.get("/health")
    
    def medium_load(self):
        self.client.get("/api/users")
    
    def heavy_load(self):
        self.client.post("/api/orders", json={"item": "test"})
```

### Scenario 2: Spike Testing

```python
from locust import HttpUser, task, between
import random
import time

class SpikeTestUser(HttpUser):
    wait_time = between(0.1, 1)
    
    def on_start(self):
        self.spike_time = time.time()
    
    @task
    def spike_test(self):
        elapsed = time.time() - self.spike_time
        
        # Normal for 60 seconds, spike for 30 seconds
        if (int(elapsed) % 90) < 60:
            time.sleep(random.uniform(1, 5))  # Normal wait
        else:
            time.sleep(random.uniform(0.1, 0.5))  # Spike
        
        self.client.get("/api/data")
```

---

## Performance Benchmarks

### Example Results (1000 Users, 50 Workers)

```
Requests/sec:        5,234
Avg Response Time:   245 ms
Min Response Time:   45 ms
Max Response Time:   2,543 ms
95th Percentile:     890 ms
Failure Rate:        0.2%
```

---

## Integration with CI/CD

### GitHub Actions Example

```yaml
name: Load Test

on: [push]

jobs:
  load-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Start load test
        run: docker compose up -d
      - name: Wait for test
        run: sleep 300
      - name: Get results
        run: docker cp locust-master:/app/reports reports
      - name: Upload results
        uses: actions/upload-artifact@v3
        with:
          name: load-test-results
          path: reports/
```

---

## Useful Commands

```bash
# Start fresh
docker compose down -v && docker compose up --build -d

# View all logs
docker compose logs -f

# Connect to master container
docker compose exec locust-master bash

# Run specific locustfile
docker compose exec locust-master locust -f locustfilecreateOrder.py --master

# Export results to CSV
docker compose exec locust-master locust -f locustfile.py --headless -u 100 -r 10 -t 60s --csv=results

# Monitor resource usage
docker stats locust-master locust-worker

# View network traffic
docker compose exec locust-master tcpdump -i eth0 -n host ecom-extension.rewardrally.in
```

---

## Scaling Guidelines

| Users | Workers | CPUs | Memory | Spawn Rate |
|-------|---------|------|--------|------------|
| 50-100 | 1-2 | 1 | 1GB | 10/sec |
| 100-500 | 5-10 | 2 | 2GB | 20/sec |
| 500-1000 | 10-20 | 4 | 4GB | 25/sec |
| 1000+ | 20+ | 8+ | 8GB+ | 50/sec |

---

## Next Steps

1. **Customize locustfile.py** for your API workflows
2. **Configure .env** with your API credentials
3. **Run initial test** with 100 users for 5 minutes
4. **Monitor metrics** and identify bottlenecks
5. **Scale gradually** based on API capacity
6. **Generate reports** for stakeholders
7. **Automate in CI/CD** for continuous testing

For more information, see [Locust Documentation](https://docs.locust.io/)
