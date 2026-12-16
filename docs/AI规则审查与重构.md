# ruleClash 审查报告与 AI 优先规则重构

- 审查日期：2026-12-16（Asia/Shanghai）
- 审查基线：`main` 分支提交 `50ddec6`
- 运行时验证：官方 Mihomo `v1.19.35` Windows amd64 兼容版（release 发布于 2026-12-12）
- 需求口径（经确认，并在后续轮次持续修订）：**规则大类尽量少；AI 组主要处理海外 AI，国内 AI 走正常流量；Apple Intelligence 可单独一条纳入；AI 采用包含关系、覆盖优先；AI 周边共享校验要处理；节点按“地区 × 是否家宽”划分，再交给 AI 手选地区；动态切换采用迟滞策略——仅当前节点不可用或明显更差才换，稍快不换；`PROXY` 本身即自动选择组；漏网之鱼走默认出口。**

---

## 一、结论摘要

1. **旧配置的核心问题不是“规则太少”，而是 AI 既不够全，也不在优先级上。**
   - `LLMServer.list` 实际只有 4 条；其中 `DOMAIN-KEYWORD,googleapis` 过宽、`DOMAIN-KEYWORD,claude` 靠子串碰运气，同时缺 OpenAI 独立出口、GitHub Copilot、Cursor、xAI/Grok、HuggingFace、Poe、Meta AI 等大量服务。
   - 旧配置中 `nodeSelect.list` 在 AI 规则之前（`config.ini:17` 早于 `config.ini:19`），其中 `DOMAIN-KEYWORD,chatgpt`、`DOMAIN-KEYWORD,openai`（`rule/nodeSelect.list:440-441`）会把 OpenAI/ChatGPT 先路由到普通「🔰 节点选择」组，根本到不了「💬 AI」组。
   - 旧配置 AI 组排在微软、广告、国外媒体、国内媒体、电报、节点选择、苹果之后；将来即使补全 AI 列表，只要域名先被前面的宽规则捕获，仍不会进 AI 组。
2. **旧配置手工维护量偏大，且已有明显漂移和冗余。** 本地被引用的 8 个列表共 677 条规则，其中公开服务列表占大头；另有 3 个列表共 865 条规则和 448 行 IPTV 源完全未被引用。旧 `domesticMedia`、`globalReject`、`globalMedia` 与上游高度重叠，继续自维护只会持续分叉。
3. **热门不等于仍可依赖。** 截至审查日，`blackmatrix7/ios_rule_script` 已被归档，AI 规则文件多数停留在 2025-06；`ACL4SSR/ACL4SSR` 仍活跃，但属于旧 subconverter 外部配置生态。最适合原生 Mihomo 的活跃规则源是 `MetaCubeX/meta-rules-dat` 的 `meta` 分支。第二轮按“海外 AI + 独立 Apple Intelligence、国内 AI 走正常流量”收敛后，默认 AI 并集为 **258 条**（海外聚合 239 + 俄语区 14 + Apple Intelligence 5）；国内 AI 聚合 131 条不再启用。
4. **已交付新方案**：原生模板 [`mihomo/config.example.yaml`](../mihomo/config.example.yaml) + 同步重写的现有订阅转换配置 [`config.ini`](../config.ini)：
   - 使用原生 `rule-providers`（MRS），海外 AI 规则最先匹配：`ai-overseas`（239）→ `AI`、`ai-ru`（14）→ `AI`，Apple Intelligence 作为单独规则 `ai-apple-intelligence`（5）→ `AI`；
   - **国内 AI 不设 AI 规则**：DeepSeek、豆包、Kimi、通义、智谱等继续向下走正常流量，实测由 `cn-site` 直连；
   - **AI 周边分两类**：AI 自有/专属认证、CDN、API 等已多含于上游海外聚合；hCaptcha、Cloudflare Challenge、OpenAI 使用的 WorkOS 精确主机等跨行业共享校验交给独立的 `AI-EDGE` 组，默认跟随 `AI` 出口，可一键改回 `PROXY`/`DIRECT`；
   - **规则大类收敛为 4 类 + 默认出口**：海外 AI（含共享周边）、广告拦截、个人/特殊（含 HomeWireGuard、自建直连、美国站点、基础内网）、国内直连（域名 + IP 同一类）；漏网之鱼不是单独类别，统一走默认出口组 `PROXY`；
   - **节点按地区 × 是否家宽划分 24 个池**：参考上游 ACL4SSR 常见地区并扩充为美国/日本/新加坡/英国/加拿大/澳大利亚/德国/法国/荷兰/韩国/台湾/其他 共 12 区 × 家宽/非家宽；**香港节点整体剔除**（PROXY、所有地区池含其他池、AI 均不接收）；池内 `url-test` + `tolerance: 600ms` 迟滞，仅节点不可用或池内最优快超过 600ms 才切换；
   - **AI 只从 11 个明确地区的「地区-家宽」池中手选**：`AI` 为 select，不包含 `PROXY`/`DIRECT`/非家宽池，也不包含混合多国的 `其他-家宽`，不会跨地区自动漂移；`AI-EDGE` 默认跟随 `AI`；
   - **`PROXY` 本身改为自动选择组**（`url-test`），覆盖全部普通节点并排除 WireGuard，`tolerance: 600ms`；不再单设重复的「测速」组，也没有候选菜单。漏网之鱼直接由 `PROXY` 自动选节点，不再能改成某个地区池或 `DIRECT`；
   - 广告、内网、国内域名、国内 IP 复用上游；本地保留 HomeWireGuard、自建站点、Google Voice 等 4 条个人规则，加 7 条显式共享校验主机 + 1 个上游 hCaptcha 规则集；
   - 已通过官方内核配置校验、节点池结构断言（24 个地区/家宽池成员正确、AI 仅含 11 个明确地区的家宽池、香港节点不出现在任何组）与 **82/82** 条路由分类断言（AI 36/36、国内正常流量 9/9、AI-EDGE 10/10）。
   - **`config.ini` 已同步重写**：现有 ACL4SSR/subconverter 链路不再读取旧的 nodeSelect/微软/媒体等规则，改用 MetaCubeX YAML（`clash-domain`/`clash-ipcidr`）+ ACL4SSR ChinaDomain，并生成同口径的 `PROXY`/`AI`/`AI-EDGE`/`HomeWireGuard`/`US` 与 24 个节点池；已用 subconverter `v0.9.0` 本地生成并校验，详见 4.7。
5. **旧的手工规则文件未删除**：`rule/*.list` 与 `itvlist.txt` 保留作回滚，但已不被新 `config.ini` 引用；`config.ini` 本身已重写生效。

---

## 二、现状审查

### 2.1 文件与引用关系

| 文件 | 有效规则行 | 是否被 `config.ini` 引用 | 审查结论 |
| --- | ---: | --- | --- |
| `rule/WireGuard.list` | 2 | 是 → 🏠 WireGuard | 个人内网，保留 |
| `rule/globalDirect.list` | 149 | 是 → 🎯 全球直连 | 公网/通用直连与个人偏好混杂，应拆分 |
| `rule/microsoft.list` | 76 | 是 → Ⓜ️ 微软服务 | 公开列表，与成熟上游重复，应复用上游 |
| `rule/nodeSelect.list` | 443 | 是 → 🔰 节点选择 | 手工维护的通用公开大列表，漂移风险最高 |
| `rule/LLMServer.list` | 4 | 是 → 💬 AI | 覆盖严重不足，且有宽关键字误伤 |
| `rule/USAexclusive.list` | 1 | 是 → 🇺🇸 美国专属 | 特殊出口（Google Voice），保留为个人覆盖 |
| `rule/schoolServer.list` | 1 | 是 → 🏫 学校 | `DOMAIN-KEYWORD,zju`，而学校组仅 DIRECT；与前面已有 zju/国内直连实质重复 |
| `rule/escapee.list` | 1 | 是 → 🐟 漏网之鱼 | `MATCH` 兜底占位 |
| `rule/domesticMedia.list` | 45 | **否** | 未引用；与上游 ChinaMedia 共享 38/45 条，另有旧 USER-AGENT |
| `rule/globalMedia.list` | 229 | **否** | 未引用；与上游 ProxyMedia 共享 159/227 个归一化规则，且有 2 组精确重复 |
| `rule/globalReject.list` | 591 | **否** | 未引用；与上游 BanAD 共享 586/591 条，几乎是过期副本 |
| `itvlist.txt` | 448 行 | **否** | 与本项目规则无关的明文 HTTP IPTV 源，建议移出仓库 |

