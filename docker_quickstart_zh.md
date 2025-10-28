# copyparty Docker 快速入门部署

## 简介

copyparty 是一个轻量级的文件共享服务器，通过 Docker 部署可以快速实现多平台文件分享。Docker 镜像已预装所有依赖，无需额外配置。

## 一分钟快速开始

首先创建项目目录和配置文件，然后启动 copyparty 服务：

```bash
# 创建项目目录
mkdir -p copyparty-data/cfgdir copyparty-data/files
cd copyparty-data

# 创建最小配置文件
cat > cfgdir/copyparty.conf << 'EOF'
[/]
  /w
  accs:
    rw: *
EOF

# 运行 copyparty（共享 files 目录）
docker run --rm -it -u 1000 -p 3923:3923 -v $PWD/files:/w -v $PWD/cfgdir:/cfg copyparty/ac
```

### 参数说明

- `-p 3923:3923`：映射容器端口 3923 到主机端口 3923，可在浏览器中访问 `http://localhost:3923`
- `-v $PWD/files:/w`：将当前目录下的 `files` 文件夹挂载到容器内的 `/w`，这是需要共享的文件夹
- `-v $PWD/cfgdir:/cfg`：挂载配置目录（可选），用于存放配置文件
- `-u 1000`：以 UID 1000 用户运行容器，避免权限问题
- `copyparty/ac`：推荐的镜像版本，包含视频/音频缩略图、媒体标签索引等完整功能

### 从 GitHub Packages 拉取镜像

如果无法访问 Docker Hub，可以使用 GitHub Packages 镜像：

```bash
docker run --rm -it -u 1000 -p 3923:3923 -v $PWD/files:/w -v $PWD/cfgdir:/cfg ghcr.io/9001/copyparty-ac
```

### SELinux 环境

在 SELinux 环境中（如 CentOS、RHEL），需要在挂载参数后添加 `:z` 后缀：

```bash
docker run --rm -it -u 1000 -p 3923:3923 -v $PWD/files:/w:z -v $PWD/cfgdir:/cfg:z copyparty/ac
```

### Rootless Podman

如果使用 Rootless Podman，需要移除 `-u 1000` 参数：

```bash
podman run --rm -it -p 3923:3923 -v $PWD/files:/w -v $PWD/cfgdir:/cfg copyparty/ac
```

## 使用 Docker Compose（推荐）

对于生产环境，推荐使用 Docker Compose 进行部署。

### 1. 创建项目目录

```bash
mkdir -p copyparty-docker
cd copyparty-docker
```

### 2. 创建配置文件

#### docker-compose.yml

```yaml
version: '3'

services:
  copyparty:
    image: copyparty/ac:latest
    container_name: copyparty
    user: "1000:1000"
    ports:
      - 3923:3923
    volumes:
      - ./:/cfg:z
      - /path/to/your/fileshare/top/folder:/w:z
    environment:
      PYTHONUNBUFFERED: 1
    stop_grace_period: 15s
    healthcheck:
      test: ["CMD-SHELL", "wget --spider -q 127.0.0.1:3923/?reset=/._"]
      interval: 1m
      timeout: 2s
      retries: 5
      start_period: 15s
```

#### copyparty.conf

创建配置文件 `copyparty.conf`：

```ini
[global]
  e2dsa  # 启用文件索引和文件系统扫描
  e2ts   # 启用多媒体索引
  ansi   # 启用日志颜色输出

[/]            # 在根路径创建共享
  /w           # 共享 /w 目录（Docker 数据卷）
  accs:
    rw: *      # 所有用户可读写
```

### 3. 启动服务

```bash
docker-compose up -d
```

启动后访问 `http://localhost:3923` 即可使用。

### 4. 查看日志

```bash
docker-compose logs -f
```

### 5. 停止服务

```bash
docker-compose down
```

## 镜像版本选择

copyparty 提供多个 Docker 镜像版本，根据功能需求选择合适的版本：

