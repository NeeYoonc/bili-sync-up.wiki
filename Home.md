# bili-sync-up Wiki

**由 Rust + Tokio 驱动的哔哩哔哩同步工具（升级优化版）**，专为 NAS 用户打造：把 B站（以及抖音 / YouTube / TikTok）的视频、番剧、课程、漫画自动同步到本地，产出 Emby / Jellyfin 能直接识别的媒体库。

[源码仓库](https://github.com/NeeYoonc/bili-sync-up) · [在线文档](https://NeeYoonc.github.io/bili-sync-up/) · [Releases](https://github.com/NeeYoonc/bili-sync-up/releases) · [问题反馈](https://github.com/NeeYoonc/bili-sync-up/issues) · [更新日志](https://github.com/NeeYoonc/bili-sync-up/blob/main/docs/changelog.md)

## 当前版本

最新发布：**v3.1.5**（2026-10-14）。`main` 分支上还有一批未发版内容（抖音「合集」源、抖音高码率原画探测等），详见 [[更新路线图|Roadmap]]。

## 平台支持

| 平台 | 支持的视频源 | 状态 |
| --- | --- | --- |
| B站 | 收藏夹 / UP主投稿 / 合集·系列 / 稍后再看 / 番剧 / 课程 / 漫画 | ✅ 主力，功能最完整 |
| 抖音 | 作者主页 / 喜欢 / 收藏夹 / 稍后再看 / 放映厅 / 短剧 / 合集 | ✅ 可用 |
| YouTube | 订阅 / 频道 / 播放列表 / 收藏 / 稍后再看 | ✅ 可用 |
| TikTok | 作者 / 喜欢 / 收藏夹 | ✅ 可用（依赖签名器） |

## 5 分钟上手

```bash
docker run -d \
  --name bili-sync \
  -p 12345:12345 \
  -v /你的配置目录:/app/.config/bili-sync \
  -v /你的下载目录:/Downloads \
  qq1582185982/bili-sync:latest
```

1. 浏览器打开 `http://NAS地址:12345`
2. 在「设置 → B站凭证」扫码登录（外源在各自登录面板导入 cookies）
3. 「添加视频源」选类型 → 填 ID/链接 → 设置保存路径
4. 等下一轮扫描自动下载，或手动触发扫描

详细步骤见 [[快速开始|Quick-Start]]。

## Wiki 导航

**上手**

- [[快速开始|Quick-Start]] — 装、登录、加源、看进度
- [[安装与部署|Installation]] — Docker / 二进制 / NAS / 升级回滚
- [[登录与凭证|Credentials]] — B站扫码与 Cookie、YouTube / 抖音 / TikTok 登录

**功能**

- [[视频源总览|Video-Sources]] — 各平台源类型、添加流程、源级设置
- [[B站视频源详解|Bilibili-Sources]] — 收藏夹、投稿、合集、稍后再看、番剧、课程、漫画
- [[外源详解：抖音 / YouTube / TikTok|External-Sources]]
- [[设置项详解|Settings]] — 17 个设置分组的实际作用
- [[命名模板与媒体库|Naming-and-Media-Library]] — 命名变量、目录结构、NFO 与图片
- [[任务队列与日志|Queue-and-Logs]]

**排障**

- [[故障排查手册|Troubleshooting]]
- [[常见问题|FAQ]]

**其他**

- [[更新路线图|Roadmap]] — 接下来做什么、明确不做什么
- [[版本与更新记录|Changelog]] — 已发布版本的变更摘要
- [[从原版 bili-sync 迁移|Migration]]
- [[开发与贡献|Development]]

## 这个 Wiki 和在线文档的关系

[在线文档](https://NeeYoonc.github.io/bili-sync-up/) 以界面截图为主，适合看「这个页面长什么样」；本 Wiki 以文字说明和排障为主，适合查「某个开关到底干什么」「报错怎么解」。两边内容互补，遇到链接失效以仓库 `docs/` 目录为准。

## 交流

- QQ 群：<https://qm.qq.com/q/144RN3oaLM>
- Issue 请附上版本号、平台（Docker/二进制）、相关日志片段
