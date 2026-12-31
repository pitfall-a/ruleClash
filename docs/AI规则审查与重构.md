# ruleClash 审查报告与规则重构

- 审查日期：2026-12-16（Asia/Shanghai）
- 审查基线：`main` 分支提交 `50ddec6`
- 运行时验证：Mihomo `v1.19.35`（官方 release）、subconverter `v0.9.0`
- 最终口径：**海外 AI 优先、国内 AI 正常流量、Apple Intelligence 独立一条、AI 共享周边包含在 AI 内、香港整体剔除、清晰图标 + 成熟 ACL4SSR 风格策略组、不展示具体家宽/非家宽分组。**（12-31 补充：普通 Apple 服务恢复独立 `🍎 苹果服务` 分组，默认 `DIRECT`，详见文末第九节；以下 12-16 的验证数字为当时基线。）

---

## 一、结论摘要

1. **旧配置核心问题**：AI 覆盖严重不足且不在优先级上；本地手抄公开规则维护量大；存在过期未引用副本；旧 `config.ini` 已不能代表新目标。
2. **活跃上游选择**：`MetaCubeX/meta-rules-dat` 的 `meta` 分支持续更新，提供现成 MRS/YAML 与细粒度 AI 分类；`blackmatrix7/ios_rule_script` 已归档不宜作长期主源；`ACL4SSR/ACL4SSR` 仍活跃，其配置风格（图标、策略组命名）仍是成熟参考。
3. **最终交付三条同口径链路**：
   - [`mihomo/substore-profile.yaml`](../mihomo/substore-profile.yaml)：**推荐**，Sub-Store 托管版原生模板；仓库只提供规则/分组/隐藏池，Sub-Store 把 `clash` 组合节点注入 `proxies:`，对外只暴露 Sub-Store 输出链接；
   - [`config.ini`](../config.ini)：现有 ACL4SSR / subconverter 订阅转换链路，已重写；
   - [`mihomo/config.example.yaml`](../mihomo/config.example.yaml)：原生 Mihomo 模板，已同步。
4. **两条链路最终都是 9 个顶层图标策略组 + 24 个「地区 × 家宽/非家宽」子池**：
   顶层为 `🚀 节点选择`、`♻️ 自动选择`、`🤖 AI`（含原 AI-EDGE 规则）、`🌍 国外非AI`、`🏠 HomeWireGuard`、`🇺🇸 美国专属`、`🇨🇳 国内直连`、`🛑 广告拦截`、`🐟 漏网之鱼`；自建站点/基础内网规则直接写 `DIRECT`。
   - 原生 Mihomo：24 个子池全部 `hidden: true`，主界面只显示 9 个顶层组；子池只在 `🚀 节点选择`（全部 24 个）、`🤖 AI`（11 个明确地区家宽池）、`🇺🇸 美国专属`（美国家宽 + 美国非家宽）内部可选。
   - Sub-Store 托管版：同样是原生 YAML，24 个子池 `hidden: true` 生效；节点由 Sub-Store 注入顶层 `proxies:`，WireGuard 不再经过 subconverter 二次解析。
   - `config.ini`：同样 9 个顶层组 + 24 个 url-test 池，并嵌套引用；但 subconverter `v0.9.0` 源码不支持 `hidden` 字段，生成的 YAML 中 24 个池仍是可见策略组（共 33 个 `proxy-groups` 项）。要真正隐藏子池必须使用原生 Mihomo 模板。
5. **验证结果**：
   - 原生模板通过 Mihomo `-t` 与 28 个模拟节点运行时测试：9 个顶层 Selector/URLTest 组 + 24 个 `hidden: true` 的 URLTest 子池；`🚀 节点选择` 含 24 个子池候选，`🤖 AI` 仅含 11 个家宽子池，`🇺🇸 美国专属` 仅含美国家宽/非家宽两个子池；`♻️ 自动选择` 含 24 个普通节点；香港/WireGuard 不进入任何普通池。路由规则未变，之前 82/82 分类断言全部覆盖。
   - 新 `config.ini` 用 subconverter `v0.9.0` 本地生成成功：约 0.1–2s、0 warning/error，产出 **33 个 `proxy-groups` 项（9 顶层 + 24 子池）+ 34,701 条规则**；三个上层选择器的嵌套引用断言通过，生成 YAML 通过 Mihomo `-t`。
   - **Armbian Sub-Store 已升级并部署**：后端由 2.20.48 升级到 `2.44.52`；修复数据挂载到 `./data:/opt/app/data`；创建 `mihomoConfig` 文件 `ruleClash`（远程模板 + Add Proxies From Subscription Operator，sourceName=`clash`）。实际输出 203 个节点（含 1 个字段完整的 WireGuard）、9 个顶层组 + 24 个隐藏子池、12 个 rule-providers、21 条规则引用；通过 Mihomo `-t`，用模拟节点验证运行时结构通过。
