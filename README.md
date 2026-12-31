# ruleClash

个人 Clash / Mihomo 规则配置仓库。

当前方案采用 **海外 AI 优先 + 成熟 ACL4SSR 风格图标/策略组**：公开规则复用活跃上游；仓库只保留个人站点、自建服务、特殊出口与少量 AI 共享校验。仓库同时维护三条同口径入口：

- **推荐：Sub-Store 托管版**：`mihomo/substore-profile.yaml` 由 Sub-Store 的「Mihomo 配置」文件读取，自动注入 `主力组合` 的节点，对外只暴露 Sub-Store 输出链接
- **现有订阅转换链路**：`config.ini`（ACL4SSR / subconverter 外部配置，已按新结构重写）
- **原生 Mihomo 链路**：`mihomo/config.example.yaml`

三条入口都只有 **10 个顶层图标策略组**；「地区 × 家宽/非家宽」池作为**嵌套子池**存在，供 `🚀 节点选择`、`🤖 AI`、`🇺🇸 美国专属` 内部选择，不单独平铺在顶层。

> 重要区别：**原生 Mihomo 模板**用 `hidden: true` 真正隐藏 24 个子池（主界面只看到 10 个顶层组）；**subconverter 不支持 hidden 字段**，因此经 `config.ini` 转换出的 YAML 中这 24 个池仍会作为策略组出现，但同样已挂到三个上层选择器内部。

## 策略组（共 10 个）

| 图标策略组 | 类型 | 说明 |
| --- | --- | --- |
| `🚀 节点选择` | select | 默认出口选择器；选项 `[♻️ 自动选择, 全部 24 个隐藏/嵌套池, DIRECT]`，默认自动选择 |
| `♻️ 自动选择` | url-test | 自动选择全部普通节点，排除 WireGuard 与香港；300s 复测、`tolerance: 600ms` |
| `🤖 AI` | select | 只在 11 个明确地区的「地区-家宽」子池中手选；池内在同地区家宽节点间按 600ms 迟滞切换，不跨地区。**AI 共享周边（原 AI-EDGE）规则直接包含在本组** |
| `🍎 苹果服务` | select | 普通 Apple 服务（App Store、iCloud、Apple Music、推送等，MetaCubeX 独立分类 `apple`，1,669 条）；默认 `DIRECT`，可手选 `🚀 节点选择` / `♻️ 自动选择`；Apple Intelligence 仍由前面的 AI 规则优先命中 |
| `🌍 国外非AI` | select | 承接可识别的国外非 AI 流量（上游 `geolocation-!cn`）；选项 `[🚀 节点选择, ♻️ 自动选择, DIRECT]`，默认跟随 `🚀 节点选择` |
| `🏠 HomeWireGuard` | select | 个人 Home WireGuard 内网节点，按 `WireGuard / WG` 筛选 |
| `🇺🇸 美国专属` | select | 个人特殊出口（Google Voice 等）：内部选 `🇺🇸 美国-家宽` / `🇺🇸 美国-非家宽` 子池 |
| `🇨🇳 国内直连` | select | 国内域名与国内 IP，`DIRECT` |
| `🛑 广告拦截` | select | 默认 `REJECT`，可在客户端改选 `DIRECT` |
| `🐟 漏网之鱼` | select | 最终兜底；选项 `[🚀 节点选择, ♻️ 自动选择, DIRECT]`，默认跟随 `🚀 节点选择` |

- **图标清晰**：每个策略组都有语义化 emoji 前缀，参考活跃 ACL4SSR 模板的图标/分组习惯；原生模板同时保留地区识别正则用于节点筛选。
- **地区 × 类型合并池（24 个）**：美国、日本、新加坡、英国、加拿大、澳大利亚、德国、法国、荷兰、韩国、台湾、其他 各分「家宽 / 非家宽」。它们嵌套在 `🚀 节点选择`（全部 24 个）、`🤖 AI`（11 个明确地区家宽池）、`🇺🇸 美国专属`（美国家宽 + 美国非家宽）内部；原生模板中全部 `hidden: true`，不作为独立顶层展示。
- **AI 稳定**：`🤖 AI` 先在隐藏的 11 个地区-家宽池中手选并持久化；选定后只在该地区-家宽池内按 600ms 迟滞切换，不自动跨地区。
- **迟滞切换**：`♻️ 自动选择` 与各隐藏池均为 `url-test`，`tolerance: 600ms`；只有当前节点不可用，或最优节点比当前节点快超过 **600ms** 时才切换，稍快不换。

