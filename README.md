<div align="center">

# 🛰️ ACL4SSR-YAML（Mihomo 原生分流配置）

> [EvilNeko/ACL4SSR](https://github.com/EvilNeko/ACL4SSR) 的 **Mihomo (Clash Meta) 原生 `.yaml` Profile 重写版**。<br>
> 专为 **MiSub 远程 `.yaml` 模板本地渲染** 与 **Clash Verge Rev / Mihomo Party / FlClash / ClashMetaForAndroid** 等 Mihomo 内核客户端设计。

<p align="center">
  <img src="https://img.shields.io/github/last-commit/EvilNeko/ACL4SSR-YAML?style=flat-square&logo=github&color=0969da" alt="Last Commit">
  <img src="https://img.shields.io/badge/Core-Mihomo%20%2F%20Clash%20Meta-blue?style=flat-square" alt="Mihomo Compatible">
  <img src="https://img.shields.io/badge/MiSub-Local%20YAML%20Template-success?style=flat-square" alt="MiSub Compatible">
  <img src="https://img.shields.io/badge/DNS%20Leak-Protected-1f883d?style=flat-square" alt="No DNS Leak">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
</p>

[配置列表](#-配置文件选择) • [与 ini 版差异](#-与-acl4ssr-ini-版的差异) • [核心特性](#-核心特性) • [分组拓扑](#-策略组架构拓扑) • [快速使用](#-快速使用教程) • [注意事项](#-重要注意事项)

</div>

---

## 📦 配置文件选择

完整对应 [EvilNeko/ACL4SSR](https://github.com/EvilNeko/ACL4SSR) 的全部 5 个分支版本，提供 **Mannix 实用系列** 与 **Full Custom 全媒体深度分流系列**：

### 1. 🗺️ Mannix 实用系列（推荐）

保留最实用的分流（AI、B站、墙内、广告拦截），分为带地区分组与纯精简版：

| 分类 | 版本 | 特性说明 | 远程配置链接 |
| :--- | :--- | :--- | :--- |
| **Full 完整版** | 🛡️ **无 DNS 泄漏**<br>*(强烈推荐)* | 包含主流国家/地区自动测速组 + 手动选择组，`GEOIP,CN` 附带 `no-resolve` 与境外 DoH 代理分流 | `https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Full_Mannix_No_DNS_Leak.yaml` |
| **Mini 精简版** | 🛡️ **无 DNS 泄漏** | 去除地区分组，仅保留核心策略组，清爽高效，带 `no-resolve` 与防泄漏 DNS | `https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Mannix_No_DNS_Leak.yaml` |
| **Mini 精简版** | ⚡ **常规标准版** | 纯精简核心策略组，`GEOIP,CN` 不带 `no-resolve`，兼容偏好常规解析的环境 | `https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Mannix.yaml` |

### 2. 🎛️ Full Custom 全媒体深度分流系列

专为重度流媒体及多平台开发者设计，细化分流至各大具体服务（含 YouTube、Netflix、巴哈姆特、哔哩哔哩、国外/国内媒体、AI 平台、Telegram、Google FCM、微软 Bing/OneDrive/服务、Apple、Steam/Epic/Origin/Sony/Nintendo 游戏平台、网易云音乐等）：

| 版本 | 特性说明 | 远程配置链接 |
| :--- | :--- | :--- |
| 🛡️ **Full Custom (无 DNS 泄漏)** | 全媒体细粒度分流 + 地区手动分组（含 `🇭🇰 香港`、`🇹🇼 台湾`、`🇺🇸 美国`、`🇸🇬 狮城`、`🇯🇵 日本`、`🇬🇧 英国`、`🌐 其他`），`GEOIP,CN` 附带 `no-resolve` | `https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Full_Custom_No_DNS_Leak.yaml` |
| 🌐 **Full Custom (常规标准版)** | 全媒体细粒度分流 + 上述全部地区手动分组，`GEOIP,CN` 不带 `no-resolve` | `https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Full_Custom.yaml` |

> 💡 **国内加速链接**：若客户端或服务端拉取 GitHub Raw 较慢，可在链接前添加加速前缀（例如 `https://ghfast.top/` 或 `https://ghproxy.net/`）。注意：配置内部 `rule-providers` 的规则集 URL 仍指向 `raw.githubusercontent.com`，首次加载会由 Mihomo 内核通过自身规则/代理拉取并本地缓存。

---

## 🔄 与 ACL4SSR（`.ini` 版）的差异

本仓库不是简单把 `.ini` 改成后缀，而是按 **Mihomo 原生 Profile 规范**彻底重写：

| 对比维度 | 原 `.ini` 版（[EvilNeko/ACL4SSR](https://github.com/EvilNeko/ACL4SSR)） | 原生 `.yaml` 版（本仓库） |
| :--- | :--- | :--- |
| **依赖引擎** | 需依赖 SubConverter / SubConverter-Extended 转换 | 原生 Mihomo YAML，**在 MiSub 中不经外部后端直接本地注入节点并带回 `Subscription-Userinfo`** |
| **正则引擎** | PCRE2（使用 `(?!...)` 负向前瞻） | **Go RE2 兼容**（拆分为 `filter` + `exclude-filter`，避免 Mihomo 启动报正则语法错误） |
| **规则加载** | SubConverter 拉取 `.list` 后内联展开 | 使用 Mihomo 原生 `rule-providers`（`behavior: classical` + `format: text`，`86400s` 自动更新） |
| **DNS 与嗅探** | 依赖客户端或 SubConverter 基础模板 | 内置显式 `dns`（`fake-ip` + `respect-rules: true` + `nameserver-policy`）与 `sniffer`（HTTP/TLS/QUIC） |
| **节点清洗** | `exclude_remarks` | 每个 `include-all: true` 策略组内置 `exclude-filter`，自动过滤流量/到期/重置/广告提示节点 |

---

## ✨ 核心特性

### 🛡️ 1. 显式防 DNS 泄漏设计（`No_DNS_Leak` 系列）
- **规则层**：`GEOIP,CN,...,no-resolve` 避免在匹配阶段对未知海外域名触发系统本地 DNS 解析。
- **DNS 层**：内置完整 `dns` 配置，`respect-rules: true` 配合 `nameserver-policy`：
  - `geosite:private`、`geosite:cn` 与 `proxy-server-nameserver` 使用国内 DNS（`223.5.5.5`、`119.29.29.29`）；
  - `geosite:geolocation-!cn` 与默认 `nameserver` 使用 IP 型 DoH（`https://1.1.1.1/dns-query`、`https://8.8.8.8/dns-query`）并指定经由主选择组（`#✈️ ‍选择节点` / `#🚀 ‍节点选择`）出站，免引导解析、不泄露查询到国内 ISP。

### 🏷️ 2. Go RE2 精准地区筛选与防误判
所有地区规则均同时兼容**国旗 Emoji** 与**中英文关键词**（即使节点名称不带国旗也可精准归类）：
- **🇺🇸 美国**：区分大小写精确匹配 `LA`（洛杉矶），不干扰 `La Paz` 等地名，且自动排除 `中转` 节点。
- **🇬🇧 英国**：通过 `(^|[^a-zA-Z0-9\d])GB` 边界防止 `100GB` 类名称误匹配，`uk`/`gb`/`London` 精准入组，绝不掉进「其他」组。
- **🇸🇬 新加坡**：通过 `[中京沪...]新` 与 `新加坡|狮城|SGP?|Singapore` 匹配，避免 `新北`（台湾）或 `新西兰` 被误分入新加坡。
- **🎏 / 🌐 其他组**：使用完整的 `exclude-filter` 排除已知地区与信息节点，确保其余冷门地区节点全部收纳，不重不漏。

### 🔒 3. 零宽连字符（`\u200d`）防重名
所有策略组名称空格后均保留隐藏字符 `\u200d`（Zero-Width Joiner），防止与机场节点（如直接命名为 `香港`、`美国`、`低延迟` 的节点）重名冲突。

### ⚡ 4. 轻量测速策略
- 统一采用轻量测速端点 `https://i.ytimg.com/generate_204`。
- **Mannix 系列**：`⚡ ‍低延迟` 与 `🎏 ‍其他` 间隔 `30s` / 容差 `100ms`；主流地区测速组间隔 `15s` / 容差 `100ms`（`🇺🇸 ‍美国` 容差 `300ms`）。
- **Full Custom 系列**：`⚡ ‍自动选择` 间隔 `300s` / 容差 `50ms`。

---

## 🧭 策略组架构拓扑

### 📐 Mannix Full 版

```mermaid
graph TD
    User([网络请求]) --> Main[✈️ 选择节点]

    subgraph 主控首选
        Main --> Auto[⚡ 低延迟 url-test]
        Main --> Manual[👆🏻 指定 select]
    end

    subgraph 地区测速组
        Main --> CN[🇨🇳 中国]
        Main --> HK[🇭🇰 香港]
        Main --> US[🇺🇸 美国]
        Main --> GB[🇬🇧 英国]
        Main --> SG[🇸🇬 新加坡]
        Main --> JP[🇯🇵 日本]
        Main --> Other[🎏 其他]
    end

    subgraph 地区手动组
        Main --> M_CN[👆🏻 🇨🇳 中国]
        Main --> M_HK[👆🏻 🇭🇰 香港]
        Main --> M_US[👆🏻 🇺🇸 美国]
        Main --> M_GB[👆🏻 🇬🇧 英国]
        Main --> M_SG[👆🏻 🇸🇬 新加坡]
        Main --> M_JP[👆🏻 🇯🇵 日本]
        Main --> M_Other[👆🏻 🎏 其他]
    end

    subgraph 专用分流组
        AI[🤖 AI] --> US & GB & SG & JP & Other & Main & Direct
        Bili[📺 B站] --> Direct[🛩️ 墙内] & CN & HK & US & GB & SG & JP & Main
        Direct --> DIRECT[(DIRECT 直连)]
        AD[💩 广告] --> REJECT[(REJECT 拦截)]
        Final[🌐 未知站点] --> Main & Direct & AD
    end
```

### 📐 Full Custom 版（30 个策略组）
- **主控**：`🚀 ‍节点选择`、`🚀 ‍手动切换`、`⚡ ‍自动选择`
- **地区手动**：`🇭🇰 ‍香港节点`、`🇹🇼 ‍台湾节点`、`🇺🇸 ‍美国节点`、`🇸🇬 ‍狮城节点`、`🇯🇵 ‍日本节点`、`🇬🇧 ‍英国节点`、`🌐 ‍其他节点`
- **业务与流媒体**：`💬 ‍Ai平台`、`📲 ‍电报消息`、`📹 ‍油管视频`、`🎥 ‍奈飞视频`、`🎥 ‍奈飞节点`、`📺 ‍哔哩哔哩`、`📺 ‍巴哈姆特`、`🌍 ‍国外媒体`、`🌏 ‍国内媒体`、`📢 ‍谷歌FCM`、`Ⓜ️ ‍微软Bing`、`Ⓜ️ ‍微软云盘`、`Ⓜ️ ‍微软服务`、`🍎 ‍苹果服务`、`🎮 ‍游戏平台`、`🎶 ‍网易音乐`、`🎯 ‍全球直连`、`🛑 ‍广告拦截`、`🍃 ‍应用净化`、`🐟 ‍漏网之鱼`

---

## 🚀 快速使用教程

### 方式一：在 MiSub 中作为远程 `.yaml` 模板（推荐）
1. 在 MiSub 订阅组或全局设置中，将 **远程配置 / 规则模板** 设为本仓库任意 `.yaml` 链接，例如：
   ```text
   https://raw.githubusercontent.com/EvilNeko/ACL4SSR-YAML/main/ACL4SSR_Online_Full_Mannix_No_DNS_Leak.yaml
   ```
2. 订阅转换后的请求会由 MiSub 本地直接注入所有节点并附带 `Subscription-Userinfo` 响应头，客户端导入 Clash 订阅即可直接使用。

### 方式二：直接在 Mihomo 客户端使用
- 下载对应 `.yaml` 文件后，把 `proxies:`（或搭配自己的 `proxy-providers:`，并在 `proxy-groups` 中补充 `use:`）填入你的节点，即可在 **Clash Verge Rev / Mihomo Party / FlClash / ClashMetaForAndroid** 中运行。

---

## ⚠️ 重要注意事项

1. **仅适用于 Mihomo (Clash Meta) 内核**：本配置使用了 `include-all`、`exclude-filter`、`rule-providers (format: text)`、`sniffer` 等 Mihomo 特性，不支持已停止维护的旧版原版 Clash 内核。
2. **保留 `\u200d` 零宽连字符**：手动修改策略组名称时，请勿删掉空格后的隐藏 `\u200d` 字符，以免与机场节点重名导致分组异常。
3. **修改前请确认正则兼容性**：`filter` 与 `exclude-filter` 使用 Go RE2 正则语法，切勿直接从 `.ini` 复制包含 `(?!...)` 或 `(?<!...)` 的表达式。

---

## 🙏 致谢

- [EvilNeko/ACL4SSR](https://github.com/EvilNeko/ACL4SSR) — 原版 `.ini` 分流配置
- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) & [zsokami/ACL4SSR](https://github.com/zsokami/ACL4SSR) — 上游规则集来源与灵感
- [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) — 强大的代理内核

---

<div align="center">
  <sub>Made with ❤️ for Mihomo & MiSub.</sub>
</div>