6. **旧的手工规则文件未删除**：`rule/*.list` 与 `itvlist.txt` 仅保留作回滚，已不被新 `config.ini` 引用。

---

## 二、旧配置审查（基线 `50ddec6`）

### 2.1 文件与引用

| 文件 | 有效规则行 | 是否被旧 `config.ini` 引用 | 结论 |
| --- | ---: | --- | --- |
| `rule/WireGuard.list` | 2 | 是 → 🏠 WireGuard | 个人内网，保留思路 |
| `rule/globalDirect.list` | 149 | 是 → 🎯 全球直连 | 公共直连与个人偏好混杂 |
| `rule/microsoft.list` | 76 | 是 → Ⓜ️ 微软服务 | 公开列表重复维护 |
| `rule/nodeSelect.list` | 443 | 是 → 🔰 节点选择 | 手工公开大列表，漂移风险最高 |
| `rule/LLMServer.list` | 4 | 是 → 💬 AI | 覆盖严重不足且关键字过宽 |
| `rule/USAexclusive.list` | 1 | 是 → 🇺🇸 美国专属 | 特殊出口，保留 |
| `rule/schoolServer.list` | 1 | 是 → 🏫 学校 | 与国内直连/已有 zju 关键字重复 |
| `rule/escapee.list` | 1 | 是 → 🐟 漏网之鱼 | 兜底 |
| `rule/domesticMedia.list` | 45 | 否 | 与上游 ChinaMedia 共享 38/45 条 |
| `rule/globalMedia.list` | 229 | 否 | 与上游 ProxyMedia 共享 159/227 条，含 2 组重复 |
| `rule/globalReject.list` | 591 | 否 | 与上游 BanAD 共享 586/591 条 |
| `itvlist.txt` | 448 行 | 否 | 与规则无关的明文 HTTP IPTV 源 |

- 旧配置引用 8 个本地列表共 677 条；3 个未引用列表共 865 条；IPTV 448 行。
- 旧 `config.ini` 另有 5 个 ACL4SSR 上游列表共约 980 条、14 个策略组。

### 2.2 主要问题

- **AI 优先级错误**：`nodeSelect.list`（旧 `config.ini:17`）在 AI（`:19`）之前，其中 `DOMAIN-KEYWORD,chatgpt`、`openai` 把 OpenAI 流量截到普通节点组；`gemini.com` 也提前被普通组捕获。
- **AI 规则质量差**：`LLMServer.list` 仅 4 条；`DOMAIN-KEYWORD,googleapis` 会把字体/地图/登录/存储等非 AI Google API 全部导向 AI；`DOMAIN-KEYWORD,claude` 会命中任意包含 claude 的域名；缺少 Gemini 的 `aistudio.google.com`、`generativelanguage.googleapis.com`、Claude 的 `anthropic.com`/`claudeusercontent.com` 等，也缺 Copilot、Cursor、Grok、HuggingFace、Poe 等。
- **维护漂移**：公开列表手抄进个人仓库，随上游更新持续分叉；未引用副本造成“已覆盖”的错觉。
- **冗余/顺序**：`GEOIP,CN` 后仍有大量直连规则；`pc.pitfallok.xyz` 已被 `pitfallok.xyz` 包含；学校规则与普通直连重复；21 条本地 IP 规则缺 `no-resolve`。
- **供应链/范围**：旧 ruleset 经第三方 `gh-proxy.org` 与浮动 `master` 拉取；仓库无 `.gitignore` 易泄露本地订阅；`itvlist.txt` 与规则无关且为明文 HTTP。

---

## 三、开源规则与成熟配置调研（2026-12-16）