## 规则大类（首条命中）

1. **海外 AI** → `🤖 AI`
   - 海外聚合 `category-ai-!cn`（239 条，MetaCubeX，含少量非 AI 混入）
   - 俄语区 `category-ai-ru`（14 条）
   - Apple Intelligence 独立分类（5 条，单独一条规则）
   - **AI 共享周边直接进 `🤖 AI`**：hCaptcha（上游 `hcaptcha`）、`challenges.cloudflare.com`、OpenAI 使用的 6 个 WorkOS 精确主机；不再单列 `AI-EDGE` 策略组。
2. **广告拦截** → `🛑 广告拦截`
   - 上游 `category-ads-all`（916 条）
3. **Apple 普通服务** → `🍎 苹果服务`（默认 `DIRECT`，可手选代理）
   - 复用 MetaCubeX 上游独立 geosite 分类 `apple`（1,669 条，覆盖 `apple.com`、`icloud.com`、`mzstatic.com`、`itunes.com`、`apple.com.cn`、`icloud.com.cn` 以及 `apple-cn`、`icloud`、`itunes` 子类中的域名）；
   - 恢复旧版「苹果服务默认直连」行为：普通 Apple 流量不会再落入 `geolocation-!cn` → `🌍 国外非AI` → `🚀 节点选择` 经代理，避免开启 VPN 时 App Store、iCloud、Apple Music、推送等异常；
   - Apple Intelligence 的 5 条（`apple-relay.*`、`gspe1-ssl.ls.apple.com`）仍在最前面的 AI 规则命中，继续走 `🤖 AI`；
   - 广告拦截排在 Apple 之前，`advertising.apple.com`、`iad.apple.com` 等 Apple 广告域名仍被拦截。
   - MetaCubeX 同一上游还有更细的独立分类：`apple-cn`（165 条）、`apple@cn`（305 条）、`apple@ads`（5 条）、`icloud`（53 条）、`itunes`（102 条）、`apple-music`（19 条）、`apple-tvplus`（8 条）、`apple-pki`（8 条）、`apple-update`（21 条）、`apple-dev`（47 条）、`apple-podcasts`（4 条）；`apple` 已覆盖它们的实际域名，因此本仓库只启用 `apple` 一个分类。若偏好旧版 ACL4SSR，也可把 `apple` provider 换回 `ACL4SSR/Clash/Apple.list`（29 条，含 Apple IP 段）。
4. **个人/特殊（含内网）**
   - HomeWireGuard 内网规则来自 [`rule/WireGuard.list`](rule/WireGuard.list)（`10.13.13.0/24`、`fd42:42:42::/48`，`no-resolve`）→ `🏠 HomeWireGuard`；配置只引用该文件
   - 自建 `pitfallok.xyz`（含 `pc.`）→ 直接写 `DIRECT`
   - 美国专属规则来自 [`rule/USAexclusive.list`](rule/USAexclusive.list)（`voice.google.com`）→ `🇺🇸 美国专属`；配置只引用该文件
   - 基础内网/保留地址（上游 `private`）→ 直接写 `DIRECT`
5. **国内直连** → `🇨🇳 国内直连`
   - 国内域名 + 国内 IP 属于同一类；国内 AI（DeepSeek、豆包、Kimi、通义、智谱等）不设 AI 规则，走这里或默认出口正常流量
6. **国外非 AI** → `🌍 国外非AI`
   - 上游 MetaCubeX `geolocation-!cn`（约 27,020 条非中国站点/服务）；AI、广告、Apple、个人、国内直连已在前面的规则先行匹配，这里承接 Google、GitHub、YouTube 等剩余国外非 AI 流量
7. **漏网之鱼** → `🐟 漏网之鱼`（默认 `🚀 节点选择` → 默认 `♻️ 自动选择`）

## 三条入口与规则来源

