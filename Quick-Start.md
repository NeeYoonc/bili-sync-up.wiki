# 快速开始

从零到第一次下载，大约需要 5 分钟。下面以 Docker 为例，其它安装方式见 [[安装与部署|Installation]]。

## 0. 准备

- 一台能跑 Docker 的机器（群晖、威联通、Unraid、Linux 小主机都行）
- 两个目录：一个放**配置/数据库**，一个放**下载的媒体文件**
- 一个浏览器（手机浏览器也可以）

> ⚠️ 下载目录要单独挂载出来，并且**不要**再按老教程映射成 `/media`、`/download` 这类固定路径。现在容器里看到什么路径，你在前端就填什么路径。

## 1. 启动容器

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

推荐用 `docker-compose.yml`（带 UID/GID、日志级别等注解），见 [[安装与部署|Installation]]。

启动后访问 `http://<机器IP>:12345`。

## 2. 登录 B站

打开 **设置 → B站凭证**：

- **扫码登录**：点「扫码登录」，用 B站 App 扫一下即可，最省事
- **手动填写**：填 `SESSDATA`、`bili_jct`、`DedeUserID`（浏览器 F12 → Application → Cookies → bilibili.com）

账号权限决定能拿到什么画质：普通账号最高 1080P，大会员才有 4K / HDR / 杜比。

外源（YouTube / 抖音 / TikTok）的登录在各平台自己的设置面板里，见 [[登录与凭证|Credentials]]。

## 3. 添加视频源

进入 **视频源 → 添加视频源**：

1. 选平台（B站 / 抖音 / YouTube / TikTok）
2. 选类型（收藏夹、UP主投稿、合集、番剧、课程、漫画……）
3. 填 ID 或直接粘贴链接（大多数输入框都支持整条链接）
4. 填保存路径（容器内路径，例如 `/Downloads/番剧`）
5. 保存

保存后立刻会有一轮解析，之后按「扫描间隔」自动检查更新（默认 20 分钟）。

## 4. 等它跑完

- **主页**：看当前监听源、最近任务、存储与 CPU
- **队列**：看扫描 / 下载 / 删除任务，失败任务可以一键筛出来
- **日志**：需要排查时看这里，级别分 INFO / WARN / ERROR

第一次全量扫描会比较久，之后都是增量。

## 5. 接到媒体服务器

把下载根目录挂给 Emby / Jellyfin（只读即可）：

- 视频类内容建议建成 **「其他 / 混合内容」** 或对应类型的库
- 番剧/合集有 `tvshow.nfo` + `Season xx`，按 **电视节目** 建库识别最好
- 漫画是 CBZ，Jellyfin / Kavita 可以直接读

详见 [[命名模板与媒体库|Naming-and-Media-Library]]。

## 接下来

- 想调画质、并发、命名 → [[设置项详解|Settings]]
- 想看每个源类型具体怎么填 → [[B站视频源详解|Bilibili-Sources]]
- 报错了 → [[故障排查手册|Troubleshooting]]