- 被引用本地列表合计 **677 条**；未引用本地 `.list` 合计 **865 条**；`itvlist.txt` 另有 **448 行**。
- 旧配置还引用 5 个 ACL4SSR 上游文件，审查日快照有效行数：BanAD 589、ProxyMedia 310、ChinaMedia 39、Telegram 13、Apple 29，合计 **980 条**。旧方案实际加载约 1657 条、14 个策略组、13 个 ruleset。
- 旧配置所有 ruleset 都经 `gh-proxy.org` 拉取；审查日抽查 5 个 ACL4SSR 文件，经该代理与官方 raw 下载内容的 SHA-256 一致。但 `master` 为浮动分支，无锁定/校验，代理本身也是额外信任依赖。

### 2.2 关键问题

#### A. AI 覆盖与优先级（高）

- `rule/LLMServer.list:1` `DOMAIN-KEYWORD,googleapis`：`DOMAIN-KEYWORD` 是主机名子串匹配，会命中 `fonts.googleapis.com`、`maps.googleapis.com`、`oauth2.googleapis.com`、`storage.googleapis.com`、`youtube.googleapis.com` 等全部 Google API（以及含该子串的第三方域名），把它们送进 AI 组；并非 AI 专属。
- `rule/LLMServer.list:2` `DOMAIN-KEYWORD,claude`：能命中 `claude.ai`，但也会命中 `notclaude.com`、`claude-monet.example.com` 等任意包含 `claude` 的域名，属于不可控的宽匹配。
- `rule/LLMServer.list:3-4` 仅 `gemini.google.com`、`perplexity.ai` 两条后缀规则；缺少 Gemini 的 `aistudio.google.com`、`generativelanguage.googleapis.com`、`deepmind.google`、NotebookLM 等关键主机，也缺 Claude 的 `anthropic.com`、`claudeusercontent.com`、`claude.com` 等。
- OpenAI/ChatGPT 在旧配置中不是没有规则，而是被 `nodeSelect.list:440-441` 的宽关键字提前截走到普通节点组；`nodeSelect.list:272` 的 `gemini.com` 同样早于 AI 组且指向普通组。`nodeSelect.list` 其余 400 多条与 AI 无关，却决定了 OpenAI 的最终出口。
- 缺少 GitHub Copilot、Cursor、Windsurf/Devin、xAI/Grok、HuggingFace、Poe、Meta AI、Groq、ElevenLabs、Manus 等；官方文档明确这些服务还依赖认证、RPC、CDN、更新、遥测等大量附属主机，单写网页主域远远不够。
- 旧 AI 组排在多个大类之后，规则顺序不具备“AI 优先”的结构保证。

#### B. 维护负担与漂移（高）

- 本地 8 个被引用文件中 677 条规则主要由公开列表组成：`nodeSelect.list` 443 条、`microsoft.list` 76 条等。这些列表本应由社区持续维护，放在个人仓库只会逐渐过时。
- 3 个未引用文件 865 条规则没有消费者，却继续造成“仓库里已经覆盖”的错觉。例如 `globalReject.list` 与上游 BanAD 只剩 5 条差异，`domesticMedia.list` 只比 ChinaMedia 多 7 条旧 USER-AGENT 规则。
- 旧配置依赖 ACL4SSR `config.ini` → subconverter 的转换链。上游 ACL4SSR 仍活跃（提交至 2026-12-11，Actions 到 2026-12-15 仍成功），但它与 subconverter 属于旧生态；`tindy2013/subconverter` 最新 release 仍是 2024-04-08（仓库最近提交到 2026-07）。保留兼容可以，不宜继续把它作为规则扩展的主战场。

#### C. 规则顺序、冗余与可移植性（中）

- `globalDirect.list:133` 的 `GEOIP,CN` 之后仍有 25 行域名/IP 直连规则（134-158）；其中多数国内站点已会先被 GEOIP 命中，后续规则的作用依赖解析结果，维护者很难直观判断是否生效。
- `DOMAIN-SUFFIX,pc.pitfallok.xyz`（`globalDirect.list:153`）已被同文件下一条 `DOMAIN-SUFFIX,pitfallok.xyz` 包含；`schoolServer.list:1` 的 `DOMAIN-KEYWORD,zju` 落在已有 `zju.edu.cn` 直连与学校组仅 DIRECT 的背景下，基本无实际分流价值。
- 被引用本地列表有 **21 条** IP 规则缺少 `no-resolve`（`nodeSelect.list` 18 条、`globalDirect.list` 3 条，如 `182.254.116.0/24`）。这不是语法错误，但在域名请求依次匹配这些 IP 规则时会触发额外 DNS 解析，增加延迟并可能造成解析泄露。
- `🇺🇸 美国专属` 仅按 `.*美国.*`、`🏠 WireGuard` 仅按 `.*WireGuard.*` 筛节点。若订阅节点改名/新增机场不带对应字样，组可能无可用成员；这是对订阅命名的隐式耦合。
- 旧配置无 `.gitignore`，本地订阅转换配置若含节点信息容易误提交；新方案已补充忽略规则。

#### D. 供应链与许可（中）

- 旧方案所有规则都经第三方 `gh-proxy.org` 和上游浮动 `master` 拉取，没有版本锁定或校验；可用性和完整性都依赖第三方。
- 本仓库 GitHub API 返回 `license: null`；上游 ACL4SSR 为 CC-BY-SA-4.0，MetaCubeX 为 GPL-3.0，blackmatrix7 为 GPL-2.0，v2fly 数据为 MIT。复制/再分发上游规则时应保留署名并遵守相应许可；新方案只远程引用、不在本仓库复制规则数据，并在 README/模板标注来源。

#### E. 范围卫生与安全（中）

- `itvlist.txt` 是 448 行明文 HTTP 直播源地址（含 `key=` 等查询参数），未被配置引用、与 Clash 规则无关；公开 IPTV 源存在可用性、版权、中间人注入与隐私风险，也增加仓库噪音。
- 仓库说明原仅 3 行，未说明用途、订阅使用方式、定制边界与旧文件状态，接手/回顾成本高。已重写 README 并保留旧文件说明。

---

## 三、开源规则生态核验

数据来自 2026-12-16 实时 GitHub API、raw 内容、Actions/release 信息与官方文档；stars 为当日快照，会随时间变化。

