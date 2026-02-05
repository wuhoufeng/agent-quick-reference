# Agent应用部署配置：Docker和Kubernetes

## 目录

- [x] 1. Docker部署
- [x] 2. Kubernetes部署
- [x] 3. CI/CD集成
- [x] 4. 监控和日志
- [x] 5. 安全配置
- [x] 6. 生产环境优化

---

# 1. Docker部署

## 1.1 基础Dockerfile

### 目标
创建一个生产级的Docker镜像，用于Agent应用部署

### Dockerfile

```dockerfile
# 多阶段构建：第一阶段 - 构建阶段
FROM python:3.11-slim as builder

# 设置工作目录
WORKDIR /app

# 安装构建依赖
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    make \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖文件
COPY requirements.txt .

# 安装Python依赖
RUN pip install --no-cache-dir -r requirements.txt

# 第二阶段 - 运行阶段
FROM python:3.11-slim

# 设置环境变量
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# 创建非root用户
RUN groupadd -r appuser && useradd -r -g appuser appuser

# 设置工作目录
WORKDIR /app

# 从构建阶段复制依赖
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages

# 复制应用代码
COPY --chown=appuser:appuser . .

# 创建必要的目录
RUN mkdir -p /app/logs /app/data /app/cache \
    && chown -R appuser:appuser /app/logs /app/data /app/cache

# 切换到非root用户
USER appuser

# 暴露端口
EXPOSE 8000

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')" || exit 1

# 启动命令
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 优化版本（使用Poetry）

```dockerfile
FROM python:3.11-slim as builder

# 安装Poetry
RUN pip install poetry

# 设置工作目录
WORKDIR /app

# 复制pyproject.toml和poetry.lock
COPY pyproject.toml poetry.lock* ./

# 配置Poetry（不创建虚拟环境）
RUN poetry config virtualenvs.create false \
    && poetry install --no-dev --no-interaction --no-ansi

# 运行阶段
FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --from=builder /app .
COPY --chown=appuser:appuser . .

RUN mkdir -p /app/logs /app/data /app/cache \
    && chown -R appuser:appuser /app/logs /app/data /app/cache

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')" || exit 1