| 镜像版本 | 大小（已压缩） | 功能说明 | 推荐场景 |
|---------|---------------|---------|---------|
| `copyparty/min` | 20 MB | 仅基础功能，无缩略图、无媒体索引 | 极简部署，仅需基本文件共享 |
| `copyparty/im` | 25 MB | 支持图片缩略图和音频元数据 | 以图片分享为主 |
| `copyparty/ac` | 56 MB | 完整多媒体支持（推荐） | 通用场景，支持视频/音频缩略图 |
| `copyparty/iv` | 73 MB | AC + 更快的高端图片格式支持 | 需要处理 HEIF/AVIF/JXL 格式 |
| `copyparty/dj` | 104 MB | IV + 音乐 BPM 和音调检测 | 音乐库管理 |

**推荐使用 `copyparty/ac`**，在功能丰富度和镜像大小之间取得最佳平衡。

## 常见配置场景

### 场景 1：只读共享（游客浏览）

编辑 `copyparty.conf`：

```ini
[/]
  /w      # 共享目录
  accs:
    r: *  # 所有人只读
```

### 场景 2：匿名读写（允许上传）

```ini
[/]
  /w       # 共享目录
  accs:
    rw: *  # 所有人可读写
```

### 场景 3：多用户权限控制

```ini
[accounts]
  alice: alice_password    # 用户 alice
  bob: bob_password        # 用户 bob
  admin: admin_password    # 管理员

[/]
  /w
  accs:
    rw: alice, bob         # alice 和 bob 可读写
    rwmda: admin          # admin 拥有完整权限（读写移动删除管理）
```

### 场景 4：共享多个文件夹

```ini
[/music]       # 音乐文件夹
  /w/music
  accs:
    rw: *

[/docs]        # 文档文件夹
  /w/docs
  accs:
    r: *       # 只读
    rw: editor # 仅 editor 可写
```

## 性能优化（可选）

如需更高的性能，可以启用 mimalloc 内存分配器：

在 `docker-compose.yml` 中添加环境变量：

```yaml
environment:
  LD_PRELOAD: /usr/lib/libmimalloc-secure.so.2  # 安全模式，性能提升 3 倍
  # 或使用更高性能但稍不安全的版本：
  # LD_PRELOAD: /usr/lib/libmimalloc-insecure.so.2
```

启用后会显著提升下载 ZIP 打包、文件索引等操作的性能，但会增加约 2 倍内存使用量。

## 后续配置

### 启用 FTP 服务器

在 `copyparty.conf` 中添加：

```ini
[global]
  ftp: 3921                # 启用 FTP，端口 3921
  ftp-nat: 127.0.0.1       # 设置服务器公网 IP
  ftp-pr: 12000-12099      # 被动模式端口范围
```

在 `docker-compose.yml` 中暴露端口：

```yaml
ports:
  - 3923:3923
  - 3921:3921
  - 12000-12099:12000-12099  # FTP 被动模式端口范围
```

### 启用 WebDAV

```ini
[global]
  webdav: 3923  # 在同一端口启用 WebDAV（访问 /webdav）
```

## 常见问题

### 1. Debian 12 Rootless Docker 错误

错误信息：`failed to register layer: lsetxattr user.overlay.impure /etc: operation not supported`

**解决方案**：配置 Docker 使用 `fuse-overlayfs` 存储驱动，或改用 Podman。

### 2. 权限问题

确保挂载的主机目录对容器用户可读写：

```bash
chmod -R 777 /path/to/your/fileshare  # 临时解决方案
# 或
chown -R 1000:1000 /path/to/your/fileshare  # 推荐方案
```

### 3. 如何更新镜像

```bash
docker-compose pull
docker-compose up -d
```

### 4. 启动失败：refused to start due to a failsafe

**错误信息**：`copyparty refused to start due to a failsafe: invalid server config`

**原因**：配置目录为空或不存在，copyparty 安全防护机制阻止了启动。

**解决方案**：创建配置文件

```bash
mkdir -p cfgdir
cat > cfgdir/copyparty.conf << 'EOF'
[/]
  /w
  accs:
    rw: *
EOF
```

## 下一步

- 查看[完整配置文档](example.conf)了解更多配置选项
- 阅读[主项目 README](../README.md)了解更多功能
- 查看[Docker 完整文档](scripts/docker/README.md)了解高级用法

## 参考资源

- [copyparty 项目主页](https://github.com/9001/copyparty)
- [Docker Hub 镜像](https://hub.docker.com/u/copyparty)
- [GitHub Packages 镜像](https://github.com/9001?tab=packages&repo_name=copyparty)