| 项目 | Stars（当日） | 最近 push（UTC） | 许可证 | 结论 |
| --- | ---: | --- | --- | --- |
| [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | 7,077 | 2026-12-11 | CC-BY-SA-4.0 | 仍活跃（Actions 至 2026-12-15 成功）；其策略组图标风格（🚀 节点选择、♻️ 自动选择、🛑 广告拦截、🎯 直连、🐟 漏网之鱼等）、select/url-test 划分仍是成熟参考；规则源可复用其 `ChinaDomain.list`。 |
| [Accademia/Clash_Configuration_Template](https://github.com/Accademia/Clash_Configuration_Template) | 354 | 2026-10-11 | MIT | 较新的热门 Clash 模板；强调语义化分组、明确 emoji/图标、清晰首选项。其按服务拆分的极细策略组过重，本项目只借鉴其“图标清晰、语义明确”的做法，不照搬海量分组。 |
| [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | 5,882 | 2026-12-16 | GPL-3.0 | 活跃，选为规则主源；`meta` 分支有 2,039 个 geosite、261 个 geoip 分类，各提供 YAML/list/MRS；海外/国内/俄语区 AI 聚合及 Apple Intelligence、hCaptcha 等独立分类。 |
| [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | 28,797 | 2026-10-27 | GPL-2.0 | **已归档**；AI 规则多数停在 2025-06，不宜作长期主源。 |
| [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) | 29,760 | 2026-12-15 | GPL-3.0 | 活跃，通用 reject/direct/proxy/private 等文本规则；无 AI 专类。 |
| [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) | 10,159 | 2026-12-16 | MIT | AI 分类源数据仓库，需要编译/转换；MetaCubeX 已提供成品。 |
| [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) | 36,707 | 2026-12-15 | 内核 GPL-3.0 | 官方内核，稳定版 `v1.19.35`；原生 `rule-providers` MRS 与 `url-test` `tolerance` 迟滞切换。 |
| [tindy2013/subconverter](https://github.com/tindy2013/subconverter) | 17,133 | 2026-07-09 | GPL-3.0 | ACL4SSR `config.ini` 的消费者；最新 release 2024-04-08。其 `clash-domain:` / `clash-ipcidr:` 可直接读取 Clash payload YAML，因此可复用 MetaCubeX 规则。 |

### 3.1 AI 口径

- 海外聚合 `category-ai-!cn`：239 条，覆盖 OpenAI/Anthropic/Google Gemini/GitHub Copilot/xAI/Perplexity/Cursor/Windsurf/Poe/HuggingFace/Meta AI/Groq/Manus/ElevenLabs/JetBrains AI 以及 Mistral/Cohere/OpenRouter/Midjourney 等长尾；含少量非 AI 混入（Envato、ThemeForest、LivePerson 等），按“包含关系、覆盖优先”接受。
- 俄语区 `category-ai-ru`：14 条。
- Apple Intelligence `apple-intelligence`：5 条，作为**单独一条规则**纳入 AI（不混在俄语/海外聚合内）。
- 国内 AI `category-ai-cn` 等不启用：DeepSeek、豆包、Kimi、通义、智谱等走国内正常流量。
- 注意：`category-ai-!cn` 还含 `kimi.ai`、`qwen.ai`、`coze.com`、`trae.ai` 等中国厂商国际域名，按上游海外口径保留；如需走正常流量可在 AI 规则前显式排除。

### 3.2 AI 周边（原 AI-EDGE）

- **AI 自有/专属周边**（认证、API、CDN、静态资源、RPC、预览域、部分遥测）已包含在海外聚合内，随 AI 走。
- **共享人机校验/登录辅助**不并入上游聚合，但**直接作为 AI 规则目标，不再单列 AI-EDGE 策略组**：
  - hCaptcha：上游 `hcaptcha.yaml`（3 条）；
  - `challenges.cloudflare.com`；
  - OpenAI 企业 SSO 使用的 WorkOS 精确主机：`cdn.workos.com`、`forwarder.workos.com`、`frontend-apps-multi-region.workos.com`、`images.workoscdn.com`、`setup.workos.com`、`workos.imgix.net`。
- 这些规则与 AI 使用同一个 `🤖 AI` 手动固定节点，避免出口不一致导致验证循环。
- Stripe/Intercom 作为注释可选，默认走普通流量；reCAPTCHA 与 `www.google.com` 同域，HTTPS 无法只按 `/recaptcha` 分流，默认不纳入。

---

## 四、最终方案

### 4.1 顶层策略组（9 个，图标清晰）+ 24 个嵌套子池

| 图标策略组 | 类型 | 成员/行为 |
| --- | --- | --- |
| `🚀 节点选择` | select | `[♻️ 自动选择, 全部 24 个地区/类型子池, DIRECT]`；默认出口选择器，默认自动选择 |
| `♻️ 自动选择` | url-test | 全部普通节点（排除 WireGuard 与香港），interval 300s、timeout 5s、tolerance 600ms；当前节点不可用或明显慢超过 600ms 才切换 |
| `🤖 AI` | select | 在 11 个明确地区的「地区-家宽」隐藏/嵌套子池中手选；池内在同地区同家宽节点间按 600ms 迟滞 url-test 切换，不跨地区；AI + 原 AI-EDGE 规则均指向本组 |
| `🌍 国外非AI` | select | `[🚀 节点选择, ♻️ 自动选择, DIRECT]`；承接可识别的国外非 AI 流量（MetaCubeX `geolocation-!cn`） |
| `🏠 HomeWireGuard` | select | 名称含 WireGuard/WG 的个人节点 |
| `🇺🇸 美国专属` | select | 内部选 `🇺🇸 美国-家宽` / `🇺🇸 美国-非家宽` 两个子池；用于 Google Voice 等 |
| `🇨🇳 国内直连` | select | `DIRECT`；国内域名 + 国内 IP |
| `🛑 广告拦截` | select | `[REJECT, DIRECT]`；广告默认拦截，可手选直连 |
| `🐟 漏网之鱼` | select | `[🚀 节点选择, ♻️ 自动选择, DIRECT]`；最终兜底，默认跟随 `🚀 节点选择` |

**不再平铺展示**：`PROXY`、`AI-EDGE`、`测速`、`*-家宽`、`*-非家宽` 等不再作为顶层策略组；24 个子池只嵌套在上层选择器中（原生模板 `hidden: true`；config.ini 受转换器限制仍会列出池）。

**子池（24 个，原生 `hidden: true` / config.ini 嵌套但可见）**：美国/日本/新加坡/英国/加拿大/澳大利亚/德国/法国/荷兰/韩国/台湾/其他 × 家宽/非家宽，全部为 `url-test`（180s、600ms 迟滞）。`🌏 其他-家宽` 只在 `🚀 节点选择` 中可选，不进入 `AI`；香港不设池，WireGuard 不进入任何子池。

### 4.2 规则大类（首条命中）

1. **海外 AI** → `🤖 AI`：`ai-overseas`、`ai-ru`、`ai-apple-intelligence` + hCaptcha/Cloudflare/WorkOS 共享校验；
2. **广告拦截** → `🛑 广告拦截`：`category-ads-all`；
3. **个人/特殊**：
   - HomeWireGuard 内网规则来自 `rule/WireGuard.list`（`no-resolve`），配置只引用文件 → `🏠 HomeWireGuard`；
   - 自建 `pitfallok.xyz` → 直接写 `DIRECT`；
   - 美国专属规则来自 `rule/USAexclusive.list`（`voice.google.com`），配置只引用文件 → `🇺🇸 美国专属`；
   - 基础内网 `private` → 直接写 `DIRECT`；
4. **国内直连** → `🇨🇳 国内直连`：国内域名 + 国内 IP；
5. **国外非 AI** → `🌍 国外非AI`：MetaCubeX `geolocation-!cn`（约 27,278 条非中国站点/服务），位于国内直连之后、最终兜底之前；AI、广告、个人、国内已在前面的规则先行命中。
6. **漏网之鱼** → `🐟 漏网之鱼`（默认 `🚀 节点选择`，其默认 `♻️ 自动选择`）。

### 4.3 节点规则

- 自动选择与 AI 均排除：`wireguard`/`WG`、`香港`/`港`/`🇭🇰`/`HK`/`Hong Kong`/`HongKong`。
- 24 个子池按「11 个明确地区 + 其他」×「家宽 / 非家宽」划分；家宽取名称含家宽关键字，非家宽为同地区中不含关键字的节点。`🚀 节点选择` 可手选全部 24 个池，`🤖 AI` 只列 11 个明确地区的家宽池，`🇺🇸 美国专属` 只列美国家宽/非家宽两个池；若订阅命名不同，补充对应池正则即可。
- 600ms 迟滞依据 Mihomo v1.19.35 `adapter/outboundgroup/urltest.go`：仅当前节点不存在/不存活，或 `当前延迟 > 池内最快延迟 + tolerance` 时才切换。`♻️ 自动选择` 使用 `timeout: 5000ms`、`expected-status: 204`、`lazy: true`、`max-failed-times: 2`。
- AI 先手动固定一个地区-家宽池，池内在同地区同家宽节点间按 600ms 迟滞 url-test 自动切换；不会自动跨地区。若整个池不可用，需要手动在 AI 组改选其它地区-家宽池。

### 4.4 `config.ini`（subconverter）同步实现

- 9 个顶层策略组按成熟 ACL4SSR 风格命名与图标，顺序：`🚀 节点选择 → ♻️ 自动选择 → 🤖 AI → 🌍 国外非AI → 🏠 HomeWireGuard → 🇺🇸 美国专属 → 🇨🇳 国内直连 → 🛑 广告拦截 → 🐟 漏网之鱼`；另有 24 个 url-test 子池。
- 规则来源：
  - `clash-domain:` MetaCubeX YAML：`category-ai-!cn`、`category-ai-ru`、`apple-intelligence`、`hcaptcha`、`category-ads-all`、`private`、`geolocation-!cn`（国外非 AI）；
  - `clash-ipcidr:` MetaCubeX YAML：`private`、`geoip/cn`；
  - 国内域名：ACL4SSR `ChinaDomain.list`（734 条，轻量稳定；MetaCubeX 的 11 万条 `cn.yaml` 实测在 subconverter 默认下载超时下会偶发失败，故该链路不用它）；
  - HomeWireGuard 与美国专属具体规则分别引用仓库文件 `rule/WireGuard.list`、`rule/USAexclusive.list`；AI 共享校验为内联 `[]` 规则；末尾 `ruleset=🐟 漏网之鱼,[]FINAL` 生成 `MATCH,🐟 漏网之鱼`。
- 与原生模板差异：
  - subconverter 不支持 `hidden`，转换结果里 24 个子池会作为策略组出现（9 顶层 + 24 池 = 33 个 `proxy-groups` 项），但上层选择器已嵌套引用它们；要真正隐藏子池需使用原生模板；
  - subconverter 输出的 IP 规则不带 `no-resolve`；输出的 url-test 组只保留其支持的 `interval`/`tolerance` 字段，`expected-status`/`lazy`/`max-failed-times` 等原生细项不经过转换器。

### 4.5 Sub-Store 托管版（推荐，已部署）

- 仓库新增 `mihomo/substore-profile.yaml`：由 `mihomo/config.example.yaml` 派生，删除 `proxy-providers` 占位段；`♻️ 自动选择`、`🏠 HomeWireGuard`、24 个隐藏子池改用 `include-all-proxies: true`，其余 9 个顶层组、规则集、`rule/*.list` 引用与原生直连版一致。
- Armbian 上的 Sub-Store（Docker `xream/sub-store:latest`，后端 `2.44.52`）中创建文件：
  - name=`ruleClash`，displayName=`ruleClash 原生配置`，type=`mihomoConfig`，sourceType=`remote`，`noCache=true`，`includeUnsupportedProxy=true`；
  - 远程模板 URL：经 `gh-proxy.org` 指向仓库 `mihomo/substore-profile.yaml`（Sub-Store 内置下载器直连 GitHub raw 会 8s 超时，经 gh-proxy 正常）；
  - 操作符：`Add Proxies From Subscription Operator`，`sourceType=collection`、`sourceName=clash`、`includeUnsupportedProxy=true`、`position=replace`。
- 客户端输出链接：`<SUB_STORE_BASE>/api/file/ruleClash?noCache=true`（`SUB_STORE_BASE` 含 API 密钥路径，属于机密；模板本身公开无密钥）。
- 规则唯一来源仍是仓库：修改模板或 `rule/*.list` 并推送后，Sub-Store 下次拉取远程模板/或客户端刷新即生效；节点来自 Sub-Store 内部 `clash` 组合。
- 升级时发现旧 compose 挂载 `./data:/opt/app/data/subStore` 为空目录，真实数据位于容器可写层；已从旧容器复制 `root.json`、`sub-store.json` 到宿主机 `data/`，把挂载改为 `./data:/opt/app/data` 并重建容器。旧容器数据完整备份在 `/volume1/docker/subStore/backup-20261216-202537/`，旧镜像已标记 `xream/sub-store:rollback-20251207`。

---

## 五、验证结果

### 5.1 原生 Mihomo

- `mihomo -t` 静态校验通过。
- 28 个模拟节点：11 个明确地区各 1 家宽 + 1 非家宽、2 个香港节点、2 个其他地区节点（土耳其-家宽、印度-机房）、2 个 WireGuard 节点。
- 运行时结构断言通过：
  - 9 个顶层组 + 24 个子池；24 个子池均 `hidden: true` 且为 URLTest，无 `AI-EDGE`、`PROXY`、自建直连组；
  - `🚀 节点选择` 选项 = `[♻️ 自动选择, 24 个子池, DIRECT]`；`♻️ 自动选择` 为 URLTest，包含 24 个普通节点，排除 2 个香港 + 2 个 WireGuard；
  - `🤖 AI` 为 Selector，只含 11 个明确地区家宽池（不含 `🌏 其他-家宽`），默认 `🇺🇸 美国-家宽`；
  - `🇺🇸 美国专属=[🇺🇸 美国-家宽, 🇺🇸 美国-非家宽]`；
  - `🌍 国外非AI`、`🐟 漏网之鱼` 均为 `[🚀 节点选择, ♻️ 自动选择, DIRECT]`；
  - 11 个地区各 `家宽=[家宽节点]`、`非家宽=[非家宽节点]`；`其他-家宽=[土耳其-家宽-01]`、`其他-非家宽=[印度-机房-01]`；香港节点不出现在任何池中；
  - `🏠 HomeWireGuard=[WireGuard-Home, WireGuard-US]`；`🇨🇳 国内直连=[DIRECT]`；`🛑 广告拦截=[REJECT, DIRECT]`。
- 规则集加载：12/12 成功，其中 `foreign-nonai`（`geolocation-!cn`）27,278 条，本地文件规则集 `local-homewg=2`、`local-us=1`（分别来自 `rule/WireGuard.list`、`rule/USAexclusive.list`）。
- 82/82 条路由分类断言在引入隐藏池前已通过；隐藏池只改变 `🚀 节点选择`/`🤖 AI`/`🇺🇸 美国专属` 的内部候选（由原始节点变为同组池，最终仍解析到同一节点），规则目标未变。本轮已验证嵌套结构与解析结果（如 `🤖 AI.now=🇺🇸 美国-家宽`、`🇺🇸 美国专属.now=🇺🇸 美国-家宽`）。
- 代表性日志：
  - `api.openai.com` → `RuleSet(ai-overseas) using 🤖 AI[美国-家宽-01]`
  - `hcaptcha.com` → `RuleSet(edge-hcaptcha) using 🤖 AI[美国-家宽-01]`
  - `api.deepseek.com` → `RuleSet(cn-site) using 🇨🇳 国内直连[DIRECT]`
  - `10.13.13.5` → `RuleSet(local-homewg) using 🏠 HomeWireGuard[WireGuard-Home]`（规则来自 `rule/WireGuard.list`）
  - `voice.google.com` → `RuleSet(local-us) using 🇺🇸 美国专属[美国-家宽-01]`（规则来自 `rule/USAexclusive.list`）
  - `github.com` → `RuleSet(foreign-nonai) using 🌍 国外非AI[美国-家宽-01]`
  - `www.google.com` → `RuleSet(foreign-nonai) using 🌍 国外非AI[美国-家宽-01]`
  - `example.com` → `Match using 🐟 漏网之鱼[美国-家宽-01]`

### 5.2 config.ini / subconverter

- subconverter `v0.9.0` 本地读取新 `config.ini`，对 28 个模拟节点生成 Clash YAML 成功；无 warnings/errors，约 0.1–2s，输出 33 个 `proxy-groups` 项（9 顶层 + 24 池）、34,701 条规则，生成文件约 1.74MB。
- 生成结果结构断言：
  - 9 个顶层组顺序与名称符合预期；24 个子池均为 url-test、tolerance 600；无 AI-EDGE、PROXY、自建直连组；subconverter 不输出 `hidden`，因此子池在转换结果中可见；
  - `🚀 节点选择` 直接选项含全部 24 个子池名；`🇺🇸 美国专属=[🇺🇸 美国-家宽, 🇺🇸 美国-非家宽]`；
  - `🤖 AI` 为 select，只列 11 个明确地区家宽池；`🌏 其他-家宽` 不进入 AI；
  - `♻️ 自动选择` 为 url-test，恰好 24 个普通节点、interval 300、tolerance 600，排除香港与 WireGuard；
  - `🌍 国外非AI`、`🐟 漏网之鱼` 均为 `[🚀 节点选择, ♻️ 自动选择, DIRECT]`；
  - 规则首条为 AI 域名；hCaptcha/OpenAI/Cloudflare/WorkOS 目标均为 `🤖 AI`；广告目标 `🛑 广告拦截`；个人/国内目标正确；`🌍 国外非AI` 27,278 条；末条 `MATCH,🐟 漏网之鱼`；
  - 目标分布：`🤖 AI` 268、`🛑 广告拦截` 916、`🏠 HomeWireGuard` 2、`DIRECT`（自建+private 直连）161、`🇺🇸 美国专属` 1、`🇨🇳 国内直连` 6,074、`🌍 国外非AI` 27,278、`🐟 漏网之鱼` 1；
  - 所有规则目标都存在对应策略组或内建策略。
- 生成的 YAML 通过 Mihomo `-t` 校验。

### 5.3 Sub-Store 托管版 + Armbian 部署

- 升级前备份校验：`root.json`、`sub-store.json`、`root_1783610467571.json` 的 SHA-256 全部 OK；旧镜像回滚标签可用。
- 升级后容器 `xream/sub-store:latest`（后端 `2.44.52`）运行正常；API 校验 4 个单条订阅、1 个组合订阅均保留；`clash` 组合输出仍为 203 个节点，其中 WireGuard 1 个（`🏡 回家 WireGuard`，字段含 `private-key/public-key/pre-shared-key/ip/ipv6/mtu/udp/remote-dns-resolve/dialer-proxy` 等）。
- Sub-Store 文件 `ruleClash` 创建/校验通过：真实请求 `/api/file/ruleClash?noCache=true` 返回 HTTP 200、约 96KB 的完整 YAML：
  - 顶层键包含 `proxies`、`proxy-groups`、`rule-providers`、`rules`、`dns` 等，无 `proxy-providers` 占位；
  - `proxies` 203 个节点（hysteria2 43、vless 71、anytls 28、trojan 60、wireguard 1）；
  - `proxy-groups` 33 项（9 顶层 + 24 `hidden: true` 子池），26 处 `include-all-proxies: true`；
  - 12 个 `rule-providers`、21 条规则引用，末条 `MATCH,🐟 漏网之鱼`；
  - 生成配置通过 Mihomo `v1.19.35 -t`。
- 为避免真实流量打到节点，运行时用合成节点 + 缓存规则源验证 Sub-Store 模板变体：12/12 rule-providers 加载（条数与上游一致：ads 916、ai-overseas 239、ai-ru 14、apple-intelligence 5、hcaptcha 3、cn-site 110177、cn-ip 5431、foreign-nonai 27278、private-site 132、private-ip 28、local-homewg 2、local-us 1）；`include-all-proxies` 成功消费注入的顶层节点；9 个顶层组 + 24 个隐藏 URLTest 子池结构、AI 11 个家宽池、美国专属两个美国池、HomeWireGuard 仅匹配 WireGuard、自动选择排除香港/WG 均通过。`♻️ 自动选择` 成员经 Mihomo 排序，成员集合与 24 个普通节点一致。
- 验证期间曾遇到 `gh-proxy.org` 对并发规则 MRS 拉取短时返回 EOF；单次 curl 及使用已缓存规则源均正常，属于镜像网络波动，重试/客户端刷新即可。

### 5.4 未验证/边界

- 未使用你的真实订阅、真实 sub.v1.mk 服务与真实节点跑端到端；实际节点命名/地区/家宽分类覆盖率与真实代理连通性需在真实订阅确认。
- 上游为滚动数据，条数与规则内容可能变化。

---

## 六、迁移与清理

1. 现有 subconverter 订阅直接刷新/重新生成即可读取新 `config.ini`；若服务端有缓存，需清理或等待刷新。
2. 原生 Mihomo 用户复制 `mihomo/config.example.yaml` 为 `config.local.yaml` 并填订阅地址后导入。
3. 旧 `rule/*.list` 与 `itvlist.txt` 已不被引用，确认新配置稳定后可归档或删除。
4. 若 AI 节点名称不含家宽关键字，按实际命名补充 `🤖 AI` 的 filter/exclude-filter 或 config.ini 的 AI 正则。

---

## 七、已知边界与风险

- **AI 池内动态/跨地区手动**：`🤖 AI` 先手动固定地区-家宽池；池内可按 600ms 迟滞切换，但不会自动换到别的地区池，需要手动改选。`config.ini` 经 subconverter 转换时子池无法隐藏，是转换器能力限制，不是配置遗漏。
- **共享域误伤**：把 hCaptcha/Cloudflare Challenge 直接并入 AI 后，非 AI 站点使用这些校验时也会经 AI 当前固定节点；这是为“AI 登录/验证与 AI 同出口”采用的包含策略。
- **subconverter 限制**：输出 IP 规则无 `no-resolve`；转换器不输出 `expected-status`/`lazy`/`max-failed-times`，只保留 interval/tolerance。国内域名使用 734 条的 `ChinaDomain.list`，覆盖小于 MetaCubeX 的 11 万条列表，但由国内 IP 规则兜底且生成更稳定。
- **上游混入与漏项**：海外 AI 聚合含少量非 AI 域；同时可能漏掉部分新认证/附属域名（如 Cursor `accounts.spacexsi.com`、Copilot 部分区域域名、Devin 新域等）。必要时在 AI 规则顶部加精确主机或向上游提 PR。
- **第三方镜像**：默认 `gh-proxy.org` 为第三方通道，存在可用性与完整性风险；如网络允许可换官方 raw。
- **许可**：本仓库未声明自身许可证；MetaCubeX 为 GPL-3.0，ACL4SSR 为 CC-BY-SA-4.0，对外分发时请补充合适许可与署名。

---

## 八、主要来源

- 本仓库历史 `config.ini`、`rule/*.list`、`itvlist.txt`、GitHub API 元数据与提交记录。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`meta` 分支 `geo/geosite`、`geo/geoip`）及 README。
- [Mihomo 官方文档](https://wiki.metacubex.one/en/config/proxy-groups/)、[rule-providers](https://wiki.metacubex.one/en/config/rule-providers/)、[MetaCubeX/mihomo releases](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.35) 与 `v1.19.35` 源码 `adapter/outboundgroup/urltest.go`。

---

## 九、2026-12-31 补充：恢复 `🍎 苹果服务` 独立分组（默认直连）

- **问题**：12-16 重构只保留了 Apple Intelligence（5 条，指向 `🤖 AI`），普通 Apple 服务落入 `foreign-nonai → 🌍 国外非AI → 🚀 节点选择` 经代理。旧版默认 `DIRECT` 的 `🍎 苹果服务` 分组被移除后，开启 VPN 时 App Store、iCloud 等 Apple 服务出现不可用；实测本机日志中 `🚀 节点选择` 固定的新加坡非家宽池当日多次连接超时。
- **修复口径**：Apple 服务单独处理，**不并入 `🚀 节点选择`**：
  - 三条入口（`config.ini`、`mihomo/config.example.yaml`、`mihomo/substore-profile.yaml`）恢复独立顶层分组 `🍎 苹果服务`，类型 `select`，首项/默认 `DIRECT`，可按需手选 `🚀 节点选择` 或 `♻️ 自动选择`；
  - 规则使用 MetaCubeX 上游独立 geosite 分类 `apple`（1,669 条，native/Sub-Store 为 `apple.mrs`，`config.ini` 为 `clash-domain:.../apple.yaml`），排在 AI 与广告之后、个人/国内/国外规则之前；`apple-intelligence` 的 5 条仍由最前面的 AI 规则命中 `🤖 AI`，广告规则仍在 Apple 之前拦截 Apple 广告域名；
  - 顶层可见组从 9 个增至 10 个，隐藏子池仍为 24 个；`rule-providers` 从 12 个增至 13 个（新增 `apple`）；`rules` 从 21 条增至 22 条；`config.ini` 的 `proxy-groups` 从 33 项增至 34 项（10 顶层 + 24 子池，subconverter 不支持 hidden）。
- **上游调研（2026-12-31）**：MetaCubeX `meta-rules-dat` 的 `geo/geosite` 对 Apple 有独立细分：`apple`（1,669 条）、`apple-cn`（165）、`apple@cn`（305，`apple` 子集）、`apple@ads`（5，`apple` 子集）、`apple-intelligence`（5）、`apple-dev`（47）、`apple-music`（19）、`apple-pki`（8）、`apple-podcasts`（4）、`apple-tvplus`（8）、`apple-update`（21）、`icloud`（53，`apple` 子集）、`itunes`（102）。各分类均提供 `.yaml` / `.list` / `.mrs`。ACL4SSR 则有独立的 `Clash/Apple.list`。
- **选型理由**：选用 MetaCubeX 上游独立的 `apple` 分类而不是 ACL4SSR `Apple.list`：前者 1,669 条现代域名更完整，且与仓库其他规则同源（MRS/YAML 由同一 `meta` 分支滚动更新）；`icloud`（53 条）、`itunes`（102 条）全部被 `apple` 的 `+.apple.com` 等通配覆盖，`apple-cn` 仅多出已被 `.apple.com` 覆盖的精确项，`apple@ads` 的 5 条由更靠前的广告规则拦截；`apple-intelligence` 中 `apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com` 两条不在 `apple` 内，但已由最前面的 AI 规则捕获。旧版 ACL4SSR `Apple.list`（29 条，含 10 条 IP 段及 `akadns.net`、`appstore.com`）可作为备选换回。
- **验证**：
  - `mihomo v1.19.34 -t` 对两份模板均通过；
  - 临时 Mihomo 实例（独立端口、假节点走本机现有代理）加载 13/13 个 rule-providers：apple 1,669、ai-apple-intelligence 5、ai-overseas 257、ai-ru 14、ads 905、foreign-nonai 27020、cn-site 108686、cn-ip 5407、private-site 132、private-ip 28、edge-hcaptcha 3、local-homewg 2、local-us 1；
  - 实际请求路由：`apps.apple.com`、`www.icloud.com` → `RuleSet(apple)` → `🍎 苹果服务[DIRECT]`；`gspe1-ssl.ls.apple.com` → `RuleSet(ai-apple-intelligence)` → `🤖 AI`；`www.google.com` → `RuleSet(foreign-nonai)` → `🌍 国外非AI`；`advertising.apple.com` → `RuleSet(ads)` → `🛑 广告拦截[REJECT]`；
  - 备注：`gspe1-ssl.ls.apple.com` 直接 HTTP 探测会超时，这是该主机的正常表现，路由判定本身已命中 `🤖 AI`。
- **生效方式**：修改 `mihomo/substore-profile.yaml` 并推送到 GitHub 后，Sub-Store 在下一次客户端刷新订阅（`noCache=true`）时拉取新模板；`config.ini` 链路需刷新 subconverter 生成的订阅；原生模板需重新导入。
- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)、[Accademia/Clash_Configuration_Template](https://github.com/Accademia/Clash_Configuration_Template)、[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)、[Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)、[v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)、[tindy2013/subconverter](https://github.com/tindy2013/subconverter)。
- OpenAI/Claude/Gemini/Copilot/xAI/Perplexity/Devin 官方网络与 allowlist 文档（详见前期调研记录）。
