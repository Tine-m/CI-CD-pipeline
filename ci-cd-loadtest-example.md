# Example CI/CD + Load Testing with GitHub Actions 

This example shows how to **achieve fast flow** in a DevOps pipeline while still including **substantial performance testing**. The example is meant to illustrate the principles of balancing "fast" and "reliable". The message: “Speed with safety” is an architectural & process choice.

The example uses:
- **Fast CI pipeline** for commits and pull requests (smoke performance tests)
- **Nightly load test pipeline** for heavier load tests
- **k6** as the load testing tool
- **GitHub Actions** for CI/CD

---

## 📁 Project Structure

```text
.
├─ app/
│  ├─ pom.xml
│  └─ src/...
├─ docker/
│  ├─ Dockerfile
│  └─ docker-compose.perf.yml
├─ perf-tests/
│  ├─ smoke.js
│  └─ load.js
└─ .github/
   └─ workflows/
      ├─ ci-fast.yml
      └─ perf-nightly.yml
```

---

## 🧱 Dockerfile

**`docker/Dockerfile`**

```dockerfile
# Simple example for a Java web app
FROM eclipse-temurin:21-jdk
WORKDIR /app
COPY app/target/app.jar .
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

---

## ⚙️ Docker Compose (Performance Environment)

**`docker/docker-compose.perf.yml`**

```yaml
version: '3.8'
services:
  app:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
```

---

## 🚀 Fast Performance Smoke Test

**`perf-tests/smoke.js`**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

// Lightweight "smoke" performance test
export const options = {
  vus: 5,
  duration: '30s',
  thresholds: {
    http_req_failed: ['rate<0.01'],       // < 1% errors
    http_req_duration: ['p(95)<300'],     // 95% of requests under 300 ms
  },
};

export default function () {
  const res = http.get(__ENV.BASE_URL + '/api/health');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

---

## 💥 Load Test (Nightly)

**`perf-tests/load.js`**

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

// Heavier load test with stages
export const options = {
  stages: [
    { duration: '2m', target: 50 },
    { duration: '5m', target: 200 },
    { duration: '2m', target: 0 },
  ],
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<500', 'p(99)<1000'],
  },
};

export default function () {
  const res = http.get(__ENV.BASE_URL + '/api/orders');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

---

## ⚡ Fast CI Workflow

**`.github/workflows/ci-fast.yml`**

```yaml
name: ci-fast

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Build & Unit Tests
        run: mvn -B -f app/pom.xml test

  perf-smoke:
    needs: build-test
    runs-on: ubuntu-latest

    services:
      app:
        image: app-under-test:latest
        ports:
          - 8080:8080
        options: >-
          --health-cmd="curl -f http://localhost:8080/actuator/health || exit 1"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install k6
        run: |
          curl -sSL https://github.com/grafana/k6/releases/latest/download/k6-v0.51.0-linux-amd64.tar.gz -o k6.tar.gz
          tar -xzf k6.tar.gz
          sudo mv k6-v*/k6 /usr/local/bin/k6

      - name: Wait for app to be ready
        run: |
          for i in {1..30}; do
            if curl -fsS http://localhost:8080/actuator/health >/dev/null; then
              echo "App is up"
              exit 0
            fi
            echo "Waiting for app..."
            sleep 2
          done
          echo "App did not start in time"
          exit 1

      - name: Run smoke performance test
        env:
          BASE_URL: http://localhost:8080
        run: k6 run perf-tests/smoke.js
```

---

## 🌙 Nightly Load Test Workflow

**`.github/workflows/perf-nightly.yml`**

```yaml
name: perf-nightly

on:
  schedule:
    - cron: '0 20 * * *'  # Run every night at 20:00 UTC
  workflow_dispatch:       # Allow manual trigger

jobs:
  load-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build app image
        run: docker build -t perf-app:latest -f docker/Dockerfile .

      - name: Start performance environment
        run: |
          docker compose -f docker/docker-compose.perf.yml up -d
          echo "Waiting for services..."
          sleep 30

      - name: Install k6
        run: |
          curl -sSL https://github.com/grafana/k6/releases/latest/download/k6-v0.51.0-linux-amd64.tar.gz -o k6.tar.gz
          tar -xzf k6.tar.gz
          sudo mv k6-v*/k6 /usr/local/bin/k6

      - name: Run load test
        env:
          BASE_URL: http://localhost:8080
        run: k6 run perf-tests/load.js

      - name: Tear down environment
        if: always()
        run: docker compose -f docker/docker-compose.perf.yml down
```

---

## How It Fits the DevOps Flow

| Tier | Purpose | Frequency | Duration | Example |
|------|----------|------------|-----------|----------|
| **1** | Fast CI (build, test, smoke perf) | On every commit/PR | <10 min | `ci-fast.yml` |
| **2** | Substantial load test | Nightly or manually | 10–60 min | `perf-nightly.yml` |
| **3** | Release gating | Optional | — | Compare perf reports |
| **4** | Production monitoring | Continuous | — | Prometheus + Grafana SLOs |

---

## Key Takeaways

- Demonstrates how **fast pipelines** and **heavier tests** coexist.  
- Break performance and see:
  - Smoke test fails → stops merge.
  - Load test fails → blocks release.
  - Explain how you would gate a “go live” 
- Reinforce DevOps principle:  
  **“Speed with safety”** = tiered, automated, observable pipelines.


---

## 🔒 Gating “go live”

### Short answer
> I would gate “go live” by only allowing deployment to production if the version has passed automated quality checks — especially the nightly load test and monitoring thresholds.
>
> The fast CI pipeline allows commits to merge quickly, but the release is blocked until performance and reliability criteria (SLOs) are met.

### A bit longer answer showing solid understanding
> To gate a “go live,” I would separate the fast CI pipeline from the release stage.
> Developers can merge freely after fast tests (unit, integration, and smoke performance tests).
> A release pipeline runs heavier checks — for example, load tests in a production-like environment, and security or regression checks.
> Only if those succeed does the pipeline automatically promote the build to production (or require manual approval).
> This way, we keep fast feedback but still protect production with a release gate.

### The (advanced) DevOps answer
> Gating “go live” means introducing an automated or manual quality gate between staging and production.
> 
> My pipeline would:
>
> 1. Run fast CI checks on every commit (unit, integration, smoke perf).
> 2. Trigger a heavier nightly performance pipeline that measures p95 latency and error rates under realistic load.
> 3. Compare results against baseline SLOs.
> 4. If metrics are within limits, mark the artifact as “release-ready.”
> 5. The deployment job then checks this flag — only those artifacts can be promoted to production (via blue/green or canary).
>    - If the performance or reliability thresholds fail, the version is blocked from “go live” and an issue is created automatically.

✅ This ensures we gate releases, not commits, and combine speed with safety.

