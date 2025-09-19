# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个Sing-box多协议代理工具项目，支持多种代理协议（VLESS-reality、VMess-ws-tls、Hysteria2、Tuic）并集成哪吒探针功能。项目提供多种部署环境（VPS、Serv00、游戏机hosting）的安装脚本和运行程序。

## 核心架构

### 多环境支持
项目采用多语言环境支持的架构设计，每个环境都有独立的HTTP服务器和代理启动机制：

- **Go环境** (`go/`): 使用标准库HTTP服务器，监听端口3000
- **Node.js环境** (`nodejs/`): 使用内置http模块，支持环境变量PORT配置
- **Python环境** (`python/`): 使用SimpleHTTPRequestHandler，多线程架构
- **PHP环境** (`php/`): 原生PHP处理，支持多种命令执行方式
- **Java环境** (`java/`): 预编译JAR包

### 统一的服务架构模式
所有环境遵循相同的服务模式：

1. **HTTP服务器**：提供web接口和订阅服务
   - 根路径 `/`: 返回Hello World状态
   - 订阅路径 `/sub`: 提供代理节点配置订阅
   - 管理路径：如 `/start`, `/restart`, `/status`等（PHP独有）

2. **脚本执行层**：通过`start.sh`启动底层sing-box服务
   - 自动赋予执行权限
   - 后台运行代理服务
   - 生成配置文件和订阅内容

3. **配置文件结构**：
   - 代理配置存储在临时目录（`.npm/`, `.tmp/`, `temp/`）
   - 订阅文件统一为`sub.txt`格式

## 常用命令

### 开发和测试

**启动不同环境的服务：**
```bash
# Go环境
cd go && go run main.go

# Node.js环境
cd nodejs && npm start
# 或指定端口
cd nodejs && PORT=8080 node index.js

# Python环境
cd python && python app.py

# PHP环境（需要web服务器）
cd php && php -S localhost:3000 index.php
```

**构建Go程序：**
```bash
cd go && go build -o sing-box-server main.go
```

**检查各环境依赖：**
```bash
# Go
cd go && go mod tidy

# Node.js
cd nodejs && npm install

# Python (无额外依赖，使用标准库)
# PHP (无额外依赖)
```

### 部署脚本使用

**VPS一键安装：**
```bash
# 基础安装
bash <(curl -Ls https://raw.githubusercontent.com/eooce/sing-box/main/sing-box.sh)

# 带参数安装
PORT=12345 CFIP=www.visa.com.tw CFPORT=443 bash <(curl -Ls https://raw.githubusercontent.com/eooce/sing-box/main/sing-box.sh)
```

**Serv00/CT8环境：**
```bash
# 交互式安装
bash <(curl -Ls https://raw.githubusercontent.com/eooce/sing-box/main/sb_serv00.sh)

# 非交互安装
bash <(curl -Ls https://raw.githubusercontent.com/eooce/sing-box/main/sb4.sh)
```

## 环境变量配置

### 通用变量
- `PORT`: HTTP服务端口（默认3000）
- `UUID`: 代理节点UUID
- `CFIP`: 优选IP或域名（默认skk.moe）
- `CFPORT`: 优选端口（默认8443）

### 哪吒探针变量
- `NEZHA_SERVER`: 哪吒服务端地址
- `NEZHA_PORT`: 哪吒端口（v0版本）
- `NEZHA_KEY`: 哪吒客户端密钥

### Argo隧道变量
- `ARGO_DOMAIN`: 固定隧道域名
- `ARGO_AUTH`: 隧道认证信息（token或json）
- `ARGO_PORT`: 隧道端口（默认8001）

### 多协议端口变量（游戏机hosting）
- `HY2_PORT`: Hysteria2端口
- `REALITY_PORT`: VLESS-reality端口
- `TUIC_PORT`: Tuic5端口

## 文件结构说明

### 各环境目录结构
- `go/`: Go语言实现，包含main.go和go.mod
- `nodejs/`: Node.js实现，包含index.js和package.json
- `python/`: Python实现，单文件app.py
- `php/`: PHP实现，包含index.php和check.php
- `java/`: Java预编译版本

### 脚本文件
- `sing-box.sh`: VPS一键安装脚本
- `sb_serv00.sh`: Serv00交互式安装
- `sb4.sh`: Serv00非交互安装
- `sb_00.sh`: 三协议版本脚本

## 测试和验证

**验证服务状态：**
```bash
# 检查HTTP服务
curl http://localhost:3000/

# 检查订阅服务
curl http://localhost:3000/sub

# PHP环境额外检查
curl http://localhost:3000/status
curl http://localhost:3000/check
```

**端口测试：**
```bash
# 检查端口占用
netstat -tlnp | grep :3000

# 测试端口连通性
telnet localhost 3000
```

## 注意事项

1. **安全性**：所有环境都会执行shell脚本，在生产环境使用时需要验证脚本内容的安全性

2. **端口管理**：确保所选端口范围内连续4个端口可用（主端口+后续3个）

3. **权限要求**：脚本需要执行权限，各环境会自动处理chmod操作

4. **跨平台兼容**：shell脚本主要针对Linux环境，Windows下需要WSL或Git Bash

5. **依赖关系**：各环境运行时会依赖对应的运行时环境（Go、Node.js、Python、PHP）