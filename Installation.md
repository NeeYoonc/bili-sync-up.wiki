# 安装与部署

## 部署方式怎么选

| 方式 | 适合谁 | 升级方式 |
| --- | --- | --- |
| Docker / docker-compose | NAS、Linux、长期运行（**推荐**） | 拉新镜像重启 |
| 二进制 | Windows、临时试用 | 换 exe |
| 源码编译 | 开发者、需要改代码 | `git pull` + 重编译 |

## Docker Compose（推荐）

```yaml
services:
  bili-sync:
    image: qq1582185982/bili-sync:latest
    # 国内拉不动 Docker Hub 时可换 CNB：
    # image: docker.cnb.cool/sviplk.com/docker/bili-sync:latest
    container_name: bili-sync
    hostname: bili-sync
    restart: unless-stopped
    network_mode: bridge
    # 日志终端不支持彩色时保持 false，避免乱码
    tty: false
    ports:
      - 12345:12345
    volumes:
      # 配置 / 数据库 / 日志
      - /volume1/docker/bili-sync/config:/app/.config/bili-sync
      # 下载目录：宿主机路径 -> 容器内路径，前端填容器内路径
      - /volume1/media/bilibili:/Downloads
    environment:
      - TZ=Asia/Shanghai
      - RUST_LOG=None,bili_sync=info
    # 非必需：让下载文件属主与宿主机用户一致（`id 用户名` 查看）
    # user: 1000:1000
```

```bash
docker compose up -d
```

## docker run

```bash
docker run -d \
  --name bili-sync \
  --restart unless-stopped \
  -p 12345:12345 \
  -e TZ=Asia/Shanghai \
  -v /volume1/docker/bili-sync/config:/app/.config/bili-sync \
  -v /volume1/media/bilibili:/Downloads \
  qq1582185982/bili-sync:latest
```

> 网上很多老教程写 `-v ./data:/data` 或映射 `/media`，那是旧版本的文件配置模式。当前版本配置在 `/app/.config/bili-sync`，下载路径在 Web 里自由设置，按本文写法即可。

## 群晖 / 威联通

**群晖 Container Manager**：注册表搜索 `qq1582185982/bili-sync` → 下载 `latest` → 新建容器 → 端口 `12345` → 映射上面两个目录 → 启动。

**威联通 Container Station**：应用 → 创建 → 搜索同名镜像，步骤类似。

NAS 上建议加 `user: <uid>:<gid>`（或容器内 PUID/PGID），否则下载文件属主是 root，媒体服务器可能读不到。

## 二进制

1. 到 [Releases](https://github.com/NeeYoonc/bili-sync-up/releases) 下载对应平台文件
2. 解压后运行 `bili-sync-rs`（Windows 是 `bili-sync-rs.exe`）
3. 打开 `http://127.0.0.1:12345`

配置与数据默认在：

| 系统 | 路径 |
| --- | --- |
| Windows | `%APPDATA%\bili-sync\`（`data.sqlite`、`logs\`） |
| Linux | `~/.config/bili-sync/` |
| Docker | `/app/.config/bili-sync/` |

可用 `BILI_SYNC_CONFIG_DIR` 指定其它配置目录。

## 从源码编译

环境要求：Rust（stable，见 `rust-toolchain.toml`）、**Node 20**（前端固定版本）、可选的 ffmpeg。

```bash
git clone https://github.com/NeeYoonc/bili-sync-up
cd bili-sync-up

./make.bat setup     # 安装依赖
./make.bat build     # 构建前端 + 后端（前端产物会嵌进二进制）
./make.bat dev       # 开发模式运行
```

手动构建：

```bash
cd web && npx -y -p node@20 -c "npm ci && npm run build"
cd .. && cargo build --release
```

产物：`target/release/bili-sync-rs`。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `TZ` | 时区，影响日志与发布时间显示 |
| `RUST_LOG` | 日志级别，如 `None,bili_sync=info` |
| `BILI_SYNC_CONFIG_DIR` | 覆盖配置目录 |
| `BILI_SYNC_SCHEDULE` | 容器场景的定时扫描（cron 表达式，如 `0 3 * * *`） |
| `BILI_SYNC_YTDLP_PATH` | 指定 yt-dlp 可执行文件 |
| `BILI_SYNC_TIKTOK_NODE` | 指定 TikTok 签名器使用的 Node |

## 升级与回滚

```bash
# 升级到最新
docker pull qq1582185982/bili-sync:latest
docker compose up -d
```

从 v3.1.5 起，发布 `v*` 标签时会同时推送**版本号镜像标签**：

```bash
# 固定版本 / 回滚
image: qq1582185982/bili-sync:v3.1.5
```

CNB 仓库同理（`docker.cnb.cool/sviplk.com/docker/bili-sync:v3.1.5`）。

升级前建议在 **设置 → 数据库管理** 做一次备份（`VACUUM INTO` 快照），或直接备份整个配置目录。

## 反代与 HTTPS

程序默认监听 `0.0.0.0:12345` 的 HTTP。放到公网请务必套 Nginx / Caddy 并加认证，示例配置见仓库根目录 `nginx-config.txt`。
