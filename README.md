# 宇宙下载器

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=for-the-badge" alt="License"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 10+">
  <img src="https://img.shields.io/badge/Version-0.8.1-orange?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/Size-2.9%20MB-brightgreen?style=for-the-badge" alt="Size">
  <img src="https://img.shields.io/badge/Plugins-8-9cf?style=for-the-badge" alt="Plugins">
</p>

一个很小的安卓下载器，核心是**纯数据的插件系统** —— 没有 JS 引擎、没有 native 代码、没有套壳第三方下载内核。

它只做一件事：把 HTTP/HTTPS 文件快速、可靠地下下来。它不是浏览器替代品，并且**明确不做 BT / 磁力**。

不一样的地方在插件层。一个插件就是一个 JSON 文件，它要么

- **解析**：把一个页面链接经过若干步 HTTP 请求，用 JSON 路径 / 正则 / 纯文本提取出真实下载地址；
- **内嵌**：直接把站点自己的下载页放进 WebView，你点下载时由 App 接管。

插件里**没有任何可执行代码**，所以插件写坏了最多是不生效，不会把 App 搞崩。

### 功能

- 多连接 `Range` 下载。**分片数和连接数是两个独立参数**（8 / 16 / 32 / 64 / 自定义，上限 512，默认 32）。分片决定切成几块，连接数决定同时下几块，两者互不绑定。
- 断点续传：被系统杀掉后重开继续下，进度最多每 3 秒落盘一次。
- 全局限速：所有连接共享一个令牌桶；不限速时零开销。
- 通过 MediaStore 的 `IS_PENDING` 写入公共 `Download` 目录，**不需要存储权限**，也看不到半截文件。
- 前台服务（`dataSync`）+ 按需唤醒锁：切到后台、锁屏都继续下。
- 网页型插件会把页面的 **Cookie 和 Referer** 透传给下载引擎，需要登录才能下的文件也能下。

### 插件怎么写

插件放在 GitHub 仓库根目录，文件名 `plugin.json`（或与仓库同名的 `<repo>.json`），然后在 App 里「管理 → + → 输入 `owner/repo`」安装；也可以直接把 `.json` 文件导入。

**规则型**：链接 → 直链

```json
{
  "id": "example",
  "name": "示例站点",
  "version": 1,
  "description": "把页面链接解析成直链",
  "match": "https://example\\.com/watch/(\\w+)",
  "steps": [
    {
      "url": "https://example.com/api/media?id=$1",
      "method": "GET",
      "headers": { "Referer": "$url" },
      "extract": { "from": "json", "path": "data.videos.0.url" }
    }
  ]
}
```

**网页型**：内嵌站点页面

```json
{
  "id": "example-web",
  "name": "示例网页插件",
  "type": "web",
  "web": { "url": "https://example.com/download/" }
}
```

**可用变量**（`steps` 的 `url` / `headers` / `body` 里都能用）

| 变量 | 含义 |
|---|---|
| `$url` | 用户输入的原始链接 |
| `$1`..`$n` | `match` 正则的分组 |
| `$prev` | 上一步的提取结果 |
| `{key}` | 插件配置项的值 |

**提取方式**（`extract.from`）

| 值 | 说明 |
|---|---|
| `json` | `path` 是 `a.b.0.c` 形式的路径，数字段按数组下标取 |
| `regex` | `path` 是正则，取 group(1)（没有分组就取整个匹配） |
| `text` | 整个响应体（去首尾空白） |

**配置项**：插件可以声明自己的开关和下拉选项，在插件详情页渲染。

```json
"config": [
  {
    "key": "arch", "label": "架构", "type": "select", "default": "arm64",
    "options": [
      { "value": "arm64", "label": "ARM64" },
      { "value": "x86_64", "label": "x86_64" }
    ]
  },
  { "key": "beta", "label": "包含测试版", "type": "switch", "default": "false" }
]
```

### 编译

需要 JDK 17 和 Android SDK 36，`minSdk` 为 29。

```bash
git clone <本仓库>
cd woodearth-downloader
echo "sdk.dir=/path/to/Android/Sdk" > local.properties
./gradlew :app:assembleDebug
```

工程路径含中文时 AGP 会拒绝编译，`gradle.properties` 里已经打开 `android.overridePathCheck=true`。

### 已知限制

- 只支持 HTTP/HTTPS 直链。没有 BT、没有磁力，也不解析 HLS/DASH 清单。
- `blob:` 和 `data:` 链接拦不到 —— 那种文件是页面在内存里生成的。
- 网页型插件依赖站点结构，站点改版后可能需要更新插件。
- 没有插件市场。插件只能从 GitHub 仓库或本地文件安装，这是刻意的：没有可执行代码，就没有人能悄悄往你设备里塞东西。

### 许可证

[Apache License 2.0](LICENSE) © 2026 WoodEarth
