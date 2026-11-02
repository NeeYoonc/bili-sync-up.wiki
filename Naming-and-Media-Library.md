# 命名模板与媒体库

## 默认输出结构（B站单 P 视频）

```text
下载根目录/
└── UP主名称/
    └── 视频标题/
        ├── 20261014103000-BV1xx411c7mD.mp4
        ├── 20261014103000-BV1xx411c7mD.nfo
        ├── 20261014103000-BV1xx411c7mD.jpg      # 封面
        ├── 20261014103000-BV1xx411c7mD-1.jpg    # fanart / 剧照
        └── 20261014103000-BV1xx411c7mD.zh-CN.ass # 弹幕
```

默认模板对应设置里的两个字段：

- 视频目录：`{{upper_name}}/{{title}}`
- 分页文件：`{{pubtime}}-{{bvid}}`

## 番剧 / 短剧 / 合集

```text
下载根目录/
└── 番剧标题/
    ├── tvshow.nfo
    ├── poster.jpg / folder.jpg / fanart.jpg / landscape.jpg
    └── Season 01/
        ├── season.nfo
        ├── 番剧标题 S01E01 - 分集标题.mp4
        └── 番剧标题 S01E01 - 分集标题.nfo
```

合集统一模式使用 `S01E{{episode_pad}} - {{title}}`，多P 时附带 `P{{pid_pad}}`。

## 漫画

```text
下载根目录/
└── 漫画名称/
    ├── cover.jpg
    ├── .nomedia
    ├── 第01话.cbz
    └── Specials/
        └── SP01 - 番外标题.cbz
```

## 命名变量

### 通用

| 变量 | 含义 |
| --- | --- |
| `{{title}}` | 视频标题（外源会自动去掉话题标签，只保留第一行） |
| `{{title_full}}` | 完整原标题（仅外源） |
| `{{show_title}}` | 节目标题（与 title 相同） |
| `{{bvid}}` | BV 号（课程用 av 号占位） |
| `{{upper_name}}` | UP主名称 |
| `{{upper_mid}}` | UP主 ID |
| `{{pubtime}}` | 发布时间 |
| `{{fav_time}}` | 收藏时间 |
| `{{ctime}}` | 创建时间 |
| `{{category}}` | 视频分类 |

### 分页 / 剧集

| 变量 | 含义 |
| --- | --- |
| `{{ptitle}}` | 分页标题 |
| `{{long_title}}` | 分页长标题（非番剧） |
| `{{pid}}` / `{{pid_pad}}` | 分页页号 / 补零 |
| `{{episode}}` / `{{episode_pad}}` | 剧集号 / 补零 |
| `{{season}}` / `{{season_pad}}` | 季度号 / 补零 |
| `{{is_multi_page}}` | 是否多P（合集统一模式可用） |

### 番剧专属

`{{series_title}}`、`{{version}}`、`{{ep_id}}`、`{{season_id}}`、`{{content_type}}`、`{{status}}`、`{{actors}}`、`{{studio}}`、`{{share_copy}}`、`{{resolution}}`、`{{year}}`

### 重命名专属

`{{duration}}`、`{{width}}`、`{{height}}`

### 时间格式

在模板里可直接用 `%Y` `%m` `%d` `%H` `%M` `%S`，例如 `{{pubtime}}` 默认输出 `20261014103000`。

### 函数

```text
{{truncate title 10}}        # 截取标题前 10 个字符
{{truncate_bytes title 200}} # 按 UTF-8 字节截取，中文约 3 字节/字
```

文件名超过 **255 字节**时会自动按字节智能截断并预留后缀空间；仍建议用 `truncate_bytes` 控制长度。模板里用 `/` 或 `\` 可以创建子目录。

## 媒体库接入

### Emby / Jellyfin

| 内容 | 建议库类型 |
| --- | --- |
| 番剧、短剧、合集、放映厅 | 电视节目（电视剧） |
| UP主投稿、收藏夹、稍后再看 | 其他 / 混合内容 |
| 漫画（CBZ） | 书籍 / 漫画（Jellyfin 需装 Kavita 或对应插件更佳） |

番剧库要能识别 `tvshow.nfo`，文件名保持 `SxxExx` 结构，不要手动重命名成别的格式。

### 元数据文件

- `tvshow.nfo`：合集/剧集级元数据（含演员、UP主头像）
- `season.nfo`：季级
- `<视频>.nfo`：单集/单视频
- `poster.jpg` / `folder.jpg` / `landscape.jpg` / `fanart.jpg`：图片，供媒体库抓封面与背景
- `.nomedia`：漫画目录里防止安卓相册扫描

### 字幕与弹幕

- 弹幕默认导出 `.ass`（B站为 `<名字>.zh-CN.default.ass`）
- 视频自带字幕会一并下载
- Jellyfin 里 ASS 显示方块是渲染配置问题，解法见 [[故障排查手册|Troubleshooting]]

## 改模板的注意事项

- 只影响新下载的文件，旧文件不会自动重命名
- 改之前想清楚目录层级，媒体库是按目录结构识别的
- 同一批次里模板改动过大会导致同一个剧被拆成两季，建议先在一个小源上试