| 项目 | Stars | 最近 push（UTC） | 许可证 | 审查日状态与判断 |
| --- | ---: | --- | --- | --- |
| [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | 7,077 | 2026-12-11 | CC-BY-SA-4.0 | **活跃**；含大量传统 `.list`、规则 YAML/MRS 及 subconverter `.ini`。旧生态，README 与实际目录已漂移，宽规则较多；仅保留兼容，不作新核心。 |
| [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | 28,797 | 2026-10-27 | GPL-2.0 | **已归档（只读）**；虽有 OpenAI/Claude/Gemini/Copilot 等目录，但相关文件多停在 2025-06，最旧到 2024-02。不能因 stars 最高就选为长期主源。 |
| [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) | 5,882 | 2026-12-16 | GPL-3.0 | **活跃，选为主源**；`meta` 分支 tip `fa9e75a7bee7`（2026-12-16 06:57 UTC）。`geo/geosite` 有 2,039 个分类、`geo/geoip` 有 261 个分类，各提供 `.yaml/.list/.mrs`；MRS 专为 Mihomo 优化。上游工作流连续成功。 |
| [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) | 29,760 | 2026-12-15 | GPL-3.0 | **活跃**；每日发布 14 个文本规则集（reject/direct/proxy/private/cncidr 等），适合通用规则；**无 AI 专类**，不用于本次 AI 分类。 |
| [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) | 21,230 | 2026-12-15 | GPL-3.0 | **活跃**；geosite/geoip 数据库与规则源，不是即插即用的 AI 分类 provider；MetaCubeX 的数据与其同源。 |
| [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) | 10,159 | 2026-12-16 | MIT | **活跃**；AI 分类的源数据仓库（含 `category-ai-!cn`、`category-ai-cn` 等），需编译/转换后才能给 Mihomo 用，MetaCubeX 已提供现成产物。 |
| [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) | 36,707 | 2026-12-15 | 内核 `Meta`/tag 为 GPL-3.0 | 官方内核，稳定版 `v1.19.35`（2026-12-12）。原生支持 `rule-providers` 的 `domain/ipcidr/classical` 与 `yaml/text/mrs`；其中 **MRS 仅支持 domain/ipcidr**。本次用其官方发布二进制做实测。 |
| [tindy2013/subconverter](https://github.com/tindy2013/subconverter) | 17,133 | 2026-07-09 | GPL-3.0 | 规则转换工具而非规则源；最新 release 2024-04-08，维护节奏偏慢。`config.ini` 的消费者；已同步重写 `config.ini` 以兼容现有订阅转换链路，原生模板不依赖它。 |

### 3.1 为什么选 MetaCubeX 的海外宽口径聚合集

- 上游 `meta` 分支提供：
  - `category-ai-!cn`：239 条，海外/国际 AI 大杂烩；
  - `category-ai-cn`：131 条，国内 AI（**第二轮起不启用**）；
  - `category-ai-ru`：14 条，俄语区 AI；
  - `apple-intelligence`：5 条，Apple Intelligence 中继/位置相关域；
  - 另有 `openai`、`anthropic`、`google-gemini`、`github-copilot`、`xai`、`perplexity`、`cursor`、`windsurf`、`poe`、`huggingface`、`meta-ai`、`groq`、`manus`、`elevenlabs`、`jetbrains-ai`、`deepseek`、`doubao` 等细分文件。
- 2026-12-16 对 YAML 原文核对：三个聚合集互不重叠，并集 **384 条**；对全部 20 个 AI 应用细分分类（含 `google-deepmind`、`bytedance-ai-!cn`、`xiaomi-ai`）的覆盖为 **100%**，例如 OpenAI 28/28、Anthropic 21/21、Gemini 58/58、GitHub Copilot 7/7、Cursor 5/5、Windsurf 4/4、DeepSeek 2/2、豆包 33/33。`category-ai-chat-!cn` 与 `category-ai-!cn` 当前内容完全相同，未重复引用。
- 额外发现上游独立分类 `apple-intelligence`（5 条：`apple-relay.apple.com`、`apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com`、`apple-relay.mask.apple-dns.net`、`gspe1-ssl.ls.apple.com`）不在三个聚合集内，已作为单独一条规则 `ai-apple-intelligence` 纳入。最终默认 AI 并集为海外 239 + 俄语区 14 + Apple 5 = **258 条**，互不重叠。
- 宽口径包还覆盖没有独立分类的长尾服务：Mistral、Cohere、OpenRouter、Midjourney、Perplexity 以外的大量 AI 工具等。这正是“覆盖优先、包含关系”的价值；若只用细分文件会漏掉它们。
- 代价已确认并被接受：聚合包含少量非 AI/泛 AI 域名，例如 Envato、ThemeForest、Envato Static、LivePerson/LivePSN、部分共享基础设施与遥测。**默认策略不再追求 AI-only 的洁癖，而是保证 AI 不漏、AI 优先。**
- **“海外”口径的边界**：`category-ai-!cn` 按上游定义为国际/非国内定向服务，其中仍含中国厂商的国际域名，如 `kimi.ai`、`moonshot.ai`、`qwen.ai`、`qwen.com`、`qwenlm.ai`、`qoder.com`、`minimax.io`、`coze.com`、`marscode.com`、`trae.ai`、`cici*.com`、`dola.com`、`manus.im` 等；其中 `kimi.ai`、`qwen.ai`、`qoder.com`、`minimax.io` 也在 `cn-site` 中，若不先归 AI 本会直连。当前按上游“海外”口径保留在 AI 组；如希望这些国际域名也完全按国内正常流量处理，应在 AI `RULE-SET` 之前显式排除（见第七节）。

### 3.2 默认 AI 覆盖范围（三个实际启用的 AI 规则集）

- **海外（239 条）**：OpenAI/ChatGPT、Anthropic/Claude（含 Claude Code 相关域名）、Google Gemini/AI Studio/DeepMind/NotebookLM/Antigravity/Jules、GitHub Copilot、xAI/Grok、Perplexity、Cursor、Windsurf/Codeium、Poe、HuggingFace、Meta AI、Groq、Manus、ElevenLabs、JetBrains AI、Mistral、Cohere、OpenRouter、Midjourney、Cline、OpenCode、OpenClaw、Cerebras、LangChain/Dify 等。
- **俄语区（14 条）**：Yandex Alice、GigaChat 相关域等。
- **Apple Intelligence（5 条）**：`apple-relay.*` 中继域名与 `gspe1-ssl.ls.apple.com`。
- **国内 AI（131 条，不纳入 AI 组）**：`category-ai-cn` 及 `deepseek`、`doubao` 等国内聚合不启用。DeepSeek、豆包、Kimi、通义/千问、智谱、腾讯元宝、讯飞星火、文心一言、MiniMax、百川、商汤等继续向下匹配，由 `cn-site` 直连或兜底；实测 9 个代表域名全部命中 `cn-site → DIRECT`。
- 说明：以上为上游聚合口径，不等于每个二级域名都经官方文档逐条确认；部分为 CDN/RPC/遥测观测域名。用户已确认包含关系与少量混入可接受。

### 3.3 AI 周边域名与人机校验怎么处理

AI 服务的“周边”并不是同一类，按是否 AI 专属分三层处理：

| 周边类型 | 典型域名 | 是否在 AI 组 | 处理方式 |
| --- | --- | --- | --- |
| AI 自有/专属周边（认证、API、CDN、静态资源、预览域、部分遥测） | `auth.openai.com`、`cdn.oaistatic.com`、`*.oaiusercontent.com`、`platform.claude.com`、`claudeusercontent.com`、`generativelanguage.googleapis.com`、`gemini.gstatic.com`、`copilot-proxy.githubusercontent.com`、`*.cursor.sh`、`*.perplexity.ai` 等 | 是 | 上游 `category-ai-!cn` 已收录，随 `AI` 组出口，无需本地维护。 |
| 跨行业共享的人机校验/登录辅助 | `hcaptcha.com`、`*.hcaptcha.com`、`botstop.com`、`challenges.cloudflare.com`、`cdn/frontend-apps-multi-region/setup.workos.com`、`forwarder.workos.com`、`images.workoscdn.com`、`workos.imgix.net` | 走独立 `AI-EDGE` 组，默认跟随 `AI` | hCaptcha 用上游 `geosite/hcaptcha`（3 条）；Cloudflare Challenge 与 WorkOS 用精确主机规则。`AI` 手选地区-家宽池后由池内迟滞切换选节点，`AI-EDGE` 跟随同一最终节点，避免出口不一致导致验证循环。可在策略组把 `AI-EDGE` 改为 `PROXY`/`DIRECT`。 |
| 其他共享域（支付、客服、通用验证码、Google 通用 API 等） | `js.stripe.com`、`api.stripe.com`、`widget.intercom.io`、`www.google.com/recaptcha`、`www.recaptcha.net`、`*.googleapis.com` 通用主机 | 默认否 | 走正常流量：普通情况下为 `PROXY`，广告规则命中则 `REJECT`，国内域直连。Stripe/Intercom 已在模板中作为注释可选，需要时再指向 `AI-EDGE`；reCAPTCHA 脚本常与 `www.google.com` 同域，HTTPS 只见主机名，不能为 `/recaptcha` 单独分流，因此不把整个 Google 拉进 AI。 |

- **为什么不全塞进 `AI`**：整个 `cloudflare.com`、`google.com`、`stripe.com` 承载大量非 AI 业务，整域归 AI 会把普通网站登录/支付/CDN 都切到 AI 节点；所以只对“明确被 AI 使用且影响核心连通/登录”的共享端点建了 `AI-EDGE`，而不是整域吞并。
- **为什么需要 `AI-EDGE`**：若 AI 选定地区-家宽池后走节点 X、普通流量走节点 Y，hCaptcha/Cloudflare 挑战从 Y 发出而 AI 会话在 X，容易触发额外的真人验证甚至登录循环。`AI-EDGE` 默认第一项是 `AI`，跟随 AI 组当前最终节点，正好解决这一致性问题。
- **`AI-EDGE` 的代价**：hCaptcha/Cloudflare Challenge 并非 AI 专属。给 AI 指定独立节点时，非 AI 网站的人机校验也会经该节点（若 `AI-EDGE=AI`）。用户可在策略组把 `AI-EDGE` 改为 `PROXY` 或 `DIRECT` 随时撤回，不需要改规则。
- **AI 自有规则并非 100% 官方 allowlist**：上游聚合还会收录部分共享遥测（如 OpenAI 的 Datadog RUM、Sentry 项目端点）——这些是 AI 使用的地址，按包含关系随 AI 走；OpenAI 官方清单中的 Stripe/Intercom/SendGrid 等通用支付/客服域未全部默认并入，避免过度影响其他应用。

---

## 四、新方案设计

### 4.1 分层与原则

| 规则大类（首条命中） | 内容 | 归属 | 维护方式 |
| --- | --- | --- | --- |
| 个人/自建 AI 站点 | 如自建 AI 网关（示例注释） | 本仓库 | 仅这些特殊站点手工加，且放最前 |
| 1. 海外 AI（含 Apple Intelligence 与共享周边） | `ai-overseas`、`ai-ru`、`ai-apple-intelligence`；共享校验到 `AI-EDGE` | 上游 MetaCubeX + 极少量本地共享校验 | 上游自动更新；AI 组从地区-家宽池手选 |
| 2. 广告拦截 | `ads` → `REJECT` | 上游 MetaCubeX | 自动更新 |
| 3. 个人/特殊（含内网） | `HomeWireGuard` 内网、自建站直连、Google Voice 美国出口、基础内网直连 | 本仓库个人规则 + 上游内网规则集 | 本地仅 4 条个人规则；内网不再单列大类 |
| 4. 国内直连 | `cn-site`（域名）+ `cn-ip`（IP）同属一类 | 上游 MetaCubeX | 自动更新；国内 AI 在此走正常流量 |
| 漏网之鱼（默认出口，非独立分流类别） | 其余全部 `MATCH → PROXY` | 新配置 | `PROXY` 本身为 url-test 自动选择（全部普通节点，迟滞 600ms） |

### 4.2 规则顺序（自上而下，首条命中）

```text
（如有）自建海外 AI 网关 → AI
RULE-SET ai-overseas            → AI       # 239
RULE-SET ai-ru                  → AI       # 14
RULE-SET ai-apple-intelligence  → AI       # 5（单独一条）
RULE-SET edge-hcaptcha          → AI-EDGE  # 3（共享校验）
DOMAIN challenges.cloudflare.com → AI-EDGE
DOMAIN cdn/workos 精确 6 个主机   → AI-EDGE
RULE-SET ads                    → REJECT
IP-CIDR 10.13.13.0/24           → HomeWireGuard, no-resolve
IP-CIDR6 fd42:42:42::/48        → HomeWireGuard, no-resolve
DOMAIN-SUFFIX pitfallok.xyz     → DIRECT
DOMAIN voice.google.com         → US
RULE-SET private-site           → DIRECT
RULE-SET private-ip             → DIRECT, no-resolve
RULE-SET cn-site                → DIRECT   # 国内 AI 在此正常直连
RULE-SET cn-ip                  → DIRECT, no-resolve
MATCH                           → PROXY    # 漏网之鱼 = 默认出口组
```

- **海外 AI 优先（包含关系）**：三个 AI `RULE-SET`（海外聚合、俄语区、Apple Intelligence）位于一切非 AI 规则之前。海外 AI 域名即使同时属于广告、内网、国内域名或后续规则，也先归 `AI`；Envato 等混入项也进 `AI`。
- **国内 AI 不拦截**：没有 `ai-cn` 规则，DeepSeek、豆包、Kimi、通义、智谱等直接继续向下匹配，正常由 `cn-site → DIRECT`，未收录的则走 `MATCH → PROXY`。这与“国内直接走正常流量”一致。
- **共享周边**：`AI-EDGE` 规则位于海外 AI 之后、广告/个人/国内之前；默认组选项第一项为 `AI`。共享校验不是独立大类，只是 AI 的跟随出口。Stripe/Intercom 等默认不启用，继续走普通流量。
- **大类更少**：广告、个人/特殊（含内网）、国内直连（域名+IP 同一类）。漏网之鱼不是单独类别，直接落默认出口 `PROXY`。
- **本地极简**：个人规则只有 4 条（2 条 HomeWireGuard、1 条自建域名、1 条 Google Voice）；额外仅 1 个上游 hCaptcha 规则集 + 7 条显式共享校验主机（1 条 Cloudflare + 6 条 WorkOS）。旧版 `nodeSelect.list`、`microsoft.list` 以及大量手工直连不再迁入。

### 4.3 策略组

| 组 | 类型 | 组成/行为 |
| --- | --- | --- |
| `PROXY` | url-test | 默认出口（漏网之鱼）**本身就是自动选择组**；覆盖全部普通节点（排除 WireGuard），不再有候选菜单。interval 300s、tolerance 600ms、timeout 5000ms、expected-status 204、max-failed-times 2、lazy |
| `AI` | select | 仅 11 个明确地区的家宽池：`美国-家宽`、`日本-家宽`、`新加坡-家宽`、`英国-家宽`、`加拿大-家宽`、`澳大利亚-家宽`、`德国-家宽`、`法国-家宽`、`荷兰-家宽`、`韩国-家宽`、`台湾-家宽`。不含 `其他-家宽`、香港、PROXY、DIRECT 或非家宽池；默认选第一个，手选持久化 |
| `AI-EDGE` | select | `AI`、`PROXY`、`DIRECT`；默认 `AI`，跟随 AI 最终节点；可手动改 PROXY/DIRECT |
| `HomeWireGuard` | select | 仅名称匹配 `wireguard` 或 `wg` 的节点（如 `WireGuard-Home`）；纯手选，默认第一个匹配节点 |
| `US` | select | 全部美国节点（家宽与非家宽均含，排除 WireGuard）；给 Google Voice 用，纯手选 |
| 24 个地区/类型池 | url-test | 池内动态切换，均带 `tolerance: 600ms` 等迟滞参数，详见 4.4 |

- `AI` 只选**地区-家宽池**，不直接选原始节点。例如选 `美国-家宽` 后，真正的出口节点由该池在美国家宽节点中按迟滞规则自动决定；不会因自动选择跳到日本家宽或美国家宽以外。
- `AI-EDGE` 默认第一项是组 `AI`，所以 hCaptcha/Cloudflare/WorkOS 与 AI 使用同一个最终节点；若不想让非 AI 站点的人机校验跟随 AI，在 `AI-EDGE` 改选 `PROXY`/`DIRECT` 即可。
- `PROXY` 现在是全量普通节点的自动选择组（`url-test`），不再单设重复的「测速」组，也不再有地区/类型池候选菜单。漏网之鱼直接使用 `PROXY` 自动选出的当前节点；普通流量可在不同地区间按延迟自动选择（这是普通流量的预期行为），AI 仍被限制在手动选定的地区-家宽池内。若普通流量需要固定某地区池，可自行把对应规则目标改为该池（或把 `PROXY` 改回 select）。
- `HomeWireGuard`/`US` 仅靠节点名筛选；若订阅命名不含关键字，组会为空（显示 COMPATIBLE 或候选不全），需调整对应 `filter`/`exclude-filter`。

### 4.4 节点池：地区 × 是否家宽与迟滞切换

地区池参考上游 `ACL4SSR/ACL4SSR` 多国配置的常见分组（台湾/日本/新加坡/美国/韩国等），并扩充英国、加拿大、澳大利亚、德国、法国、荷兰；**香港不单列且整体剔除**。11 个明确地区 + 其他兜底，每区按是否家宽分为两个池，共 **24 个节点池**：

| 地区 | 家宽池 | 非家宽池 | AI 候选 |
| --- | --- | --- | --- |
| 美国 | `美国-家宽` | `美国-非家宽` | 家宽池 |
| 日本 | `日本-家宽` | `日本-非家宽` | 家宽池 |
| 新加坡 | `新加坡-家宽` | `新加坡-非家宽` | 家宽池 |
| 英国 | `英国-家宽` | `英国-非家宽` | 家宽池 |
| 加拿大 | `加拿大-家宽` | `加拿大-非家宽` | 家宽池 |
| 澳大利亚 | `澳大利亚-家宽` | `澳大利亚-非家宽` | 家宽池 |
| 德国 | `德国-家宽` | `德国-非家宽` | 家宽池 |
| 法国 | `法国-家宽` | `法国-非家宽` | 家宽池 |
| 荷兰 | `荷兰-家宽` | `荷兰-非家宽` | 家宽池 |
| 韩国 | `韩国-家宽` | `韩国-非家宽` | 家宽池 |
| 台湾 | `台湾-家宽` | `台湾-非家宽` | 家宽池 |
| 其他（土耳其/印度/俄罗斯/南美等未单列） | `其他-家宽` | `其他-非家宽` | **否**（混合多国，防 AI 跨国家漂移） |

- **实现**：全部 `type: url-test`，`use: [subscription]` + `filter`/`exclude-filter`；不是手动 select。每个池只包含同一地区、同一家宽属性的节点。
- **家宽关键字**：`家宽 / 家庭 / 住宅 / residential / home / broadband / ISP`（忽略大小写）；地区识别支持中文、英文、常见城市名、国旗/ISO 代码。正则兼容 `地区…家宽` 与 `家宽…地区` 两种命名顺序。
- **香港整体剔除**：`PROXY`、`其他-家宽`、`其他-非家宽` 的 `exclude-filter` 显式排除 `香港/港/🇭🇰/HK/Hong Kong/HongKong`；不存在香港地区池，AI 也不含香港。香港节点不会落入 `其他` 或被自动选中。
- **非家宽**：同地区中不含家宽关键字的节点（机房、专线、VPS、云节点或未标注）。未命中 11 个明确地区且不含香港的节点归 `其他-*`；`其他-家宽` 不进入 `AI` 候选，如需让 AI 使用土耳其/印度/俄罗斯等家宽，应新增明确地区池并加入 `AI` 与 `其他-*` 排除正则。
- **WireGuard 排除**：`PROXY` 与所有节点池都用 `exclude-filter` 排除 `wireguard|wg`，`WireGuard-Home` 虽然名称含 `Home` 也不会被误判为住宅节点。
- **迟滞参数**：`tolerance: 600ms`（统一）；节点池 `interval: 180s`，`PROXY` `interval: 300s`；两者均 `timeout: 5000ms`、`expected-status: 204`、`lazy: true`、`max-failed-times: 2`。
- **切换判定（Mihomo v1.19.35 源码核对）**：URLTest 先取池内延迟最低的存活节点 `fast`；仅当以下任一条件成立才把当前节点切到 `fast`：
  1. 当前节点不存在，或当前节点健康探测已不存活（不可用）；
  2. `当前节点延迟 > fast 延迟 + tolerance`，即慢超过 600ms（明显更差）。
  否则保持当前节点，即使另一个节点更快（差异 ≤600ms）也不切。
- **调参**：当前已采用用户指定的大迟滞 `tolerance: 600ms`，切换非常保守；想更积极切到更快的节点则减小（如 150–300ms）。`interval` 控制周期复测间隔。`max-failed-times: 2` 让连续拨号失败更快触发强制健康检查，帮助当前节点失效时及时切换。注意 `PROXY` 自动选择跨地区时也可能长时间停留在当前节点直到差异超过 600ms。
- **AI 稳定性**：`AI` 手选 11 个明确地区-家宽池之一；池内只会在同地区、同家宽的节点间按上述规则切换，大地区不会自动变化。`其他-家宽` 与香港均不进入 AI，避免混合国家或已剔除地区导致漂移。想固定到某个具体节点可把该池改为 `select` 并手选，或提高 `tolerance`。

### 4.5 上游规则集与拉取方式

- 9 个规则集全部来自 `MetaCubeX/meta-rules-dat` 的 `meta` 分支：`category-ai-!cn`（海外 AI 聚合）+ `category-ai-ru` + `apple-intelligence` + `hcaptcha`（AI 共享校验）+ `category-ads-all` + `private`（domain/ip）+ `cn`（domain/ip）。国内 AI 聚合 `category-ai-cn`、`deepseek`、`doubao` 均不启用。
- 类型：域名集 `behavior: domain, format: mrs`；IP 集 `behavior: ipcidr, format: mrs`。不存在把 classical 错标为 domain 的问题。
- 默认通过 `gh-proxy.org` 拉取上游 raw：这是旧配置已验证的通道，本次运行实测 9/9 稳定加载。
  - 也测试了 GitHub raw 直连与 jsDelivr：直连一次全部成功、另一次多项未加载；jsDelivr 并发拉取时部分出现 EOF；`gh-proxy.org` 多次测试均全部成功。因此默认取可用性优先，并在模板注释写明直连/备用前缀与第三方镜像风险。
  - 上游 `meta` 分支会滚动更新，默认自动获得新规则；如需可复现部署，可把 URL 中 `meta` 换成具体 commit SHA，但需自行定期升级。
- 规则集自动更新间隔 86400s；订阅更新 3600s，订阅健康检查 300s 且懒加载；`PROXY` 复测间隔 300s、节点池 180s（均带 600ms 迟滞）。所有下载文件位于运行目录的 `providers/` 与 `proxy_providers/`，已加入 `.gitignore`。

### 4.6 可定制性（本项目初衷）

- **加自建 AI 网关**：在 `rules:` 最顶部添加 `- DOMAIN-SUFFIX,ai.example.com,AI`（模板已有注释示例）。
- **加个人直连**：在个人定制区添加 `- DOMAIN-SUFFIX,example.com,DIRECT`。
- **加特殊出口**：仿照 `US` 组与 `voice.google.com` 规则。
- **调整节点分类**：原生模板补充各池 `filter`/`exclude-filter` 的地区/家宽关键字；新增地区可复制一组家宽/非家宽池、加入 `AI`（如需作为 AI 候选），并把新地区加入 `其他-*` 与 `PROXY` 的排除/匹配规则；`config.ini` 同步修改对应 `custom_proxy_group` 正则即可。
- **调整动态切换**：修改 `PROXY` 与节点池的 `tolerance`（迟滞毫秒数，当前 600）、`interval`、`timeout`、`max-failed-times`。AI 组本身保持 select，不加入 `PROXY` 或跨地区池即可维持大地区稳定。
- **调整共享校验策略**：不需要改规则，在策略组把 `AI-EDGE` 选为 `AI`（默认，与 AI 同出口）、`PROXY` 或 `DIRECT`；遇到新的共享检测/登录主机时，在模板 `AI-EDGE` 规则区添加精确 `DOMAIN`，并记录来源与复核日期。
- **需要更精细的 AI 粒度**：模板注释保留细分分类文件名与切换说明；关闭宽口径聚合与 Apple Intelligence、启用细分文件即可，但会漏掉只在宽口径中出现的 Mistral/OpenRouter/Midjourney 等，默认不推荐。
- **订阅地址隔离**：模板中只有一处占位 `proxy-providers.subscription.url`；复制为 `config.local.yaml` 后填写，该文件被 `.gitignore` 忽略，避免把私有订阅提交到公开仓库。

### 4.7 `config.ini`（ACL4SSR / subconverter）同步实现

现有订阅转换链路读取的是 `config.ini`，因此该文件已重写，不再是旧版配置：

- **规则来源**：subconverter 原生支持 `clash-domain:` / `clash-ipcidr:` 读取 Clash payload YAML，所以 `config.ini` 直接引用 MetaCubeX 同一批上游 YAML：
  - `ruleset=AI,clash-domain:.../category-ai-!cn.yaml,86400`、`category-ai-ru.yaml`、`apple-intelligence.yaml`；
  - `ruleset=AI-EDGE,clash-domain:.../hcaptcha.yaml,86400`，再以 `[]DOMAIN` 内联 Cloudflare Challenge 与 WorkOS 精确主机；
  - `ruleset=REJECT,clash-domain:.../category-ads-all.yaml,86400`；
  - 内网 `private.yaml`；国内 IP `geoip/cn.yaml`；
  - 国内域名改用 ACL4SSR `ChinaDomain.list`（734 条）：MetaCubeX `cn.yaml` 有 11 万条、约 2.3MB，实测 subconverter 默认下载超时会偶发拉取失败，改用轻量活跃上游列表更稳；国内 IP 继续用 MetaCubeX `geoip/cn.yaml` 兜底。
  - 个人规则与共享校验为内联 `[]` 规则；末尾 `ruleset=PROXY,[]FINAL` 生成 `MATCH,PROXY`。
- **策略组**：`PROXY`（url-test 全部普通节点、排除 WireGuard 与香港、300s、迟滞 600ms）、`AI`（select 仅 11 个家宽池）、`AI-EDGE`（select AI/PROXY/DIRECT）、`HomeWireGuard`、`US`、11 个地区 × 家宽/非家宽 + 其他 × 2 = 24 个 url-test 池（180s、迟滞 600ms）。正则通过 lookahead 实现多条件筛选与排除。
- **与原生模板的差异**：subconverter 生成的 IP 规则不带 `no-resolve`；输出的 url-test 组仅保留其支持的 `interval` / `tolerance`，`expected-status` / `lazy` / `max-failed-times` 等原生细项不会出现在转换结果中。核心规则顺序、大类分组、节点池与迟滞阈值一致。
- **验证**：用 subconverter `v0.9.0` 对 28 个模拟节点（含 2 个香港、2 个 WireGuard）本地生成，耗时约 3.5s、无 warnings/errors；产出 7,423 条规则、29 个策略组；断言 24 个池成员、PROXY 仅 24 个普通节点、AI 仅 11 个家宽池、香港不出现于任何组、`MATCH,PROXY` 结尾；生成的 YAML 通过 Mihomo `-t` 校验。

---

## 五、验证结果

### 5.1 配置与运行时校验

- 官方 Mihomo `v1.19.35` `-t` 静态校验：`configuration ... test is successful`，退出码 0。
- 运行实测：临时目录 + 本地模拟订阅。为覆盖扩充后的地区 × 家宽分类并验证香港剔除，构造 28 个假节点：11 个明确地区各 1 个家宽 + 1 个非家宽（如 `美国-家宽-01`/`美国-机房-01`、`日本-家宽-01`/`日本-机房-01`、`英国-家宽-01`/`UK-London-01`、`加拿大-家宽-01`/`CA-Toronto-01`、`澳大利亚-家宽-01`/`AU-Sydney-01`、`德国-家宽-01`/`DE-Frankfurt-01`、`法国-家宽-01`/`FR-Paris-01`、`荷兰-家宽-01`/`NL-Amsterdam-01`、`韩国-家宽-01`/`KR-Seoul-01` 等），加 2 个香港测试节点 `香港-家宽-01`、`香港-机房-01`，加 `其他` 代表节点 `土耳其-家宽-01`、`印度-机房-01`，再加 `WireGuard-Home`、`WireGuard-US`；订阅 HTTP 服务仅监听 127.0.0.1；随机端口。未使用、未修改你正在运行的客户端配置。
- 规则集加载结果（审查日上游快照）：

| 规则集 | 类型 | 条数 | 用途 |
| --- | --- | ---: | --- |
| ai-overseas | domain | 239 | 海外/国际 AI → AI |
| ai-ru | domain | 14 | 俄语区 AI → AI |
| ai-apple-intelligence | domain | 5 | Apple Intelligence → AI |
| edge-hcaptcha | domain | 3 | hCaptcha 共享校验 → AI-EDGE |
| ads | domain | 916 | 广告 → REJECT |
| private-site | domain | 132 | 内网域名 → DIRECT |
| private-ip | ipcidr | 28 | 保留地址 → DIRECT |
| cn-site | domain | 110,177 | 国内域名 → DIRECT |
| cn-ip | ipcidr | 5,431 | 国内 IP → DIRECT |

- 9/9 规则集全部成功加载，Mihomo 日志无 error。
- 运行时策略组结构断言全部通过：
  - `PROXY` 为 URLTest（自动选择），恰好包含 24 个普通节点，排除 2 个 WireGuard 与 2 个香港节点；不再有 `测速` 组或候选菜单；
  - 12 个地区 × 2 类共 24 个池全部为 URLTest，成员与预期完全一致：11 个明确地区各自的 `家宽=[家宽节点]`、`非家宽=[非家宽节点]`；`其他-家宽=[土耳其-家宽-01]`、`其他-非家宽=[印度-机房-01]`；`WireGuard-Home` 虽含 `Home` 但未被归入任何家宽池；**2 个香港节点不出现在任何策略组的成员列表中，也不存在香港池**；
  - `AI` 为 Selector，仅含 `[美国-家宽, 日本-家宽, 新加坡-家宽, 英国-家宽, 加拿大-家宽, 澳大利亚-家宽, 德国-家宽, 法国-家宽, 荷兰-家宽, 韩国-家宽, 台湾-家宽]`，默认 `美国-家宽`，最终解析到 `美国-家宽-01`；不含 `其他-家宽`、香港、`PROXY`、`DIRECT`、非家宽池或任何 WireGuard 节点；
  - `AI-EDGE` 为 Selector，选项 `[AI, PROXY, DIRECT]` 且默认 `AI`；
  - `HomeWireGuard=[WireGuard-Home, WireGuard-US]`；`US=[美国-家宽-01, 美国-机房-01]`。
- 迟滞参数 `tolerance: 600`（`PROXY` 与 24 个池）、`max-failed-times: 2`、`expected-status: 204` 等通过内核加载校验；切换判定逻辑按官方 `v1.19.35` tag 的 `adapter/outboundgroup/urltest.go` 核对。未用真实高延迟节点做壁钟切换实验，实际切换仍取决于你的订阅节点与网络质量。

### 5.2 路由分类断言：82/82 通过

测试方法：启动真实 Mihomo 加载最终模板（替换订阅 URL 为上述本地模拟订阅）；`PROXY` 保持自动选择（假节点均不可达，故日志中显示 COMPATIBLE/首个候选，但规则匹配日志在拨号前已记录）；`AI` 保持默认 `美国-家宽`（解析到假节点 `美国-家宽-01`），`AI-EDGE` 保持默认 `AI`，`HomeWireGuard` 与 `US` 保持手选默认；通过实际 HTTP 代理请求并核对 Mihomo 规则匹配日志。此测试验证的是**规则匹配与最终策略链**，不是真实代理节点的连通性或自动切换效果。

- **AI 36/36**，全部命中 `ai-overseas`、`ai-ru` 或 `ai-apple-intelligence` 并最终走 `AI`：
  - 海外 31 条：`api.openai.com`、`chatgpt.com`、`auth.openai.com`、`cdn.oaistatic.com`、`claude.ai`、`api.anthropic.com`、`platform.claude.com`、`claudeusercontent.com`、`gemini.google.com`、`aistudio.google.com`、`generativelanguage.googleapis.com`、`deepmind.google`、`notebooklm.google.com`、`copilot-proxy.githubusercontent.com`、`githubcopilot.com`、`cursor.com`、`cursor.sh`、`www.cursor.com`、`www.perplexity.ai`、`api.perplexity.ai`、`grok.com`、`api.x.ai`、`poe.com`、`huggingface.co`、`elevenlabs.io`、`openrouter.ai`、`mistral.ai`、`midjourney.com`、`cohere.com`、`envato.com`、`themeforest.net`（后两者为宽口径混入项，按约定归 AI）；
  - 俄语区：`alice.yandex.ru`（命中 `ai-ru` → AI）；
  - Apple Intelligence 2 条：`apple-relay.apple.com`、`gspe1-ssl.ls.apple.com`（均命中 `ai-apple-intelligence` → AI）；
  - 上游海外口径保留的中国厂商国际域名 2 条：`kimi.ai`、`qwen.ai`（命中 `ai-overseas → AI`，按 3.1 的边界说明保留）。
- **国内 AI 走正常流量 9/9**：`api.deepseek.com`、`www.doubao.com`、`www.kimi.com`、`tongyi.aliyun.com`、`www.tongyi.com`、`chatglm.cn`、`www.bigmodel.cn`、`yuanbao.tencent.com`、`www.minimaxi.com` 全部命中 `cn-site → DIRECT`，没有任何一个进入 AI 规则。
- **AI-EDGE 10/10**：`hcaptcha.com`、`www.hcaptcha.com`、`botstop.com`（命中 `edge-hcaptcha`）；`challenges.cloudflare.com`、`cdn.workos.com`、`forwarder.workos.com`、`frontend-apps-multi-region.workos.com`、`images.workoscdn.com`、`setup.workos.com`、`workos.imgix.net`（命中精确 `DOMAIN`）均使用 `AI-EDGE`；测试时 `AI-EDGE=AI`、`AI=美国-家宽`，日志解析到同一最终节点 `美国-家宽-01`（`using AI-EDGE[美国-家宽-01]`），证明跟随链生效。
- **其余普通/个人规则 27/27**：
  - 普通出口 `PROXY` 13 条：`example.com`、`github.com`、`www.google.com`、`fonts.googleapis.com`、`maps.googleapis.com`、`mail.google.com`、`www.microsoft.com`、`login.microsoftonline.com`、`www.youtube.com`、`www.cloudflare.com`（说明旧 `googleapis` 宽关键字误伤已消除），以及 `js.stripe.com`、`api.stripe.com`、`www.recaptcha.net`（确认注释中的可选 Stripe 与未纳入的 reCAPTCHA 默认走普通出口）；
  - 其他国内直连 `DIRECT` 9 条：`www.baidu.com`、`www.taobao.com`、`www.qq.com`、`www.zhihu.com`、`www.zju.edu.cn`、`pitfallok.xyz`、`pc.pitfallok.xyz`、`router.asus.com`、`192.168.1.1`；
  - 广告拦截 `REJECT`：`ad.doubleclick.net`、`pagead2.googlesyndication.com`、`adservice.google.com`；
  - 个人特殊出口：`voice.google.com → US`；`10.13.13.5 → HomeWireGuard`。

代表性日志：

```text
--> api.openai.com:80 match RuleSet(ai-overseas) using AI[美国-家宽-01]
--> alice.yandex.ru:80 match RuleSet(ai-ru) using AI[美国-家宽-01]
--> apple-relay.apple.com:80 match RuleSet(ai-apple-intelligence) using AI[美国-家宽-01]
--> api.deepseek.com:80 match RuleSet(cn-site) using DIRECT
--> hcaptcha.com:80 match RuleSet(edge-hcaptcha) using AI-EDGE[美国-家宽-01] (AI-EDGE=AI)
--> challenges.cloudflare.com:80 match Domain(challenges.cloudflare.com) using AI-EDGE[美国-家宽-01]
--> api.stripe.com:80 match Match using PROXY[美国-家宽-01] (自动选择组当前解析到该假节点，实际以测速结果为准)
--> fonts.googleapis.com:80 match Match using PROXY[美国-家宽-01]
--> www.baidu.com:80 match RuleSet(cn-site) using DIRECT
--> ad.doubleclick.net:80 match RuleSet(ads) using REJECT
--> voice.google.com:80 match Domain(voice.google.com) using US[美国-家宽-01]
--> 10.13.13.5:80 match IPCIDR(10.13.13.0/24) using HomeWireGuard[WireGuard-Home]
```

### 5.3 未验证/不在本次保证范围

- 未使用你的真实订阅与真实代理节点，因此未验证节点可用性、实际访问速度、TUN/系统代理接管、客户端 GUI 兼容性差异。
- 已用 subconverter `v0.9.0` 本地验证新 `config.ini` 生成（详见 4.7），但未通过你的真实 sub.v1.mk 转换服务或真实订阅跑端到端；旧配置结论来自静态规则、快照与顺序分析，旧 `rule/*.list` 未再被新 `config.ini` 使用。
- 上游为滚动数据，条数与具体域名以后可能变化；本报告的数字是 2026-12-16 快照。

---

## 六、迁移建议与后续清理

1. 按 [README](../README.md) 复制模板为 `config.local.yaml`，只替换订阅地址，在 Mihomo 兼容客户端导入或先用 `mihomo -t` 校验。
2. 启动后检查各节点池是否按预期列出节点：若某地区/家宽池为空（显示 COMPATIBLE），说明订阅节点命名未命中正则，按 4.4 补充关键字；随后在 `AI` 组选择一个非空的「地区-家宽」池（如 `美国-家宽`），确认 `AI-EDGE` 默认跟随 `AI`。`PROXY` 已为自动选择，无需也无法从菜单改选；若普通流量要固定某地区池，需要自行调整规则目标或把 `PROXY` 改回 select。
3. 观察几天确认新配置满足需求后，再考虑历史文件处置（当前为安全回滚保留；`config.ini` 已更新并生效）：
   - 将已不再被引用的旧 `rule/*.list` 归档到 `legacy/` 或删除；
   - 删除未引用的过期副本 `rule/domesticMedia.list`、`rule/globalMedia.list`、`rule/globalReject.list`；
   - 将 `itvlist.txt` 移到独立直播源仓库或删除，并为其配置 `.gitignore`，不要与代理规则混放。
4. 若你依赖的公开 AI 服务以后未被上游覆盖：优先向上游 `v2fly/domain-list-community` / `MetaCubeX/meta-rules-dat` 提 PR；短期确需自救时，才在本仓库最顶部 AI 区块加一条最小域名规则，并记录复核日期。

---

## 七、已知边界与风险

- **域名分类不是身份认证**：同一域名可能同时承载 AI 与非 AI 功能（例如共享登录、支付、CDN、遥测、Google 通用 API），按域名分流无法区分同一主机的调用来源。新方案不把 `googleapis.com`、`cloudflare.com`、`stripe.com`、`www.google.com` 等整域拉进 AI，避免大面积误伤；改为只对 hCaptcha、`challenges.cloudflare.com`、OpenAI 使用的 WorkOS 精确主机建 `AI-EDGE`。
- **`AI-EDGE` 的覆盖边界**：默认只覆盖 hCaptcha、Cloudflare Challenge、WorkOS 登录辅助。Stripe/Intercom 默认仍走 `PROXY`；AI 从地区-家宽池出网，`PROXY` 是全部普通节点的自动选择，两者出口可能不同，因此 AI 支付/客服若出现异常，优先把对应的精确主机加入 `AI-EDGE` 或临时把 `AI-EDGE` 切到 `PROXY`/`DIRECT` 验证。`AI-EDGE=AI` 时，非 AI 网站使用 hCaptcha/Cloudflare 的验证也会经 AI 当前最终节点，这是共享域名无法按调用方拆分的代价；切回 `PROXY`/`DIRECT` 即可，但可能重新出现出口不一致风险。
- **节点分类依赖订阅命名**：地区与家宽池完全由节点名正则判定，不探测真实线路类型/出口 IP 属性。节点名未写“家宽/住宅/Home/broadband/ISP”等关键字时会被归入非家宽；名字含 `Home` 的非住宅节点也可能误入家宽池。地区默认分美国/日本/新加坡/英国/加拿大/澳大利亚/德国/法国/荷兰/韩国/台湾 + 其他，**香港节点整体剔除**；若你的节点用 `HKT/HGC/宽频`、其它城市/国家或不同缩写命名，需要在配置中补充关键字或新增地区池。空池/未命中不会自动修正，需按实际订阅调整。未用你的真实订阅做分类覆盖率验证。
- **迟滞切换的边界**：`url-test` 只保证按 gstatic 204 探测延迟执行迟滞切换；它不等于真实业务质量（流媒体/风控/带宽）测试，且当前节点彻底不可用时仍需要等到健康检查或失败触发。`PROXY` 迟滞阈值现在是 600ms，非常保守：普通流量也可能较长时间停留在当前节点，即使另一个节点快了几百毫秒；若想更快切到低延迟节点可把 `tolerance` 调小。若某个池内只有一个节点，不存在可切换对象；若所有节点都不可用，组会落到内核的兼容兜底，此时 AI 可能不可用，需要检查节点或改选其它地区-家宽池。AI 不会自动跨地区漂移是设计选择，代价是选定的地区池全挂时不会自动切到别国。
- **“国内 AI 正常流量”的实际含义**：国内主流 AI 域名不在 AI 规则中，由 `cn-site` 直连或 `MATCH→PROXY` 处理。上游海外聚合 `category-ai-!cn` 仍包含 `kimi.ai`、`qwen.ai`、`qoder.com`、`coze.com`、`trae.ai`、`manus.im` 等中国厂商的国际域名；这些被上游标为海外，默认继续走 AI 组。如果要把它们也改成国内正常流量，需要为这些国际域名单独加显式排除（例如在 AI 规则前按需导向 `DIRECT`/`PROXY`），这属于有意偏离上游海外口径，当前未默认开启。
- **上游宽口径的混入**是非 AI 域名进入 AI 组的来源（Envato、ThemeForest、LivePerson、部分遥测等），已按用户取舍接受；AI 覆盖面优先于纯粹性。
- **上游可能漏项**：例如官方文档提到 Cursor 新认证域 `accounts.spacexsi.com`、GitHub Copilot 的部分区域 Web PubSub / `origin-tracker.githubusercontent.com` / `default.exp-tas.com`、Windsurf/Devin 新域 `devin.ai` 等，未必已被上游细分文件覆盖，聚合集也未必全部包含。若在选定 AI 地区-家宽池后出现登录/补全异常，可将确有必要的单个主机临时加到本地 AI 区块顶部（登录辅助类可加到 `AI-EDGE`），并反馈上游。
- **第三方镜像**：默认 `gh-proxy.org` 能看到请求的公开规则 URL，并可篡改传输内容；如网络允许，改用官方 raw 更可信。Mihomo 会解析 MRS，但不对内容签名/哈希校验。
- **许可**：本仓库尚未声明自身许可证；远程引用上游不改变上游许可与署名要求。对外分发或修改集成时请补充合适 LICENSE/ATTRIBUTION。

---

## 八、主要来源

- 本仓库：`config.ini`、`rule/*.list`、`itvlist.txt`、`git log` 与 GitHub API 元数据。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`meta` 分支 `geo/geosite`、`geo/geoip` 原始 YAML/MRS）及其 README。
- [Mihomo 官方文档：rule-providers](https://wiki.metacubex.one/en/config/rule-providers/)、[rule-providers content](https://wiki.metacubex.one/en/config/rule-providers/content/)、[proxy-providers](https://wiki.metacubex.one/en/config/proxy-providers/)、[rules / no-resolve](https://wiki.metacubex.one/en/config/rules/)、[proxy-groups / url-test / tolerance](https://wiki.metacubex.one/en/config/proxy-groups/)、[MetaCubeX/mihomo releases](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.35) 与 `v1.19.35` 标签源码 `adapter/outboundgroup/urltest.go`（迟滞切换条件）。
- [OpenAI Network recommendations for ChatGPT](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)、[Claude Code network configuration](https://code.claude.com/docs/en/network-config.md)、[Claude Desktop network requirements](https://code.claude.com/docs/en/desktop.md)、[Gemini API quickstart](https://ai.google.dev/gemini-api/docs/quickstart)、[GitHub Copilot allowlist reference](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference)、[xAI/Grok docs](https://docs.x.ai/overview)、[Perplexity API quickstart](https://docs.perplexity.ai/docs/getting-started/quickstart.md)、[Devin Desktop / Windsurf network requirements](https://docs.devin.ai/desktop/troubleshooting/windsurf-common-issues.md)。
- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)、[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)、[Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)、[Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)、[v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)、[tindy2013/subconverter](https://github.com/tindy2013/subconverter)。
