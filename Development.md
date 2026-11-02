# 开发与贡献

## 技术栈

| 层 | 技术 |
| --- | --- |
| 后端 | Rust + Tokio + Axum + SeaORM（SQLite） |
| 前端 | SvelteKit + TypeScript + Tailwind + shadcn-svelte |
| 打包 | 前端构建产物通过 `rust-embed` 嵌入二进制 |
| 外源 | yt-dlp（YouTube / TikTok）、自研抖音接口 + Node 签名器 |

## 目录结构

```text
crates/
├── bili_sync/            # 主应用（API、工作流、下载器、各平台实现）
├── bili_sync_entity/     # 数据库实体
└── bili_sync_migration/  # 数据库迁移
web/                      # SvelteKit 前端
docs/                     # VitePress 在线文档
scripts/                  # 签名器、工具脚本
docker/                   # 容器辅助脚本（TikTok Chromium 等）
```

## 环境

- Rust stable（版本见 `rust-toolchain.toml`）
- **Node 20**（前端固定，别用其它大版本）
- 可选：ffmpeg、yt-dlp、aria2

## 常用命令

```bash
make.bat setup      # 初始化依赖
make.bat dev        # 开发模式
make.bat build      # 构建（前端 + 后端）
make.bat release    # 发布构建

cargo check
cargo build --release
RUSTFLAGS="-D warnings" cargo build
```

只构建前端：

```bash
cd web
npx -y -p node@20 -c "npm ci && npm run build"
```

产物在 `web/build`，会被嵌进二进制。

## 运行

```bash
./target/debug/bili-sync-rs        # 默认 0.0.0.0:12345
```

Windows 下是 `target\debug\bili-sync-rs.exe`。

## 提交规范

- 提交信息用中文，格式 `feat(scope): ...` / `fix(scope): ...`
- 一个提交只做一件事，附带「为什么」而不只是「改了什么」
- 用户可感知的变更要同步补 `docs/changelog.md`
- 统一 UTF-8；提交前可跑 `scripts/check-encoding.ps1`

## PR 流程

1. Fork → 建功能分支（`feat/xxx`、`fix/xxx`）
2. 完成实现与自测
3. 提 PR，描述里写清现象、根因、验证方式
4. CI（build / docker-build）通过后合并到 `main`

## 验证要求

别只跑 `cargo check` 就说完事：涉及下载/扫描/媒体库的改动要在真实实例上跑一轮（登录 → 加源 → 扫描 → 下载 → 媒体库识别）。

## 文档

- `docs/` 是 VitePress 站点，`npm run docs:build` 可本地预览
- 本 Wiki 面向使用与排障，改动面向用户的行为时两边都值得更新
