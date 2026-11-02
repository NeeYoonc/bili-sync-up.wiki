# 登录与凭证

各平台的登录是**分开的**：B站凭证不影响外源，反之亦然。

| 平台 | 在哪里配置 | 必需性 |
| --- | --- | --- |
| B站 | 设置 → B站凭证 | 强烈建议（会员画质、关注/收藏、受限接口） |
| YouTube | 设置 → YouTube 登录状态 | 公开内容可不登录；订阅/稍后再看/私享需要 |
| 抖音 | 设置 → 抖音登录状态 | 作者主页/收藏/喜欢等需要 |
| TikTok | 设置 → TikTok 登录状态 | 公开作者可不登录；受限内容需要 |

## B站

### 扫码登录（推荐）

设置 → B站凭证 → 扫码登录，用 B站手机 App 扫码确认。成功后页面会显示当前账号。

### 手动 Cookie

浏览器登录 bilibili.com → F12 → Application（应用）→ Cookies → `https://www.bilibili.com`，取这三个值：

| Cookie | 说明 |
| --- | --- |
| `SESSDATA` | 登录态主凭证 |
| `bili_jct` | CSRF token，写操作需要 |
| `DedeUserID` | 用户 UID |

### 凭证与画质

- 未登录：一般只能拿到 480P 左右，且部分接口直接拒绝
- 普通账号：最高 1080P
- 大会员：4K / HDR / 杜比视界 / 高码率音轨（取决于视频本身）

凭证过期后重新扫码或更新 Cookie 即可，**已下载的文件不受影响**。

## YouTube

设置 → YouTube 登录状态，两种方式：

1. **电脑端登录助手**：下载助手压缩包，在本地电脑上完成 Google 登录，把生成的 cookies 导入（Docker 里不需要内嵌浏览器）
2. **手动导入 `cookies.txt`**：Netscape 格式，放到配置目录 `youtube-cookies.txt`

说明：

- 只同步公开频道/播放列表时可以不登录
- 「订阅」「稍后再看」「收藏」以及会员/私享内容必须登录
- 程序不会因为一次探测失败就清空登录状态（v3.1.x 已修）
- YouTube 走 yt-dlp，4K/8K 取决于账号与视频

详细步骤：<https://github.com/NeeYoonc/bili-sync-up/blob/main/docs/youtube-login.md>

## 抖音

设置 → 抖音登录状态，同样支持**电脑端登录助手**或导入 `cookies.txt`。

抖音的作者作品、喜欢、收藏夹、稍后再看、放映厅、短剧、合集都依赖登录态；未登录时只能看部分公开内容。

## TikTok

设置 → TikTok 登录状态，两种方式：

1. **电脑端登录助手**：在本地浏览器登录 TikTok，一键把登录 Cookie（`cookies.txt`）传给服务端
2. **手动导入 `cookies.txt`**

**不需要本机 Chrome，也不需要另起 Chromium 容器。** 拉取全部在服务端完成：

- HTTP 请求走 **curl-impersonate**（Chrome TLS 指纹），不是真的开浏览器
- 请求签名由内置 **X-Gnarly 生成器**完成（Rust 实现，`tiktok_sign.rs`）
- 「我的喜欢 / 关注列表」这类需要实时签名的接口，走内置的 Node 版 `webmssdk` 签名器（`scripts/tiktok-signer.cjs`）
- **Docker 镜像自带 Node.js**；二进制部署需要自己装 Node，或用 `BILI_SYNC_TIKTOK_NODE` 指定 node 路径

所以 TikTok 的配置只有一件事：**把 cookies 导入进来**。

常见情况：

- 公开作者主页不登录也能同步
- 我的喜欢 / 关注列表需要登录 Cookie；返回空多半是出口 IP 被风控，不是缺浏览器
- 导入时提示无法获取 secUid：设置页有现成命令，在已登录 TikTok 的浏览器 Console 里取 `secUid` 手动保存，之后会自动回退使用

## 凭证失效怎么判断

- B站：日志出现 `-101`（未登录）或请求 401/403；设置页账号信息为空
- YouTube：添加源时提示需要登录状态，或 yt-dlp 报 `Sign in to confirm you're not a bot`
- 抖音：扫描返回空列表、提示 `sec_user_id` 无法识别
- TikTok：签名器启动失败 / 403

先看 [[故障排查手册|Troubleshooting]] 的对应小节。
