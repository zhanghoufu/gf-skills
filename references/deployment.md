# GoFrame 项目部署指南

GoFrame 应用的部署方式包括：独立部署、代理部署、容器部署。

---

## 一、独立部署 (Standalone)

### 1. nohup (简单快速)
```bash
# 后台运行，输出到 nohup.out
nohup ./gf-app &

# 指定输出文件
nohup ./gf-app > app.log 2>&1 &

# 查看进程
ps aux | grep gf-app

# 停止进程
kill -9 <PID>
```

### 2. tmux (终端复用)
```bash
# 安装
sudo apt-get install tmux

# 创建新会话
tmux new -s gf-app

# 在会话中运行
./gf-app

# 分离会话 (程序继续运行)
# 按 Ctrl+B 然后按 D

# 重新连接会话
tmux attach -t gf-app

# 列出所有会话
tmux ls

# 关闭会话
tmux kill-session -t gf-app
```

### 3. supervisor (进程守护，推荐)
```bash
# 安装
sudo apt-get install supervisor

# 创建配置文件
sudo vim /etc/supervisor/conf.d/gf-app.conf
```

配置文件内容:
```ini
[program:gf-app]
user = root
directory = /var/www
command = /var/www/main
stdout_logfile = /var/log/gf-app-stdout.log
stderr_logfile = /var/log/gf-app-stderr.log
autostart = true
autorestart = true
```

操作命令:
```bash
# 启动 supervisor
sudo service supervisor start

# 进入管理终端
sudo supervisorctl

# 在终端中
reload              # 重载配置
start gf-app        # 启动
stop gf-app         # 停止
restart gf-app      # 重启
status              # 查看状态
```

> ⚠️ **注意**: `directory` 必须配置在 `command` 之前，`command` 使用绝对路径

### 4. systemctl (系统服务，推荐)
```bash
# 创建服务文件
sudo vim /etc/systemd/system/gf-app.service
```

服务文件内容:
```ini
[Unit]
Description=GF Application
After=mysql.service

[Service]
Type=simple
WorkingDirectory=/data/server/gf-app
ExecStart=/data/server/gf-app/main
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

操作命令:
```bash
# 重载配置
sudo systemctl daemon-reload

# 启动/停止/重启
sudo systemctl start gf-app
sudo systemctl stop gf-app
sudo systemctl restart gf-app

# 查看状态
sudo systemctl status gf-app

# 开机自启
sudo systemctl enable gf-app

# 取消开机自启
sudo systemctl disable gf-app

# 查看日志
journalctl -u gf-app -f
```

### 5. screen
```bash
# 安装
sudo apt install screen   # Debian/Ubuntu
sudo yum install screen   # CentOS

# 创建会话并运行
screen -S gf-app
./gf-app

# 分离会话
# 按 Ctrl+A 然后按 D

# 列出会话
screen -ls

# 重连会话
screen -r gf-app
screen -Dr gf-app  # 强制重连

# 结束会话
screen -X -S gf-app quit
```

### 6. Windows - NSSM
```powershell
# 下载 NSSM: https://nssm.cc/download

# 安装服务
nssm install gf-app C:\path\to\main.exe

# 启动服务
nssm start gf-app

# 停止服务
nssm stop gf-app