### 推荐：Sub-Store 托管版：[mihomo/substore-profile.yaml](mihomo/substore-profile.yaml)

规则与策略组仍以本仓库为唯一来源；Sub-Store 只负责聚合节点并注入配置，不再经过 subconverter。

```text
仓库 mihomo/substore-profile.yaml（公开，无密钥）
        │ 远程 source URL
        ▼
Sub-Store 文件 ruleClash（类型 mihomoConfig / Mihomo 配置）
        ├─ 远程模板：仓库 substore-profile.yaml
        ├─ 操作符：Add Proxies From Subscription Operator
        │            sourceType=collection, sourceName=主力组合,
        │            includeUnsupportedProxy=true, position=replace
        └─ 输出：<SUB_STORE_BASE>/api/file/ruleClash?noCache=true
        ▼
Mihomo 客户端导入该链接：完整原生 YAML（主力组合当前节点 + 规则 + 9 顶层组 + 24 隐藏子池）
```

- 模板不含 `proxy-providers`；所有策略组和隐藏子池用 `include-all-proxies: true` 读取 Sub-Store 注入到顶层 `proxies:` 的节点；
- 节点、分组、规则全在同一个原生 YAML 中，`hidden: true` 生效，WireGuard 由 Sub-Store 输出后直接交给 Mihomo 原生解析；
- 修改仓库的 `mihomo/substore-profile.yaml`、`rule/*.list` 或所引用的上游规则后，Sub-Store 下一次拉取远程模板（已设置 `noCache: true`）/客户端刷新即生效；
- **真实输出链接带 Sub-Store API 密钥，等同密码**：只放客户端私有配置，不要提交到仓库、截图或公开分享。仓库模板和 rule 文件不含任何密钥；
- 当前 Armbian 实例已升级到 Sub-Store `2.44.52` 并创建好 `ruleClash` 文件；升级时已修复数据持久化挂载（`./data:/opt/app/data`），备份在 `/volume1/docker/subStore/backup-20261216-202537/`。
- Armbian Nginx 站点 `/etc/nginx/sites-available/subconverter` 已由反代旧 subconverter `[::1]:25500` 改为反代 Sub-Store `127.0.0.1:3001`；外部使用现有证书通过 `https://wrt.pitfallok.xyz:25501/<API密钥路径>/api/file/ruleClash?noCache=true` 导入（旧 subconverter 仅保留本机监听，不再对外暴露）。修改前 Nginx 配置备份在 `/etc/nginx/sites-available/subconverter.bak-20261216-214027`；`SUB_STORE_CORS_ALLOWED_ORIGINS` 已包含 `https://wrt.pitfallok.xyz:25501`。

### 原生 Mihomo：[mihomo/config.example.yaml](mihomo/config.example.yaml)

1. 复制模板为本地文件（`config.local.yaml` 已被 `.gitignore` 忽略，避免订阅地址泄露）：

   ```powershell
   Copy-Item mihomo/config.example.yaml config.local.yaml
   ```

2. 把 `proxy-providers.subscription.url` 的占位地址替换为你的 Clash/Mihomo 订阅 URL。
3. 在 Mihomo 兼容客户端导入；或先校验：

   ```powershell
   mihomo -t -d <配置所在目录> -f config.local.yaml
   ```

- 规则集使用 MetaCubeX `meta` 分支的 MRS（`behavior: domain/ipcidr`），由 Mihomo 运行时经 `gh-proxy.org` 拉取并自动更新；`local-homewg`、`local-us` 两个 classical text 规则集分别引用仓库的 `rule/WireGuard.list`、`rule/USAexclusive.list`。
- `♻️ 自动选择` 使用 `url-test`，`tolerance: 600ms`、`timeout: 5000ms`、`expected-status: 204`、`lazy: true`、`max-failed-times: 2`。
- 新增规则集 `foreign-nonai` 读取 MetaCubeX `geolocation-!cn.mrs`；最终规则 `MATCH,🐟 漏网之鱼`。
- 原生模板中 24 个子池带 `hidden: true`，主界面只显示 10 个顶层组；子池名称与成员规则见模板的“隐藏节点池”区。

### 现有 ACL4SSR / subconverter：[config.ini](config.ini)