CMD ["poetry", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 1.2 docker-compose.yml

### 开发环境

```yaml
version: '3.8'

services:
  # Agent应用
  agent-app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: agent-app
    ports:
      - "8000:8000"
    environment:
      - ENVIRONMENT=development
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - LANGCHAIN_API_KEY=${LANGCHAIN_API_KEY}
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/agentdb
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - ./app:/app/app
      - ./logs:/app/logs
      - ./data:/app/data
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - agent-network
    restart: unless-stopped

  # PostgreSQL数据库
  postgres:
    image: postgres:15-alpine
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: agentdb
      POSTGRES_HOST_AUTH_METHOD: trust
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-network
    restart: unless-stopped

  # Redis缓存
  redis:
    image: redis:7-alpine
    container_name: redis
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-network
    restart: unless-stopped

  # 向量数据库（Chroma）
  chroma:
    image: chromadb/chroma:latest
    container_name: chroma
    ports:
      - "8001:8000"
    volumes:
      - chroma-data:/chroma/chroma
    environment:
      - ALLOW_RESET=TRUE
    networks:
      - agent-network
    restart: unless-stopped

  # 监控 - Prometheus
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/usr/share/prometheus/console_libraries'
      - '--web.console.templates=/usr/share/prometheus/consoles'
    networks:
      - agent-network
    restart: unless-stopped

  # 监控 - Grafana
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - agent-network
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  postgres-data:
  redis-data:
  chroma-data:
  prometheus-data:
  grafana-data:

networks:
  agent-network:
    driver: bridge
```

### 生产环境

```yaml
version: '3.8'

services:
  agent-app:
    image: your-registry/agent-app:${VERSION:-latest}
    container_name: agent-app-prod
    ports:
      - "8000:8000"
    environment:
      - ENVIRONMENT=production
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - LOG_LEVEL=INFO
      - WORKERS=${WORKERS:-4}
    volumes:
      - agent-logs:/app/logs
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - agent-network
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
    restart: unless-stopped

  # 使用外部数据库
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - agent-network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD} --appendonly yes
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - agent-network
    restart: unless-stopped

volumes:
  postgres-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/postgres
  redis-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/redis
  agent-logs:
    driver: local

networks:
  agent-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

## 1.3 .dockerignore

```dockerignore
# Git
.git
.gitignore
.gitattributes

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
*.egg-info/
dist/
build/
*.egg

# 虚拟环境
venv/
env/
ENV/
.venv/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# 测试和覆盖率
.pytest_cache/
.coverage
htmlcov/
.tox/
.hypothesis/

# 文档
docs/
*.md
!README.md

# 临时文件
*.log
*.tmp
*.temp
.DS_Store

# 环境变量
.env
.env.*
!.env.example

# 数据和缓存
data/
cache/
logs/
*.db
*.sqlite

# Docker
Dockerfile*
docker-compose*
.dockerignore
```

## 1.4 部署脚本

### build-and-push.sh

```bash
#!/bin/bash

set -e

# 配置
REGISTRY="your-registry.com"
IMAGE_NAME="agent-app"
VERSION=${1:-$(git describe --tags --abbrev=0 2>/dev/null || echo "latest")}
FULL_IMAGE="${REGISTRY}/${IMAGE_NAME}:${VERSION}"

echo "Building image: ${FULL_IMAGE}"

# 构建镜像
docker build \
  --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
  --build-arg VCS_REF=$(git rev-parse --short HEAD) \
  -t ${FULL_IMAGE} \
  -t ${REGISTRY}/${IMAGE_NAME}:latest \
  .

echo "Pushing image: ${FULL_IMAGE}"

# 推送镜像
docker push ${FULL_IMAGE}
docker push ${REGISTRY}/${IMAGE_NAME}:latest

echo "Build and push complete: ${FULL_IMAGE}"
```

### deploy.sh

```bash
#!/bin/bash

set -e

VERSION=${1:-latest}
ENV=${2:-production}

echo "Deploying version ${VERSION} to ${ENV}"

# 拉取最新镜像
docker-compose -f docker-compose.${ENV}.yml pull

# 停止旧容器
docker-compose -f docker-compose.${ENV}.yml down

# 启动新容器
docker-compose -f docker-compose.${ENV}.yml up -d

# 健康检查
echo "Waiting for health check..."
for i in {1..30}; do
  if curl -f http://localhost:8000/health > /dev/null 2>&1; then
    echo "Application is healthy!"
    break
  fi
  echo "Waiting... ($i/30)"
  sleep 2
done

echo "Deployment complete!"
```

---

# 2. Kubernetes部署

## 2.1 基础资源定义

### Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: agent-system
  labels:
    name: agent-system
    environment: production
```

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: agent-config
  namespace: agent-system
data:
  ENVIRONMENT: "production"
  LOG_LEVEL: "INFO"
  WORKERS: "4"
  MAX_CONNECTIONS: "100"
  CACHE_TTL: "3600"
  PROMETHEUS_PORT: "9090"
  GRAFANA_PORT: "3000"
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: agent-secrets
  namespace: agent-system
type: Opaque
stringData:
  # API密钥（Base64编码）
  openai-api-key: "${OPENAI_API_KEY}"
  langchain-api-key: "${LANGCHAIN_API_KEY}"
  
  # 数据库凭证
  database-url: "${DATABASE_URL}"
  redis-password: "${REDIS_PASSWORD}"
  
  # 其他敏感配置
  jwt-secret: "${JWT_SECRET}"
  encryption-key: "${ENCRYPTION_KEY}"
```

## 2.2 Deployment

### 主应用Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agent-app
  namespace: agent-system
  labels:
    app: agent-app
    version: v1
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: agent-app
  template:
    metadata:
      labels:
        app: agent-app
        version: v1
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "9090"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: agent-app
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      
      containers:
      - name: agent-app
        image: your-registry/agent-app:latest
        imagePullPolicy: Always
        
        ports:
        - name: http
          containerPort: 8000
          protocol: TCP
        - name: metrics
          containerPort: 9090
          protocol: TCP
        
        envFrom:
        - configMapRef:
            name: agent-config
        - secretRef:
            name: agent-secrets
        
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          successThreshold: 1
          failureThreshold: 3
        
        volumeMounts:
        - name: logs
          mountPath: /app/logs
        - name: cache
          mountPath: /app/cache
      
      volumes:
      - name: logs
        emptyDir: {}
      - name: cache
        emptyDir: {}
      
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - agent-app
              topologyKey: kubernetes.io/hostname
      
      tolerations:
      - key: "node.kubernetes.io/not-ready"
        operator: "Exists"
        effect: "NoExecute"
        tolerationSeconds: 300
      
      nodeSelector:
        workload: agent
      
      terminationGracePeriodSeconds: 30
```

### 数据库Deployment（使用StatefulSet）

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: agent-system
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:15-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: agent-secrets
              key: postgres-user
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: agent-secrets
              key: postgres-password
        - name: POSTGRES_DB
          value: agentdb
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        
        livenessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - postgres
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - postgres
          initialDelaySeconds: 5
          periodSeconds: 5
      
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 100Gi
```

## 2.3 Service

### 主应用Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: agent-app-service
  namespace: agent-system
  labels:
    app: agent-app
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
spec:
  type: LoadBalancer
  selector:
    app: agent-app
  ports:
  - name: http
    port: 80
    targetPort: 8000
    protocol: TCP
  - name: metrics
    port: 9090
    targetPort: 9090
    protocol: TCP
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600
```

### 内部Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: agent-system
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
  - name: postgres
    port: 5432
    targetPort: 5432
    protocol: TCP
```

## 2.4 HorizontalPodAutoscaler (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: agent-app-hpa
  namespace: agent-system
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: agent-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
      - type: Pods
        value: 2
        periodSeconds: 60
      selectPolicy: Min
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 4
        periodSeconds: 15
      selectPolicy: Max
```

## 2.5 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: agent-app-ingress
  namespace: agent-system
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-window: "1m"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.agent.example.com
    secretName: agent-app-tls
  rules:
  - host: api.agent.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: agent-app-service
            port:
              number: 80
```

## 2.6 Monitoring Stack

### Prometheus

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: agent-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
      - name: prometheus
        image: prom/prometheus:latest
        ports:
        - containerPort: 9090
        args:
          - '--config.file=/etc/prometheus/prometheus.yml'
          - '--storage.tsdb.path=/prometheus'
          - '--web.console.libraries=/usr/share/prometheus/console_libraries'
          - '--web.console.templates=/usr/share/prometheus/consoles'
        volumeMounts:
        - name: prometheus-config
          mountPath: /etc/prometheus
        - name: prometheus-data
          mountPath: /prometheus
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
      volumes:
      - name: prometheus-config
        configMap:
          name: prometheus-config
      - name: prometheus-data
        persistentVolumeClaim:
          claimName: prometheus-pvc
```

### Grafana

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: agent-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana
        image: grafana/grafana:latest
        ports:
        - containerPort: 3000
        env:
        - name: GF_SECURITY_ADMIN_USER
          valueFrom:
            secretKeyRef:
              name: grafana-secrets
              key: admin-user
        - name: GF_SECURITY_ADMIN_PASSWORD
          valueFrom:
            secretKeyRef:
              name: grafana-secrets
              key: admin-password
        - name: GF_INSTALL_PLUGINS
          value: "grafana-piechart-panel"
        volumeMounts:
        - name: grafana-data
          mountPath: /var/lib/grafana
        - name: grafana-config
          mountPath: /etc/grafana/provisioning
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
      volumes:
      - name: grafana-data
        persistentVolumeClaim:
          claimName: grafana-pvc
      - name: grafana-config
        configMap:
          name: grafana-config
```

---

# 3. CI/CD集成

## 3.1 GitHub Actions

```yaml
name: Agent CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        default: 'staging'
        type: choice
        options:
        - staging
        - production

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: agent-app

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Log in to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=sha,prefix={{branch}}-
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
    
    - name: Run tests
      run: |
        docker run --rm ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest \
          python -m pytest tests/ -v --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage.xml
        fail_ci_if_error: false

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Configure kubectl
      run: |
        echo "${{ secrets.KUBE_CONFIG_STAGING }}" | base64 -d > kubeconfig
        export KUBECONFIG=kubeconfig
    
    - name: Deploy to staging
      run: |
        kubectl set image deployment/agent-app \
          agent-app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
          -n agent-system
        kubectl rollout status deployment/agent-app -n agent-system
    
    - name: Run smoke tests
      run: |
        # 等待Pod就绪
        kubectl wait --for=condition=ready pod -l app=agent-app -n agent-system --timeout=300s
        
        # 运行smoke test
        kubectl run smoke-test --rm -i --restart=Never --image=curlimages/curl \
          -- curl -f http://agent-app-service.agent-system.svc.cluster.local/health

  deploy-production:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Configure kubectl
      run: |
        echo "${{ secrets.KUBE_CONFIG_PRODUCTION }}" | base64 -d > kubeconfig
        export KUBECONFIG=kubeconfig
    
    - name: Deploy to production
      run: |
        # 更新镜像
        kubectl set image deployment/agent-app \
          agent-app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest \
          -n agent-system
        
        # 滚动更新
        kubectl rollout status deployment/agent-app -n agent-system
        
        # 验证部署
        kubectl get pods -n agent-system -l app=agent-app
    
    - name: Notify deployment
      if: success()
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        text: 'Production deployment successful! ${{ github.sha }}'
        webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

## 3.2 GitLab CI

```yaml
stages:
  - build
  - test
  - deploy-staging
  - deploy-production

variables:
  REGISTRY: registry.gitlab.com/your-org/agent-app
  IMAGE_NAME: $CI_REGISTRY_IMAGE

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $CI_REGISTRY
  script:
    - docker build -t $IMAGE_NAME:$CI_COMMIT_SHA .
    - docker push $IMAGE_NAME:$CI_COMMIT_SHA
    - docker tag $IMAGE_NAME:$CI_COMMIT_SHA $IMAGE_NAME:latest
    - docker push $IMAGE_NAME:latest
  only:
    - main
    - develop
    - merge_requests

test:
  stage: test
  image: $IMAGE_NAME:$CI_COMMIT_SHA
  script:
    - python -m pytest tests/ -v --cov=app
    - python -m flake8 app/
    - python -m mypy app/
  coverage: '/TOTAL\s+\d+\s+\d+\s+(\d+)%/'
  artifacts:
    reports:
      coverage_report:
        path: coverage.xml
        format: cobertura

deploy-staging:
  stage: deploy-staging
  image: bitnami/kubectl:latest
  environment:
    name: staging
    url: https://staging.agent.example.com
  before_script:
    - kubectl config use-context staging
  script:
    - kubectl set image deployment/agent-app agent-app=$IMAGE_NAME:$CI_COMMIT_SHA -n agent-system
    - kubectl rollout status deployment/agent-app -n agent-system
  only:
    - develop

deploy-production:
  stage: deploy-production
  image: bitnami/kubectl:latest
  environment:
    name: production
    url: https://api.agent.example.com
  when: manual
  before_script:
    - kubectl config use-context production
  script:
    - kubectl set image deployment/agent-app agent-app=$IMAGE_NAME:$CI_COMMIT_SHA -n agent-system
    - kubectl rollout status deployment/agent-app -n agent-system
  only:
    - main
```

---

# 4. 监控和日志

## 4.1 Prometheus配置

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: 'agent-prod'
    environment: 'production'

alerting:
  alertmanagers:
  - static_configs:
    - targets:
      - alertmanager:9093

rule_files:
  - '/etc/prometheus/rules/*.yml'

scrape_configs:
  # Agent应用监控
  - job_name: 'agent-app'
    kubernetes_sd_configs:
    - role: pod
      namespaces:
        names:
        - agent-system
    relabel_configs:
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
    - source_labels: [__address__, __metrics_path__]
      action: replace
      regex: ([^:]+)(?::\d+)?;(.+)
      replacement: $1:$2
      target_label: __address__
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
      replacement: $1
    - action: labelmap
      regex: __meta_kubernetes_namespace
      replacement: namespace
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: pod

  # Kubernetes组件监控
  - job_name: 'kubernetes-nodes'
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    kubernetes_sd_configs:
    - role: node
    relabel_configs:
    - action: labelmap
      regex: __meta_kubernetes_node_label_(.+)
      replacement: $1
    - source_labels: [__address__]
      regex: '(.*):10250'
      replacement: '${1}:9100'
      target_label: __address__

  # Prometheus自身监控
  - job_name: 'prometheus'
    static_configs:
    - targets: ['localhost:9090']
```

## 4.2 告警规则

```yaml
# alerts.yml
groups:
  - name: agent_app_alerts
    interval: 30s
    rules:
    # 高错误率告警
    - alert: HighErrorRate
      expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
      for: 5m
      labels:
        severity: critical
        service: agent-app
      annotations:
        summary: "High error rate detected"
        description: "Error rate is {{ $value }} errors/second"

    # 高延迟告警
    - alert: HighLatency
      expr: histogram_quantile(0.99, http_request_duration_seconds) > 2
      for: 10m
      labels:
        severity: warning
        service: agent-app
      annotations:
        summary: "High latency detected"
        description: "99th percentile latency is {{ $value }}s"

    # Pod重启告警
    - alert: PodRestarting
      expr: increase(kube_pod_container_status_restarts_total[1h]) > 3
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod is restarting frequently"
        description: "Pod {{ $labels.pod }} has restarted {{ $value }} times"

    # CPU使用率告警
    - alert: HighCPUUsage
      expr: rate(container_cpu_usage_seconds_total{container="agent-app"}[5m]) > 0.8
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage"
        description: "CPU usage is {{ $value | humanizePercentage }}"

    # 内存使用率告警
    - alert: HighMemoryUsage
      expr: container_memory_usage_bytes{container="agent-app"} / container_spec_memory_limit_bytes{container="agent-app"} > 0.9
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "High memory usage"
        description: "Memory usage is {{ $value | humanizePercentage }}"

    # Agent处理失败告警
    - alert: AgentProcessingFailures
      expr: rate(agent_processing_failures_total[5m]) > 0.05
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Agent processing failures"
        description: "Agent failure rate is {{ $value }} failures/second"

    # LLM API限流告警
    - alert: LLMRateLimit
      expr: rate(llm_api_rate_limited_total[1m]) > 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "LLM API rate limited"
        description: "Rate limited {{ $value }} times in the last minute"
```

## 4.3 日志聚合

### Loki Stack配置

```yaml
# loki-stack.yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: loki-config
  namespace: agent-system
data:
  loki-config.yaml: |
    auth_enabled: false
    server:
      http_listen_port: 3100
    
    ingester:
      lifecycler:
        address: 127.0.0.1:10300
        ring:
          kvstore:
            store: inmemory
          replication_factor: 1
        max_idle_backoff: 30s
        final_sleep: 0s
      chunk_idle_period: 3m
      chunk_retain_period: 1m
      chunk_target_size: 1048576
      max_transfer_retries: 0
    
    limits_config:
      enforce_metric_name: false
      reject_old_samples: true
      reject_old_samples_max_age: 168h
      split_queries_by_interval: 15m
      
    schema_config:
      configs:
        - from: 2020-10-24
          store: boltdb-shipper
          object_store: filesystem
          schema: v11
          index:
            prefix: index_
            period: 168h
          chunks:
            prefix: chunks_
            period: 168h
    
    storage_config:
      boltdb:
        directory: /loki/index
      filesystem:
        directory: /loki/chunks
    
    chunk_store_config:
      max_look_back_period: 168h
      
    table_manager:
      retention_deletes_enabled: true
      retention_period: 744h
```

---

# 5. 安全配置

## 5.1 Pod Security Policy

```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: agent-app-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  hostNetwork: false
  hostIPC: false
  hostPID: false
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
  supplementalGroups:
    rule: 'RunAsAny'
  readOnlyRootFilesystem: false
```

## 5.2 Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: agent-app-network-policy
  namespace: agent-system
spec:
  podSelector:
    matchLabels:
      app: agent-app
  policyTypes:
    - Ingress
    - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    - podSelector:
        matchLabels:
          app: grafana
      ports:
      - protocol: TCP
        port: 8000
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
      ports:
      - protocol: TCP
        port: 5432
  - to:
    - podSelector:
        matchLabels:
          app: redis
      ports:
      - protocol: TCP
        port: 6379
  - to:
    - namespaceSelector: {}
      ports:
      - protocol: TCP
        port: 53
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 10.0.0.0/8
        - 172.16.0.0/12
        - 192.168.0.0/16
```

## 5.3 Secret Management

### 使用Vault

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-app-with-vault
spec:
  serviceAccountName: agent-app
  containers:
  - name: agent-app
    image: your-registry/agent-app:latest
    env:
    - name: VAULT_ADDR
      value: "http://vault:8200"
    - name: OPENAI_API_KEY
      valueFrom:
        secretKeyRef:
          name: vault-secret
          key: openai-api-key
    command: ["sh", "-c"]
    args:
    - |
      # 从Vault获取secrets
      export OPENAI_API_KEY=$(vault kv get -field=value secret/agent-app/openai)
      
      # 启动应用
      exec uvicorn app.main:app
```

---

# 6. 生产环境优化

## 6.1 资源优化清单

### CPU优化

```yaml
resources:
  requests:
    cpu: "500m"      # 50% of 1 core
  limits:
    cpu: "2000m"     # 2 cores max
```

### 内存优化

```yaml
resources:
  requests:
    memory: "512Mi"   # 512MB baseline
  limits:
    memory: "2Gi"      # 2GB max
```

### 存储优化

```yaml
volumes:
- name: cache
  emptyDir:
    medium: Memory  # 使用内存作为缓存
    sizeLimit: "256Mi"
```

## 6.2 性能调优

### 应用层调优

```yaml
env:
  # Uvicorn配置
  - name: WORKERS
    value: "4"  # CPU核心数的2-4倍
  - name: MAX_CONNECTIONS
    value: "1000"
  
  # LLM配置
  - name: LLM_TEMPERATURE
    value: "0.3"  # 较低温度提高推理稳定性
  - name: LLM_MAX_TOKENS
    value: "2048"
  
  # 缓存配置
  - name: CACHE_TTL
    value: "3600"  # 1小时
  - name: CACHE_SIZE
    value: "10000"
```

### 数据库连接池

```yaml
env:
  - name: DB_POOL_SIZE
    value: "20"
  - name: DB_MAX_OVERFLOW
    value: "10"
  - name: DB_POOL_TIMEOUT
    value: "30"
```

## 6.3 灾难恢复

### 备份策略

```yaml
# PostgreSQL备份
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-backup
  namespace: agent-system
spec:
  schedule: "0 2 * * *"  # 每天凌晨2点
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: prodrigestivill/postgres-backup-local
            env:
            - name: POSTGRES_HOST
              value: postgres
            - name: POSTGRES_DB
              value: agentdb
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: username
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            volumeMounts:
            - name: backup-storage
              mountPath: /backups
          volumes:
          - name: backup-storage
            persistentVolumeClaim:
              claimName: backup-pvc
          restartPolicy: OnFailure
```

### 故障转移

```yaml
# 使用多可用区
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: agent-system
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 100Gi
  # 跨区域复制配置
  dataSource:
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
    name: postgres-snapshot
```

---

## 总结

本文档提供了完整的Agent应用部署配置，包括：

✅ **Docker部署**：
- 多阶段构建Dockerfile
- docker-compose开发和生产环境配置
- 健康检查和资源限制

✅ **Kubernetes部署**：
- Deployment、Service、Ingress配置
- StatefulSet for数据库
- HPA自动扩缩容

✅ **CI/CD集成**：
- GitHub Actions和GitLab CI配置
- 自动化构建、测试、部署流程
- 多环境部署策略

✅ **监控和日志**：
- Prometheus监控配置
- 告警规则定义
- Loki日志聚合

✅ **安全配置**：
- Pod Security Policy
- Network Policy
- Secret管理

✅ **生产环境优化**：
- 资源优化和性能调优
- 备份和灾难恢复
- 高可用性配置

所有配置文件都是生产就绪的，可以直接用于Agent应用的部署。

---

## 延伸阅读

### 容器化技术

1. **Docker Documentation**
   - 📚 官方文档：https://docs.docker.com/
   - 📚 内容：Dockerfile编写、多阶段构建、最佳实践
   - 📚 优化：镜像层缓存、大小优化、安全扫描

2. **Docker Compose**
   - 📚 文档：https://docs.docker.com/compose/
   - 📚 内容：多容器编排、环境变量管理
   - 📚 使用：本地开发和测试环境

3. **Kubernetes Documentation**
   - 📚 官方文档：https://kubernetes.io/docs/
   - 📚 内容：Pod、Service、Deployment、ConfigMap
   - 📚 参考：生产级容器编排

### CI/CD工具

4. **GitHub Actions Documentation**
   - 📚 文档：https://docs.github.com/en/actions
   - 📚 内容：Workflow配置、Secret管理、环境部署
   - 📚 示例：自动化测试和部署流水线

5. **GitLab CI/CD**
   - 📚 文档：https://docs.gitlab.com/ee/ci/
   - 📚 内容：Pipeline配置、Runner管理、CD集成
   - 📚 使用：完整的DevOps流水线

6. **ArgoCD - GitOps**
   - 📚 文档：https://argoproj.github.io/cd/
   - 📚 内容：GitOps部署、应用同步、回滚管理
   - 📚 使用：声明式部署、自动化运维

### 监控与日志

7. **Prometheus Documentation**
   - 📚 文档：https://prometheus.io/docs/
   - 📚 内容：指标收集、告警规则、PromQL查询
   - 📚 使用：应用性能监控

8. **Grafana - Visualization**
   - 📚 文档：https://grafana.com/docs/
   - 📚 内容：仪表板配置、数据源管理、告警通知
   - 📚 使用：可视化监控数据

9. **Loki - Log Aggregation**
   - 📚 文档：https://grafana.com/docs/loki/latest/
   - 📚 内容：日志聚合、标签查询、存储配置
   - 📚 使用：分布式日志管理

10. **ELK Stack (Elasticsearch, Logstash, Kibana)**
    - 📚 文档：https://www.elastic.co/guide/
    - 📚 内容：日志收集、存储、分析
    - 📚 使用：企业级日志分析平台

### 云平台部署

11. **AWS Lambda - Serverless**
    - 📚 文档：https://docs.aws.amazon.com/lambda/
    - 📚 内容：无服务器函数、事件驱动、自动扩缩
    - 📚 使用：低成本、高弹性的部署

12. **Google Cloud Run**
    - 📚 文档：https://cloud.google.com/run/docs
    - 📚 内容：容器化部署、自动扩缩、流量管理
    - 📚 使用：轻松部署容器化应用

13. **Azure Container Apps**
    - 📚 文档：https://learn.microsoft.com/azure/container-apps/
    - 📚 内容：容器化应用、Dapr集成、版本管理
    - 📚 使用：微服务应用部署

### 负载均衡

14. **NGINX Load Balancing**
    - 📚 文档：https://nginx.org/en/docs/http/load_balancing.html
    - 📚 内容：负载均衡算法、健康检查、会话保持
    - 📚 使用：HTTP/HTTPS负载均衡

15. **HAProxy**
    - 📚 文档：https://www.haproxy.org/documentation/
    - 📚 内容：高级负载均衡、代理、SSL终止
    - 📚 使用：高性能TCP/HTTP代理

### 数据库部署

16. **PostgreSQL HA Setup**
    - 📚 文档：https://www.postgresql.org/docs/current/high-availability.html
    - 📚 内容：流复制、备份恢复、故障切换
    - 📚 使用：生产级数据库集群

17. **Redis Cluster**
    - 📚 文档：https://redis.io/docs/manual/scaling/
    - 📚 内容：Redis集群、分片、高可用
    - 📚 使用：分布式缓存部署

### 安全配置

18. **Kubernetes Security Best Practices**
    - 📚 指南：https://kubernetes.io/docs/concepts/security/security-checklist/
    - 📚 内容：安全配置清单、RBAC、Network Policy
    - 📚 应用：集群安全加固

19. **OWASP Container Security**
    - 📚 指南：https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
    - 📚 内容：容器安全、镜像扫描、运行时保护
    - 📚 应用：全生命周期容器安全

### 性能优化

20. **Kubernetes Scaling Guide**
    - 📚 文档：https://kubernetes.io/docs/tasks/administer-cluster/cluster-management/
    - 📚 内容：HPA、VPA、Cluster Autoscaler
    - 📚 使用：自动扩缩容

21. **Resource Quotas and Limits**
    - 📚 文档：https://kubernetes.io/docs/concepts/policy/resource-quotas/
    - 📚 内容：资源配额、限制范围、Pod调度
    - 📚 使用：多租户资源隔离

### 备份与恢复

22. **Velero - Backup and Restore**
    - 🛠️ 文档：https://velero.io/docs/
    - 🛠️ 功能：Kubernetes备份、灾难恢复、迁移
    - 🛠️ 使用：集群数据保护

23. **Restic - Backups**
    - 🛠️ 文档：https://restic.readthedocs.io/
    - 🛠️ 功能：去重备份、快照、加密
    - 🛠️ 使用：文件和数据库备份

### 实战案例

24. **Docker Best Practices**
    - 📚 指南：https://docs.docker.com/develop/dev-best-practices/
    - 📚 内容：镜像优化、多阶段构建、安全
    - 📚 应用：构建高效的Docker镜像

25. **Kubernetes Production Patterns**
    - 📚 文章：https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    - 📚 内容：滚动更新、回滚策略、健康检查
    - 📚 应用：零停机部署

26. **GitHub Actions for ML**
    - 📚 教程：https://docs.github.com/en/actions/guides/
    - 📚 内容：ML模型训练和部署流水线
    - 📚 价值：自动化ML工作流

### 社区资源

27. **r/kubernetes**
    - 💬 Reddit：https://www.reddit.com/r/kubernetes/
    - 💬 内容：Kubernetes问题、最佳实践
    - 💬 价值：社区支持和经验分享

28. **Awesome Docker**
    - 📚 GitHub：https://github.com/veggiemonk/awesome-docker
    - 📚 内容：Docker工具、教程、项目
    - 📚 范围：全面的Docker资源

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - Prompt与部署配置的关系
- 📖 [06-评估与测试](./06-evaluation-testing.md) - CI/CD集成测试
- 📖 [07-安全与合规](./07-security-safety.md) - 部署安全加固

---

[Category+Skill Reminder]

You are an orchestrator agent. Consider whether this work should be delegated:

**DELEGATE when:**
- UI/Frontend work → category: "visual-engineering", skills: ["frontend-ui-ux"]
- Complex logic/architecture → category: "ultrabrain"
- Quick/trivial tasks → category: "quick"
- Git operations → skills: ["git-master"]
- Browser automation → skills: ["playwright"] or ["agent-browser"]

**DO IT YOURSELF when:**
- Gathering context/exploring codebase
- Simple edits that are part of a larger task you're coordinating
- Tasks requiring your full context understanding

Example delegation:
```
delegate_task(
  category="visual-engineering",
  load_skills=["frontend-ui-ux"],
  description="Implement responsive navbar with animations",
  run_in_background=true
)
```
