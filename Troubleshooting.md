# 故障排查手册

排查顺序建议：**看日志 → 确认凭证 → 确认路径与权限 → 再怀疑代码**。

## 1. 打不开 Web 界面

- 确认容器在跑：`docker ps`，看 `12345` 是否映射
- 端口冲突：换宿主端口，如 `-p 23456:12345`
- 只在容器内可访问：确认 `0.0.0.0:12345` 而不是只绑 `127.0.0.1`
- 反代场景：检查 `Host`/`X-Forwarded-*` 与 websocket

## 2. 下载失败 `Operation not permitted` / 权限错误

最常见的不是程序问题，而是挂载方式过时：

- **不要**再把下载目录映射成 `/media`、`/download` 这类固定旧路径
- 直接把宿主目录映射到任意容器路径（如 `/Downloads`），前端填**容器内路径**
- 加 `user: <uid>:<gid>` 或容器内 PUID/PGID，确保媒体服务器读得到
- 目录要可写（`chown -R` 宿主机目录）

## 3. 一直提示未登录 / 只给 480P

- B站凭证过期 → 设置 → B站凭证重新扫码
- 只在浏览器登录了，没填进程序 → 手动填 `SESSDATA` / `bili_jct` / `DedeUserID`
- 想要 4K/HDR → 必须是大会员账号，且视频本身有该码率

## 4. 87007 / 充电专享视频

`87007` 表示充电专属（付费）内容，账号没充电就拿不到流。程序会自动识别并跳过，不会无限重试。想下载只能给对应 UP 主充电后再来。

## 5. 课程提示「未检测到购买记录」/「访问权限不足」

- **0 元免费课**不会再有这条告警（v3.1.3 修复），如果还看到，先升级
- 付费课确实没买 → 报「访问权限不足」是正常行为
- 已购买但仍报错 → 确认用于扫码的账号就是购买账号

## 6. 抖音 / TikTok 403、返回空、签名失败

- **不需要本机 Chrome / 远程 Chromium**，TikTok 是服务端直连（curl-impersonate + 内置签名器）
- TikTok 提示找不到 Node：Docker 镜像自带 Node；二进制部署装 Node，或用 `BILI_SYNC_TIKTOK_NODE` 指定
- TikTok 列表返回空：多半是出口 IP 被风控，换干净 IP 或配置「网络代理」
- TikTok 提示缺少 `multi_sids` / 无 secUid：重新导入完整 cookies，或在设置页手动填 secUid
- 抖音：登录态缺失或过期，重新导入 cookies
- 两个平台都可能因为风控临时失败，等一段时间重试

## 7. YouTube 卡在「加载中」

- 已加 socket 超时/重试/2 分钟总超时；长时间不动通常是网络
- 在「网络代理」里配置代理（只影响 YouTube/TikTok）
- `Sign in to confirm you're not a bot` → 导入新的 cookies，或换 IP

## 8. 卡在「下载中」不动

- 大文件切分下载失败会重试；一直不动先看日志最后一条
- 磁盘满（`No space left on device`）→ 清理空间
- Aria2 模式下检查 Aria2 是否还在线（设置 → Aria2 监控）

## 9. 「压缩数据库 / 备份数据库」失败

v3.1.5 之前的库可能因索引建错列名（`status` vs `download_status`）导致失败。升级到 v3.1.5+ 后启动会自动修正索引，无需手动处理。

若仍失败，检查磁盘空间与 `data.sqlite` 是否被其它进程占用。

## 10. Jellyfin 里弹幕/字幕显示方块

这是 Jellyfin 字体与渲染配置问题，文件本身没问题（Emby 能正常显示即可佐证）：

1. 控制台 → 播放 → 字幕：模式设为「始终烧录」或「自动」
2. 启用「允许字幕提取」，字幕编码器选自动或 srt
3. Linux 装中文字体：`sudo apt-get install fonts-noto-cjk && fc-cache -fv`
4. 播放时选一个需要转码的画质，强制烧录

## 11. 番剧/合集在媒体库显示成散乱视频

- 库类型要建成「电视节目」
- 目录里要有 `tvshow.nfo` 和 `Season xx`
- 手动改过文件名的话，`SxxExx` 结构可能被破坏

## 12. 重启后任务丢失 / 重复下载

- 任务队列是持久化的，正常重启不会丢
- 若把配置目录没挂载出来（容器重建后 `data.sqlite` 重置），就会全量重扫 → 检查 `/app/.config/bili-sync` 挂载

## 13. 升级后行为变化

- 先看 [[版本与更新记录|Changelog]] 与 `docs/changelog.md`
- Docker 建议固定版本号标签，出问题直接回滚上一版

## 需要别人帮忙时

按 [[任务队列与日志|Queue-and-Logs]] 里「报 issue 时附什么」准备材料，再提 [Issue](https://github.com/NeeYoonc/bili-sync-up/issues)。
