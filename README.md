# HTTP/3 与 QUIC 协议教程

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> 全面深入的 HTTP/3 和 QUIC 协议教程，涵盖原理、部署、配置、性能调优及常见问题。
>
> A comprehensive in-depth tutorial on HTTP/3 and QUIC protocols, covering principles, deployment, configuration, performance tuning, and FAQs.

---

## 📑 目录 / Table of Contents

- [1. 概述 / Overview](#1-概述--overview)
- [2. 原理讲解 / How It Works](#2-原理讲解--how-it-works)
  - [2.1 QUIC 协议基础](#21-quic-协议基础)
  - [2.2 HTTP/3 协议基础](#22-http3-协议基础)
  - [2.3 HTTP/1.1 vs HTTP/2 vs HTTP/3](#23-http11-vs-http2-vs-http3)
  - [2.4 QUIC 传输特性](#24-quic-传输特性)
- [3. 环境准备 / Prerequisites](#3-环境准备--prerequisites)
- [4. 使用 Nginx 部署 HTTP/3 + QUIC](#4-使用-nginx-部署-http3--quic)
  - [4.1 从源码编译 Nginx (QUIC 支持)](#41-从源码编译-nginx-quic-支持)
  - [4.2 配置 Nginx HTTP/3](#42-配置-nginx-http3)
  - [4.3 验证部署](#43-验证部署)
- [5. Docker 部署 HTTP/3 + QUIC](#5-docker-部署-http3--quic)
  - [5.1 使用官方 Nginx Docker 镜像](#51-使用官方-nginx-docker-镜像)
  - [5.2 自定义 Dockerfile](#52-自定义-dockerfile)
  - [5.3 Docker Compose 部署](#53-docker-compose-部署)
- [6. 使用 Caddy 部署 HTTP/3](#6-使用-caddy-部署-http3)
  - [6.1 Caddy 安装](#61-caddy-安装)
  - [6.2 Caddy 配置](#62-caddy-配置)
- [7. 使用 H2O 部署 HTTP/3](#7-使用-h2o-部署-http3)
- [8. 客户端配置 / Client Configuration](#8-客户端配置--client-configuration)
  - [8.1 浏览器支持](#81-浏览器支持)
  - [8.2 curl 命令行测试](#82-curl-命令行测试)
  - [8.3 编程访问](#83-编程访问)
- [9. 性能调优 / Performance Tuning](#9-性能调优--performance-tuning)
- [10. 常用命令 / Common Commands](#10-常用命令--common-commands)
- [11. 常见问题 / FAQ](#11-常见问题--faq)
- [12. 参考资源 / References](#12-参考资源--references)

---

## 1. 概述 / Overview

### 中文

**HTTP/3** 是 HTTP 协议的第三个主要版本，由 IETF 在 RFC 9114 中标准化。与之前的版本不同，HTTP/3 完全基于 **QUIC** 协议（RFC 9000）而非 TCP 传输。

**QUIC**（Quick UDP Internet Connections）是由 Google 开发的传输层协议，使用 UDP 作为底层传输，解决了 TCP 的多个固有问题：

- **减少连接建立延迟**：0-RTT 或 1-RTT 握手
- **多路复用无队头阻塞**：单个连接中的多个流互不阻塞
- **连接迁移**：即使 IP 地址变化，连接依然保持
- **内置加密**：TLS 1.3 集成到协议中

### English

**HTTP/3** is the third major version of the HTTP protocol, standardized by the IETF in RFC 9114. Unlike previous versions, HTTP/3 is built entirely on the **QUIC** protocol (RFC 9000) rather than TCP transport.

**QUIC** (Quick UDP Internet Connections) is a transport layer protocol developed by Google, using UDP as its underlying transport, addressing several inherent issues in TCP:

- **Reduced connection establishment latency**: 0-RTT or 1-RTT handshake
- **Multiplexing without head-of-line blocking**: Multiple streams on a single connection don't block each other
- **Connection migration**: Connections survive IP address changes
- **Built-in encryption**: TLS 1.3 integrated into the protocol

---

## 2. 原理讲解 / How It Works

### 2.1 QUIC 协议基础

#### 中文

QUIC 是一种运行在 UDP 之上的传输协议。其核心设计理念是：

**协议栈对比**：
| 传统 TCP+TLS+HTTP/2 | QUIC+HTTP/3 |
|---------------------|-------------|
| TCP (传输层) | UDP (传输层) |
| TLS 1.3 (安全层) | QUIC (传输+安全合一) |
| HTTP/2 (应用层) | HTTP/3 (应用层) |
| 需要 2-3 个 RTT 完成握手 | 通常仅需 1 个 RTT |
| 无连接迁移 | 原生支持连接迁移 |

**QUIC 连接建立过程**：

```
客户端                         服务器
  |                             |
  |--- Initial Packet -------->|  1-RTT: 客户端发送初始包
  |<--- Handshake Packet ------|  包含 TLS 1.3 密钥交换
  |--- 1-RTT Packet -------->|  应用数据可随握手一起发送
  |<--- 1-RTT Packet ---------|
  |                             |
  |--- 0-RTT Packet -------->|  后续连接：0-RTT 直接发送数据
  |                             |
```

#### English

QUIC is a transport protocol running over UDP. Its core design principles:

**Protocol Stack Comparison**:
| Traditional TCP+TLS+HTTP/2 | QUIC+HTTP/3 |
|---------------------------|-------------|
| TCP (Transport Layer) | UDP (Transport Layer) |
| TLS 1.3 (Security Layer) | QUIC (Transport + Security merged) |
| HTTP/2 (Application Layer) | HTTP/3 (Application Layer) |
| 2-3 RTTs for handshake | Typically 1 RTT |
| No connection migration | Native connection migration |

**QUIC Connection Establishment**:

```
Client                         Server
  |                              |
  |--- Initial Packet -------->|  1-RTT: Client sends initial packet
  |<--- Handshake Packet ------|  Contains TLS 1.3 key exchange
  |--- 1-RTT Packet -------->|  App data can piggyback on handshake
  |<--- 1-RTT Packet ---------|
  |                              |
  |--- 0-RTT Packet -------->|  Subsequent: 0-RTT direct data
  |                              |
```

### 2.2 HTTP/3 协议基础

#### 中文

HTTP/3 是 QUIC 协议上的 HTTP 语义层。与 HTTP/2 类似，它使用帧（Frame）和流（Stream）的概念，但底层从 TCP 换成了 QUIC。

**HTTP/3 的关键组件**：
| 组件 | 说明 |
|------|------|
| QPACK | 头部压缩，类似 HTTP/2 的 HPACK，但适配 QUIC 流模型 |
| Stream | QUIC 原生流，用于并发请求/响应 |
| Frame | HTTP/3 帧类型包括: DATA, HEADERS, SETTINGS, GOAWAY 等 |
| Server Push | 服务端推送（HTTP/2 中引入） |
| WebTransport | 基于 QUIC 的 WebSocket 替代方案 |

**HTTP/3 帧类型**：
| 帧类型 | ID | 用途 |
|--------|-----|------|
| DATA | 0x00 | 传输数据负载 |
| HEADERS | 0x01 | 传输 HTTP 头部 |
| SETTINGS | 0x04 | 传输连接级参数 |
| GOAWAY | 0x07 | 优雅关闭连接 |
| MAX_PUSH_ID | 0x0D | 控制服务端推送 |

#### English

HTTP/3 implements HTTP semantics on top of QUIC. Similar to HTTP/2, it uses frames and streams, but the underlying transport has changed from TCP to QUIC.

**HTTP/3 Key Components**:
| Component | Description |
|-----------|-------------|
| QPACK | Header compression, similar to HPACK in HTTP/2, adapted for QUIC stream model |
| Stream | Native QUIC streams for concurrent requests/responses |
| Frame | HTTP/3 frame types: DATA, HEADERS, SETTINGS, GOAWAY, etc. |
| Server Push | Server-initiated push (introduced in HTTP/2) |
| WebTransport | QUIC-based WebSocket alternative |

### 2.3 HTTP/1.1 vs HTTP/2 vs HTTP/3

| 特性 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|------|----------|--------|--------|
| 传输层 | TCP | TCP | QUIC (UDP) |
| 加密 | 可选 (HTTPS) | 实际强制 (h2) | 强制 |
| 多路复用 | 否 (需多个连接) | 是 (TCP 流) | 是 (QUIC 流) |
| 队头阻塞 | TCP + HOL | TCP HOL | 无 |
| 头部压缩 | 否 | HPACK | QPACK |
| 连接迁移 | 否 | 否 | 是 |
| 0-RTT | 否 | 否 | 是 |
| 服务端推送 | 否 | 是 | 是 |
| RFC | 7230-7235 | 7540, 7541 | 9114 |
| 标准化时间 | 1997 | 2015 | 2022 |

### 2.4 QUIC 传输特性

#### 中文

QUIC 引入的创新传输特性：

1. **流 (Streams)**
   - 轻量级、有序的字节序列
   - 单个连接支持大量并发流（最多 2^62）
   - 流之间完全独立，一个流的丢包不影响其他流

2. **连接迁移 (Connection Migration)**
   - 使用 Connection ID 而非 IP:Port 标识连接
   - 网络切换（如 WiFi → 蜂窝网络）不中断连接
   - 对移动应用尤其重要

3. **0-RTT 握手**
   - 之前连接过的服务器可复用缓存参数
   - 首次连接 1-RTT，后续连接 0-RTT
   - 安全考虑：0-RTT 数据容易受重放攻击

4. **丢包恢复**
   - 更精确的 RTT 测量
   - 单调递增的包号，避免 TCP 的重传歧义
   - 使用更现代的 FEC（前向纠错）可选

#### English

QUIC introduces innovative transport features:

1. **Streams**
   - Lightweight, ordered byte sequences
   - A single connection supports many concurrent streams (up to 2^62)
   - Streams are completely independent; packet loss on one doesn't affect others

2. **Connection Migration**
   - Uses Connection ID instead of IP:Port to identify a connection
   - Network switching (e.g., WiFi → Cellular) doesn't break the connection
   - Especially important for mobile applications

3. **0-RTT Handshake**
   - Previously connected servers can reuse cached parameters
   - 1-RTT for first connection, 0-RTT for subsequent connections
   - Security consideration: 0-RTT data is susceptible to replay attacks

4. **Loss Recovery**
   - More precise RTT measurement
   - Monotonically increasing packet numbers, avoiding TCP's retransmission ambiguity
   - Optional modern FEC (Forward Error Correction)

---

## 3. 环境准备 / Prerequisites

### 中文

| 需求 | 说明 |
|------|------|
| Linux 服务器 | Ubuntu 20.04+ / Debian 11+ / CentOS 8+ |
| 域名 | 需要有效的域名和 TLS 证书 |
| UDP 端口开放 | 443/UDP (QUIC 默认端口) |
| 构建工具 | gcc, make, pkg-config |
| OpenSSL | 1.1.1+ (需支持 TLS 1.3) |
| 内存 | 建议至少 512MB |

### English

| Requirement | Description |
|-------------|-------------|
| Linux Server | Ubuntu 20.04+ / Debian 11+ / CentOS 8+ |
| Domain | Valid domain name with TLS certificate |
| UDP Port Open | 443/UDP (QUIC default port) |
| Build Tools | gcc, make, pkg-config |
| OpenSSL | 1.1.1+ (must support TLS 1.3) |
| RAM | At least 512MB recommended |

---

## 4. 使用 Nginx 部署 HTTP/3 + QUIC

### 4.1 从源码编译 Nginx (QUIC 支持)

#### 中文

Nginx 从 1.25.0 版本开始内置 QUIC+HTTP/3 支持。推荐从源码编译以获得最新功能。

```bash
# 安装构建依赖
sudo apt update
sudo apt install -y build-essential libpcre3-dev zlib1g-dev libssl-dev \
  libgeoip-dev libxslt1-dev libgd-dev

# 下载 Nginx 源码（最新主线版本）
wget https://nginx.org/download/nginx-1.27.0.tar.gz
tar -xzf nginx-1.27.0.tar.gz
cd nginx-1.27.0

# 配置编译选项（启用 HTTP/3）
./configure \
  --prefix=/etc/nginx \
  --sbin-path=/usr/sbin/nginx \
  --conf-path=/etc/nginx/nginx.conf \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-http_v3_module \
  --with-stream \
  --with-stream_ssl_module \
  --with-cc-opt="-I/usr/include" \
  --with-ld-opt="-L/usr/lib"

# 编译并安装
make -j$(nproc)
sudo make install

# 验证安装
nginx -V 2>&1 | grep -o 'http_v3_module'
# 输出应为: http_v3_module
```

#### English

Nginx has built-in QUIC+HTTP/3 support since version 1.25.0. Building from source is recommended for the latest features.

```bash
# Install build dependencies
sudo apt update
sudo apt install -y build-essential libpcre3-dev zlib1g-dev libssl-dev \
  libgeoip-dev libxslt1-dev libgd-dev

# Download Nginx source (latest mainline version)
wget https://nginx.org/download/nginx-1.27.0.tar.gz
tar -xzf nginx-1.27.0.tar.gz
cd nginx-1.27.0

# Configure with HTTP/3 support
./configure \
  --prefix=/etc/nginx \
  --sbin-path=/usr/sbin/nginx \
  --conf-path=/etc/nginx/nginx.conf \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-http_v3_module \
  --with-stream \
  --with-stream_ssl_module \
  --with-cc-opt="-I/usr/include" \
  --with-ld-opt="-L/usr/lib"

# Build and install
make -j$(nproc)
sudo make install

# Verify installation
nginx -V 2>&1 | grep -o 'http_v3_module'
# Output should be: http_v3_module
```

### 4.2 配置 Nginx HTTP/3

创建 `/etc/nginx/conf.d/http3.conf`：

```nginx
server {
    # 同时监听 HTTP/3 (QUIC) 和 HTTP/2/HTTP/1.1
    listen 443 quic reuseport;          # HTTP/3 over QUIC
    listen 443 ssl;                      # HTTP/2 and HTTP/1.1
    http2 on;

    server_name example.com;

    # TLS 证书路径
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # TLS 协议与密码配置
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # 启用 0-RTT
    ssl_early_data on;

    # HTTP/3 Alt-Svc 通告
    add_header Alt-Svc 'h3=":443"; ma=86400';

    # HTTP/3 协议参数
    quic_retry on;
    quic_gso on;
    quic_bpf on;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 4.3 验证部署

```bash
# 检查 Nginx 配置
sudo nginx -t

# 重载 Nginx
sudo nginx -s reload

# 查看监听端口（应包含 UDP 443）
ss -tulpn | grep nginx

# 使用 curl 测试 HTTP/3
curl --http3 -I https://example.com

# 使用浏览器访问
# Chrome: chrome://net-export/ -> 查看 QUIC 会话
# Firefox: 在地址栏输入 about:networking#dns
```

---

## 5. Docker 部署 HTTP/3 + QUIC

### 5.1 使用官方 Nginx Docker 镜像

#### 中文

官方 Nginx Docker 镜像从 1.25.x 开始支持 HTTP/3。但需要一些额外配置。

```bash
# 拉取镜像
docker pull nginx:1.27

# 创建配置文件目录
mkdir -p /docker/nginx/conf.d /docker/nginx/certs /docker/nginx/html

# 运行容器（使用 host 网络模式确保 UDP 正常工作）
docker run -d --name nginx-h3 \
  --network=host \
  -v /docker/nginx/conf.d:/etc/nginx/conf.d:ro \
  -v /docker/nginx/certs:/etc/nginx/certs:ro \
  -v /docker/nginx/html:/usr/share/nginx/html:ro \
  nginx:1.27
```

#### English

The official Nginx Docker image supports HTTP/3 from version 1.25.x onwards, but requires extra configuration.

```bash
# Pull the image
docker pull nginx:1.27

# Create config directories
mkdir -p /docker/nginx/conf.d /docker/nginx/certs /docker/nginx/html

# Run container (use host networking to ensure UDP works correctly)
docker run -d --name nginx-h3 \
  --network=host \
  -v /docker/nginx/conf.d:/etc/nginx/conf.d:ro \
  -v /docker/nginx/certs:/etc/nginx/certs:ro \
  -v /docker/nginx/html:/usr/share/nginx/html:ro \
  nginx:1.27
```

### 5.2 自定义 Dockerfile

```dockerfile
# Dockerfile
FROM nginx:1.27 AS base

# 安装额外工具（可选）
RUN apt-get update && apt-get install -y \
    curl \
    netcat-openbsd \
    && rm -rf /var/lib/apt/lists/*

# 复制配置文件
COPY conf.d/http3.conf /etc/nginx/conf.d/
COPY nginx.conf /etc/nginx/nginx.conf

# 暴露端口
EXPOSE 443/tcp 443/udp 80/tcp

CMD ["nginx", "-g", "daemon off;"]
```

构建和运行：

```bash
docker build -t nginx-h3-custom .
docker run -d --name nginx-h3 \
  --network=host \
  -v $(pwd)/certs:/etc/nginx/certs:ro \
  -v $(pwd)/html:/usr/share/nginx/html:ro \
  nginx-h3-custom
```

### 5.3 Docker Compose 部署

```yaml
# docker-compose.yml
version: '3.8'

services:
  nginx-h3:
    image: nginx:1.27
    container_name: nginx-h3
    network_mode: host
    restart: unless-stopped
    volumes:
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - ./html:/usr/share/nginx/html:ro
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  # (可选) certbot 自动续期
  certbot:
    image: certbot/certbot
    container_name: certbot
    volumes:
      - ./certs:/etc/letsencrypt
      - ./html:/var/www/html
    profiles:
      - certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
```

---

## 6. 使用 Caddy 部署 HTTP/3

### 6.1 Caddy 安装

#### 中文

Caddy 是最简单的 HTTP/3 部署方式 — 它内置 HTTP/3 支持并自动管理 TLS 证书。

```bash
# 方式 1: 官方安装脚本
sudo apt install -y debian-keyring debian-archive-keyring
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

# 方式 2: 直接下载
wget https://github.com/caddyserver/caddy/releases/latest/download/caddy_linux_amd64.tar.gz
tar -xzf caddy_linux_amd64.tar.gz
sudo mv caddy /usr/local/bin/

# 验证
caddy version
```

#### English

Caddy is the easiest way to deploy HTTP/3 — it has built-in HTTP/3 support and automatic TLS certificate management.

```bash
# Method 1: Official installation script
sudo apt install -y debian-keyring debian-archive-keyring
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy

# Method 2: Direct download
wget https://github.com/caddyserver/caddy/releases/latest/download/caddy_linux_amd64.tar.gz
tar -xzf caddy_linux_amd64.tar.gz
sudo mv caddy /usr/local/bin/

# Verify
caddy version
```

### 6.2 Caddy 配置

```caddyfile
# Caddyfile
example.com {
    # 自动启用 HTTP/3 (Caddy 自动处理)
    # 无需额外配置

    root * /var/www/html
    file_server

    # 日志
    log {
        output file /var/log/caddy/access.log
        format json
    }

    # 安全头
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
        X-Content-Type-Options nosniff
        X-Frame-Options DENY
    }
}
```

```bash
# 启动 Caddy
caddy run --config Caddyfile

# 或使用 systemd
sudo systemctl enable caddy
sudo systemctl start caddy
sudo systemctl status caddy
```

---

## 7. 使用 H2O 部署 HTTP/3

#### 中文

H2O 是另一个支持 HTTP/3 的高性能 HTTP 服务器，使用其自研的 QUIC 实现（quicly）。

```bash
# 安装依赖
sudo apt install -y cmake libssl-dev libyaml-dev

# 克隆并编译 H2O
git clone https://github.com/h2o/h2o.git
cd h2o
cmake -DWITH_BUNDLED_SSL=OFF -DWITH_MRUBY=OFF .
make -j$(nproc)
sudo make install
```

配置文件 `/etc/h2o/h2o.conf`：

```yaml
listen:
  port: 443
  ssl:
    certificate-file: /etc/letsencrypt/live/example.com/fullchain.pem
    key-file: /etc/letsencrypt/live/example.com/privkey.pem
  quic:
    port: 443

hosts:
  "example.com":
    listen:
      port: 443
      ssl:
        certificate-file: /etc/letsencrypt/live/example.com/fullchain.pem
        key-file: /etc/letsencrypt/live/example.com/privkey.pem
    paths:
      "/":
        file.dir: /var/www/html

http2-max-concurrent-streams: 100
quic-max-idle-timeout: 30000
```

#### English

H2O is another high-performance HTTP server with HTTP/3 support, using its own QUIC implementation (quicly).

```bash
# Install dependencies
sudo apt install -y cmake libssl-dev libyaml-dev

# Clone and build H2O
git clone https://github.com/h2o/h2o.git
cd h2o
cmake -DWITH_BUNDLED_SSL=OFF -DWITH_MRUBY=OFF .
make -j$(nproc)
sudo make install
```

Configuration file `/etc/h2o/h2o.conf`:

```yaml
listen:
  port: 443
  ssl:
    certificate-file: /etc/letsencrypt/live/example.com/fullchain.pem
    key-file: /etc/letsencrypt/live/example.com/privkey.pem
  quic:
    port: 443

hosts:
  "example.com":
    listen:
      port: 443
      ssl:
        certificate-file: /etc/letsencrypt/live/example.com/fullchain.pem
        key-file: /etc/letsencrypt/live/example.com/privkey.pem
    paths:
      "/":
        file.dir: /var/www/html

http2-max-concurrent-streams: 100
quic-max-idle-timeout: 30000
```

---

## 8. 客户端配置 / Client Configuration

### 8.1 浏览器支持

| 浏览器 | 支持版本 | 启用方式 |
|--------|---------|---------|
| Chrome | 87+ | 默认启用 |
| Firefox | 88+ | 默认启用 |
| Safari | 14+ | 默认启用 |
| Edge | 87+ | 默认启用 |
| Opera | 74+ | 默认启用 |

验证 HTTP/3 连接：

1. **Chrome**: 打开 `chrome://net-export/`，记录日志后查看 QUIC 会话
2. **Firefox**: 地址栏输入 `about:networking#dns`
3. **在线工具**: https://http3check.net/

### 8.2 curl 命令行测试

```bash
# 安装支持 HTTP/3 的 curl
# Ubuntu 22.04+ / Debian 12+
sudo apt install -y curl

# 检查 curl 是否支持 HTTP/3
curl --version | grep -i quic

# 如果未支持，从源码编译
sudo apt install -y build-essential autoconf automake libtool \
  libssl-dev libnghttp2-dev libnghttp3-dev libngtcp2-dev

git clone https://github.com/curl/curl.git
cd curl
autoreconf -fi
./configure --with-ssl --with-nghttp2 --with-nghttp3 --with-ngtcp2
make -j$(nproc)
sudo make install

# 测试 HTTP/3
curl --http3 -I https://example.com
curl --http3 -o /dev/null -w "HTTP/3: %{http_version}\n" https://example.com

# 强制使用 HTTP/1.1 对比
curl --http1.1 -o /dev/null -w "HTTP/1.1: %{http_version} Time: %{time_total}s\n" https://example.com

# 查看 HTTP/3 Alt-Svc 通告
curl -I https://example.com 2>&1 | grep -i alt-svc
```

### 8.3 编程访问

**Python (aioquic)**:

```python
import asyncio
from aioquic.asyncio import connect
from aioquic.asyncio.protocol import QuicConnectionProtocol
from aioquic.h3.connection import H3Connection
from aioquic.h3.events import HeadersReceived

class HttpClient(QuicConnectionProtocol):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._http = H3Connection(self._quic)

    def on_headers_received(self, event: HeadersReceived):
        for header, value in event.headers:
            print(f"{header}: {value}")

    async def get(self, url):
        # 发送 GET 请求到指定 URL
        pass

async def main():
    async with connect(
        "example.com",
        443,
        create_protocol=HttpClient,
        wait_connected=True,
        alpn_protocols=["h3"],
    ) as client:
        await client.get("https://example.com/")

asyncio.run(main())
```

**Node.js**:

```javascript
// Node.js 21+ 支持 HTTP/3
import { createConnection } from 'net';
import { connect } from 'http3';

const client = connect({
  host: 'example.com',
  port: 443,
});

client.on('connect', () => {
  const req = client.request({
    ':method': 'GET',
    ':path': '/',
    ':scheme': 'https',
    ':authority': 'example.com',
  });

  req.on('response', (headers) => {
    console.log('Response headers:', headers);
  });

  req.end();
});
```

---

## 9. 性能调优 / Performance Tuning

### 中文

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| quic_retry | on | 防止恶意握手攻击 |
| quic_gso | on | 通用分段卸载，提升发送性能（需要 Linux 5.4+）|
| quic_bpf | on | BPF 分流，提升多 worker 性能（需要 Linux 5.6+）|
| ssl_early_data | on | 启用 0-RTT，减少延迟 |
| quic_idle_timeout | 30s | 空闲超时 |
| quic_max_streams_bidirectional | 100 | 最大双向流数 |
| quic_stream_buffer_size | 256k | 流缓冲区大小 |

**Nginx 性能优化配置**：

```nginx
# 在 http 块中配置
http {
    # QUIC 性能参数
    quic_retry on;
    quic_gso on;
    quic_bpf on;

    # 0-RTT
    ssl_early_data on;

    # 缓冲区优化
    quic_stream_buffer_size 256k;
    quic_max_streams_bidirectional 100;

    # 通用优化
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;

    # 连接超时
    keepalive_timeout 65;
    keepalive_requests 1000;

    # 启用 gzip 压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
}
```

**系统级优化**：

```bash
# 增加 UDP 缓冲区大小
sysctl -w net.core.rmem_max=26214400
sysctl -w net.core.wmem_max=26214400

# 开启 BBR 拥塞控制
sysctl -w net.ipv4.tcp_congestion_control=bbr

# 持久化
cat >> /etc/sysctl.conf << EOF
net.core.rmem_max=26214400
net.core.wmem_max=26214400
net.ipv4.udp_rmem_min=8192
net.ipv4.udp_wmem_min=8192
EOF
```

#### English

| Parameter | Recommended | Description |
|-----------|-------------|-------------|
| quic_retry | on | Prevents malicious handshake attacks |
| quic_gso | on | Generic segmentation offload, improves send perf (Linux 5.4+) |
| quic_bpf | on | BPF offloading, improves multi-worker perf (Linux 5.6+) |
| ssl_early_data | on | Enable 0-RTT, reduces latency |
| quic_idle_timeout | 30s | Idle timeout |
| quic_max_streams_bidirectional | 100 | Max bidirectional streams |
| quic_stream_buffer_size | 256k | Stream buffer size |

**System-level optimization**:

```bash
# Increase UDP buffer sizes
sysctl -w net.core.rmem_max=26214400
sysctl -w net.core.wmem_max=26214400

# Enable BBR congestion control
sysctl -w net.ipv4.tcp_congestion_control=bbr

# Persist settings
cat >> /etc/sysctl.conf << EOF
net.core.rmem_max=26214400
net.core.wmem_max=26214400
net.ipv4.udp_rmem_min=8192
net.ipv4.udp_wmem_min=8192
EOF
```

---

## 10. 常用命令 / Common Commands

| 命令 | 说明 |
|------|------|
| `nginx -t` | 检查 Nginx 配置语法 |
| `nginx -s reload` | 重载 Nginx 配置 |
| `curl --http3 -I https://example.com` | 使用 HTTP/3 测试 |
| `curl --http3 -w '%{http_version}' https://example.com` | 显示 HTTP 版本 |
| `ss -tulpn \| grep :443` | 查看 443 端口监听 |
| `openssl s_client -connect example.com:443 -alpn h3` | 检查 ALPN h3 支持 |
| `nginx -V 2>&1 \| grep http_v3` | 验证 Nginx HTTP/3 支持 |
| `caddy version` | 查看 Caddy 版本 |
| `docker exec nginx-h3 nginx -t` | Docker 内检查 Nginx 配置 |
| `journalctl -u nginx -f` | 查看 Nginx 日志 |

---

## 11. 常见问题 / FAQ

### Q1: 如何验证 HTTP/3 是否真正在工作？

```bash
# 方法 1: curl
curl --http3 -w "HTTP version: %{http_version}\n" -o /dev/null -s https://example.com

# 方法 2: 浏览器 DevTools -> Network -> Protocol 列显示 h3
# 方法 3: 在线检测 https://http3check.net/
# 方法 4: 查看响应头中的 Alt-Svc
curl -sI https://example.com | grep -i alt-svc
```

### Q2: HTTP/3 连接失败，降级到 HTTP/2 或 HTTP/1.1？

**可能原因**：
1. 防火墙阻止了 UDP 443 端口
2. QUIC 被中间网络设备（如路由器）屏蔽
3. Nginx 配置中 `quic` 监听未正确设置
4. 客户端不支持 HTTP/3

**解决方法**：
- 确保防火墙允许 UDP 443 端口
- 检查 Nginx 配置中的 `listen 443 quic reuseport;`
- 浏览器默认会自动降级 — 这不是错误
- 查看错误日志：`journalctl -u nginx -f | grep -i quic`

### Q3: Nginx 编译时找不到 http_v3_module？

```bash
# 确保使用了正确的 Nginx 版本（1.25+）
nginx -V 2>&1 | head -1

# 确保编译时启用了 http_v3_module
./configure --with-http_v3_module

# 如果使用的是系统包管理器，考虑使用 nginx-quic 包
# Ubuntu PPA:
sudo add-apt-repository ppa:nginx/development
sudo apt install -y nginx
```

### Q4: 0-RTT 会导致安全风险吗？

0-RTT 数据存在重放攻击风险（replay attack）。对于非幂等请求（如 POST 创建资源），建议：
- 在应用层面实现幂等性检查
- 使用 `ssl_early_data off;` 禁用 0-RTT（保守选择）
- 或在服务端使用重放检测机制

### Q5: QUIC 和 HTTP/3 对 SEO 有影响吗？

**正面影响**：
- 更快的第一字节时间（TTFB），提高用户体验
- Google 已将 HTTP/3 作为排名信号
- 更好的移动网络性能（连接迁移）

**注意事项**：
- HTTP/3 是 HTTPS 的增强版，不是替代
- 确保同时启用 HTTP/2 作为降级方案
- Alt-Svc 头部必须正确配置

### Q6: 如何更新 QUIC 参数？

大多数参数在服务端配置，无需客户端修改。但可以调整：
- 初始拥塞窗口（默认 10 个包）
- 最大空闲超时时间
- 流数量限制

### Q7: 遇到 "quic_retry" 相关错误？

```nginx
# 确保配置正确
quic_retry on;

# 如果遇到兼容性问题，可临时关闭
# quic_retry off;
```

### Q8: Docker 中 UDP 端口映射问题？

```yaml
# Docker Compose 中确保正确映射 UDP 端口
ports:
  - "443:443/tcp"
  - "443:443/udp"
# 推荐使用 network_mode: host 直接使用宿主机网络
```

---

## 12. 参考资源 / References

- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://datatracker.ietf.org/doc/html/rfc9000)
- [RFC 9114 — HTTP/3](https://datatracker.ietf.org/doc/html/rfc9114)
- [RFC 9204 — QPACK: Field Compression for HTTP/3](https://datatracker.ietf.org/doc/html/rfc9204)
- [RFC 8999 — Version-Independent Properties of QUIC](https://datatracker.ietf.org/doc/html/rfc8999)
- [Nginx QUIC+HTTP/3 文档](https://nginx.org/en/docs/http/ngx_http_v3_module.html)
- [Caddy HTTP/3 文档](https://caddyserver.com/docs/automatic-https#http3-quic)
- [H2O/quicly](https://github.com/h2o/h2o)
- [aioquic (Python QUIC 实现)](https://github.com/aiortc/aioquic)
- [curl HTTP/3 支持](https://curl.se/docs/http3.html)
- [Chrome QUIC 网络日志](chrome://net-export/)
- [HTTP/3 在线检测工具](https://http3check.net/)
- [HTTP/3 规范翻译与解读 (中文)](https://http3-explained.com/)

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**
```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