# 删除服务
nssm remove gf-app
```

---

## 二、代理部署 (Nginx)

### 基础配置
```nginx
server {
    listen 80;
    server_name example.com;

    access_log /var/log/gf-app-access.log;
    error_log /var/log/gf-app-error.log;

    location / {
        proxy_pass http://127.0.0.1:8199;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 静态文件分离 (按后缀)
```nginx
server {
    listen 80;
    server_name example.com;

    # 静态文件由 Nginx 处理
    location ~ .*\.(gif|jpg|jpeg|png|js|css|eot|ttf|woff|svg|otf)$ {
        access_log off;
        expires 1d;
        root /var/www/gf-app/public;
        try_files $uri @backend;
    }

    # 其他请求转发给 Go 应用
    location / {
        try_files $uri @backend;
    }

    location @backend {
        proxy_pass http://127.0.0.1:8199;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 静态文件分离 (按目录)
```nginx
server {
    listen 80;
    server_name example.com;

    # /static/ 目录由 Nginx 处理
    location /static/ {
        alias /var/www/gf-app/public/;
        expires 1d;
    }

    # 其他请求转发给 Go 应用
    location / {
        proxy_pass http://127.0.0.1:8199;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### HTTPS 配置
```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:8199;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# HTTP 重定向到 HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

---

## 三、容器部署 (Docker)

### 1. 交叉编译
```bash
# Linux amd64
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o main main.go

# Linux arm64
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o main main.go

# 使用 gf-cli
gf build main.go -s linux -a amd64
```

### 2. Dockerfile
```dockerfile
FROM alpine:3.18

LABEL maintainer="your@email.com"

# 设置时区
RUN apk add --no-cache tzdata \
    && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && echo "Asia/Shanghai" > /etc/timezone

# 工作目录
WORKDIR /app

# 复制可执行文件
COPY main .
RUN chmod +x main

# 复制配置和资源
COPY config config/
COPY resource resource/

# 暴露端口
EXPOSE 8199

# 启动命令
CMD ["./main"]
```

### 3. 多阶段构建 (推荐)
```dockerfile
# 构建阶段
FROM golang:1.21-alpine AS builder

WORKDIR /build

# 依赖缓存
COPY go.mod go.sum ./
RUN go mod download

# 复制源码并编译
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o main .

# 运行阶段
FROM alpine:3.18

RUN apk add --no-cache tzdata ca-certificates \
    && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

WORKDIR /app

COPY --from=builder /build/main .
COPY --from=builder /build/config config/
COPY --from=builder /build/resource resource/

EXPOSE 8199

CMD ["./main"]
```

### 4. 构建和运行
```bash
# 构建镜像
docker build -t gf-app:latest .

# 运行容器
docker run -d \
    --name gf-app \
    -p 8199:8199 \
    -v /data/config:/app/config \
    -v /data/logs:/app/logs \
    gf-app:latest

# 查看日志
docker logs -f gf-app

# 进入容器
docker exec -it gf-app sh
```

### 5. Docker Compose
```yaml
version: '3.8'

services:
  app:
    build: .
    container_name: gf-app
    restart: always
    ports:
      - "8199:8199"
    volumes:
      - ./config:/app/config
      - ./logs:/app/logs
    environment:
      - GF_GCFG_FILE=config.prod.yaml
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    container_name: gf-mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: gf_app
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

  redis:
    image: redis:7-alpine
    container_name: gf-redis
    restart: always
    ports:
      - "6379:6379"

volumes:
  mysql_data:
```

```bash
# 启动所有服务
docker-compose up -d

# 查看状态
docker-compose ps

# 停止所有服务
docker-compose down
```

---

## 四、生产环境最佳实践

### 1. 构建优化
```bash
# 使用 gf build (推荐)
gf build -n gf-app -a amd64 -s linux

# 或者手动优化
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -o main main.go

# -s: 去掉符号表
# -w: 去掉调试信息
# 可减少约 30% 体积
```

### 2. 配置管理
```bash
# 通过环境变量指定配置
export GF_GCFG_FILE=config.prod.yaml
./main

# 或通过命令行参数
./main --gf.gcfg.file=config.prod.yaml
```

### 3. 日志管理
```yaml
# config.yaml
logger:
  path: "/var/log/gf-app"
  file: "{Y-m-d}.log"
  level: "info"
  stdout: false
```

### 4. 健康检查
```go
// 添加健康检查端点
s.BindHandler("/health", func(r *ghttp.Request) {
    r.Response.Write("ok")
})
```

```nginx
# Nginx 健康检查
location /health {
    proxy_pass http://127.0.0.1:8199/health;
    access_log off;
}
```

### 5. 优雅关闭
```go
// GoFrame 默认支持优雅关闭
// 收到 SIGTERM 信号后会等待请求处理完成
```

```bash
# 优雅停止
kill -SIGTERM <PID>
```