- 直接沿用你现有 subconverter / sub.v1.mk 订阅转换流程；`config.ini` 已重写，不再引用旧的 nodeSelect/微软/媒体等列表。
- 组结构与原生模板一致：10 个顶层组 + 24 个 url-test 池；`🚀 节点选择`、`🤖 AI`、`🇺🇸 美国专属` 通过 `[]组名` 引用这些池。
- 规则直接复用上游：
  - MetaCubeX YAML（`clash-domain:` / `clash-ipcidr:`）：AI、Apple Intelligence、hCaptcha、广告、private、国内 IP、国外非 AI `geolocation-!cn`；
  - 国内域名：ACL4SSR `ChinaDomain.list`（734 条，轻量稳定；MetaCubeX 的 11 万条 `cn.yaml` 在 subconverter 默认下载超时下会偶发失败）。
  - Apple 普通服务：MetaCubeX `geosite/apple.yaml`（1,669 条），独立于 `geolocation-!cn`；Apple Intelligence 仍由前面的 MetaCubeX `apple-intelligence` → `🤖 AI` 优先命中。
  - HomeWireGuard 与美国专属的具体规则分别引用仓库中的 `rule/WireGuard.list`、`rule/USAexclusive.list`；AI 共享校验为内联 `[]` 规则；`[]FINAL` 生成 `MATCH,🐟 漏网之鱼`。
- 与原生模板差异：
  - subconverter 源码/`v0.9.0` 不支持 `hidden` 字段，因此 24 个子池在转换结果中仍是可见策略组（共 34 个 `proxy-groups` 项 = 10 顶层 + 24 子池），但已被三个上层选择器嵌套引用；要**真正不显示子池**请使用原生 Mihomo 模板；
  - 生成的 IP 规则不带 `no-resolve`；输出组只保留 `interval`/`tolerance` 等字段，`expected-status`/`lazy`/`max-failed-times` 不经过转换器。

## 节点筛选约定

- **香港整体剔除**：`♻️ 自动选择`、所有节点池均排除 `香港/港/🇭🇰/HK/Hong Kong/HongKong`；不生成香港池，AI 也没有香港池。
- **WireGuard 隔离**：普通自动选择与 AI 均排除 `WireGuard/WG`；个人节点只进入 `🏠 HomeWireGuard`。
- **家宽/非家宽识别**：家宽=名称含 `家宽/家庭/住宅/residential/home/broadband/ISP`；非家宽=同地区中不含这些关键字的节点（机房/专线/未标注）。其他地区 = 不含 11 个明确地区且不含香港的节点。`🌏 其他-家宽` 不进入 AI，避免混合国家自动漂移。
- **地区识别**：支持中文、英文、国旗/ISO 代码及常见城市名；若订阅命名不同，在对应池的 `filter/exclude-filter`（原生）或 `custom_proxy_group` 正则（config.ini）中补充即可。

## 文件说明

| 路径 | 说明 |
| --- | --- |
| `config.ini` | 现有 ACL4SSR / subconverter 外部配置（10 个顶层组 + 24 个嵌套池；受转换器限制池仍可见） |
| `mihomo/config.example.yaml` | 原生 Mihomo 模板（10 个可见顶层组 + 24 个 `hidden: true` 子池） |
| `mihomo/substore-profile.yaml` | Sub-Store 托管版模板：无 `proxy-providers`，节点由 Sub-Store 注入，仓库只提供规则/分组/隐藏池 |
| `docs/AI规则审查与重构.md` | 现状审计、上游调研、设计决策、验证记录与风险 |
| `rule/*.list`、`itvlist.txt` | 旧版手工规则与无关 IPTV 历史文件，已不被新配置引用；仅保留作回滚 |
| `.gitignore` | 忽略本地订阅地址、运行缓存与下载的规则/节点 |

## 上游与许可

原生模板规则来自 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 `meta` 分支（GPL-3.0）；`config.ini` 通过 subconverter 拉取同一上游 YAML，并引用 [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)（CC-BY-SA-4.0）的 `ChinaDomain.list`。规则在运行时拉取，不在本仓库再分发。详细调研与验证见 [审查报告](docs/AI规则审查与重构.md)。
