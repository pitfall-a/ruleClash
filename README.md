# ruleClash

个人 Clash / Mihomo 规则配置仓库。

当前方案为 **海外 AI 优先**：公开规则尽量复用活跃上游，本仓库只维护个人站点、自建服务、特殊分流与少量 AI 共享校验端点；海外 AI（含独立的 Apple Intelligence）排在所有其他规则之前，国内 AI 不进 AI 规则，按正常流量处理。仓库同时提供两条同口径入口：**现有 subconverter 订阅转换链路读取 [`config.ini`](config.ini)**，**原生 Mihomo 用户使用 [`mihomo/config.example.yaml`](mihomo/config.example.yaml)**。

## 快速开始（Mihomo / Clash.Meta）

1. 复制模板为本地文件（`config.local.yaml` 已被 `.gitignore` 忽略，避免订阅地址泄露）：

   ```powershell
   Copy-Item mihomo/config.example.yaml config.local.yaml
   ```

2. 编辑 `config.local.yaml`，把 `proxy-providers.subscription.url` 的占位地址替换为你的 Clash/Mihomo 订阅 URL。
   - 订阅需返回包含 `proxies` 的 Clash YAML。
   - 若订阅链接是 `sub.v1.mk` 等转换服务输出，请直接使用转换后的 Clash 订阅地址。

3. 在 Mihomo 兼容客户端中导入该本地文件；或先校验：

   ```powershell
   mihomo -t -d <配置所在目录> -f config.local.yaml
   ```

4. 在客户端的策略组中选择出口：
   - `PROXY`：**自动选择 / 漏网之鱼的默认出口**，本身就是 `url-test` 组，覆盖全部普通节点（排除 WireGuard）；不再有菜单，也不再单设重复的「测速」组。`tolerance: 600ms`，只在当前节点不可用或最优节点比它快超过 600ms 时切换。
   - `AI`：只列 11 个明确地区的「地区-家宽」住宅池（美国/日本/新加坡/英国/加拿大/澳大利亚/德国/法国/荷兰/韩国/台湾），首次手动选一个地区池并持久化；**不能跨地区自动跳**，只在所选地区-家宽池内按 600ms 迟滞切换节点。`其他-家宽` 因混合多国不放入 AI。国内 AI 不经过本组。
   - `AI-EDGE`：AI 周边**共享**的人机校验/登录辅助端点（hCaptcha、Cloudflare Challenge、OpenAI 使用的 WorkOS 精确主机等）。默认跟随 `AI`，与 AI 最终节点同出口；若不想让非 AI 站点的人机校验跟随 AI，可改选 `PROXY` 或 `DIRECT`。
   - 地区节点池（`台湾-家宽`、`台湾-非家宽`、`日本-家宽` … `其他-非家宽`）：池内 `url-test` + 600ms 迟滞；供 AI 选择及作为独立策略组按需选用。
   - `HomeWireGuard`：个人 Home WireGuard 节点手选组；`US`：Google Voice 等特殊站点的美国节点手选组。
   - 规则大类：广告 `REJECT`；个人/特殊（含内网与 HomeWireGuard）直连或专用出口；国内直连（域名 + IP 同一类）；其余 `MATCH → PROXY`。

## 现有订阅转换（ACL4SSR / config.ini）

[`config.ini`](config.ini) 已同步重写为与原生模板同口径的新结构，不再使用旧的 nodeSelect/微软/媒体手工规则：

- 规则来源：
  - 海外 AI / 俄语区 AI / Apple Intelligence / hCaptcha / 广告：直接引用 MetaCubeX 的 `clash-domain:` YAML（`category-ai-!cn`、`category-ai-ru`、`apple-intelligence`、`hcaptcha`、`category-ads-all`）；
  - 国内域名：ACL4SSR 的 `ChinaDomain.list`（734 条；MetaCubeX 的 11 万条 `cn.yaml` 在 subconverter 默认下载超时下会偶发失败，故本链路改用轻量上游列表）；国内 IP：MetaCubeX `geoip/cn.yaml`（`clash-ipcidr:`）；
  - 内网/保留地址：MetaCubeX `private.yaml`（domain 与 ipcidr）；
  - 个人规则与 AI 共享校验：HomeWireGuard 内网、自建直连、Google Voice、Cloudflare Challenge、WorkOS 精确主机等内联 `[]` 规则；AI-EDGE 与原生模板一致。
- 策略组：`PROXY`（url-test 自动选择全部普通节点，排除 WireGuard 与香港，迟滞 600ms）、`AI`（select 仅 11 个地区家宽池）、`AI-EDGE`（select AI/PROXY/DIRECT）、`HomeWireGuard`、`US`、以及 24 个 `地区-家宽/非家宽` url-test 池（迟滞 600ms）。
- 与原生模板的差异：subconverter 生成的 IP 规则不带 `no-resolve`；其生成的 url-test 组只体现 `interval`/`tolerance` 等支持的字段，`expected-status`/`lazy`/`max-failed-times` 等原生细项不经过转换器。核心分流、节点池与迟滞阈值一致。
- 本地用 subconverter `v0.9.0` 对 28 个模拟节点（含 2 个香港节点与 2 个 WireGuard）实测生成成功：产出 29 个策略组、MATCH→PROXY、24 个普通节点自动选择，生成配置通过 Mihomo `-t` 校验。

## 节点分组与动态切换策略

### 地区 × 是否家宽

| 地区 | 家宽池 | 非家宽池 | 进入 AI 候选 |
| --- | --- | --- | --- |
| 美国 | `美国-家宽` | `美国-非家宽` | 是（家宽池） |
| 日本 | `日本-家宽` | `日本-非家宽` | 是（家宽池） |
| 新加坡 | `新加坡-家宽` | `新加坡-非家宽` | 是（家宽池） |
| 英国 | `英国-家宽` | `英国-非家宽` | 是（家宽池） |
| 加拿大 | `加拿大-家宽` | `加拿大-非家宽` | 是（家宽池） |
| 澳大利亚 | `澳大利亚-家宽` | `澳大利亚-非家宽` | 是（家宽池） |
| 德国 | `德国-家宽` | `德国-非家宽` | 是（家宽池） |
| 法国 | `法国-家宽` | `法国-非家宽` | 是（家宽池） |
| 荷兰 | `荷兰-家宽` | `荷兰-非家宽` | 是（家宽池） |
| 韩国 | `韩国-家宽` | `韩国-非家宽` | 是（家宽池） |
| 台湾 | `台湾-家宽` | `台湾-非家宽` | 是（家宽池） |
| 其他（土耳其/印度/俄罗斯/南美等未单列地区） | `其他-家宽` | `其他-非家宽` | 否（混合多国，避免 AI 跨国家漂移） |

地区口径参考了上游 ACL4SSR 多国配置里的常见分组（台湾/日本/新加坡/美国/韩国等），剔除香港并扩充英国、加拿大、澳大利亚、德国、法国、荷兰；未单列的地区统一归 `其他-*`。

- **家宽判定**：节点名包含 `家宽 / 家庭 / 住宅 / residential / home / broadband / ISP` 任一关键字（忽略大小写），且属于该地区。
- **非家宽**：同地区中不含上述关键字的节点（机房、专线、VPS、云节点或未标注）。
- **地区识别**：支持中文、英文、常见城市名与国旗/ISO 代码；`WireGuard/WG` 节点被排除出全部普通池，单独归 `HomeWireGuard`。**香港节点已整体剔除**：`PROXY`、所有地区池（含 `其他-*`）都用 `exclude-filter` 排除 `香港/港/🇭🇰/HK/Hong Kong/HongKong`，AI 也没有香港池。
- **新增地区**：如需把 `其他` 中的国家（如土耳其、印度、俄罗斯、阿根廷等）单列，复制一个地区的一组家宽/非家宽池、改 `filter/exclude-filter` 与其它池的排除列表，并把新的 `*-家宽` 加入 `AI` 与 `其他-*` 的排除正则即可。
- 正则都写在配置的节点池 `filter / exclude-filter` 中；如果你的订阅使用其它命名（例如 `HKT`、`HGC`、`家宽-ISP`），直接补充对应关键字即可。
- **AI 选择链**：`AI` 手动选某个「地区-家宽」池 → 该池在**同一地区、同为家宽**的节点中自动选择。不会自动从美国家宽跳到日本家宽。

### 池内切换规则（迟滞）

`PROXY` 与所有节点池都是 `url-test`，统一迟滞阈值 `tolerance: 600ms`。节点池参数：`interval: 180`；`PROXY`：`interval: 300`；两者均为 `timeout: 5000ms`、`expected-status: 204`、`lazy: true`、`max-failed-times: 2`。

依据 Mihomo v1.19.35 的 URLTest 逻辑，只有以下情况才切换当前节点：

1. 当前节点失联/被判定不可用（超时、探测失败、连续失败达到阈值触发复测），或当前节点已不存在；
2. 池内最快节点的延迟比当前节点低超过 `tolerance`，即 `当前延迟 > 池内最快延迟 + 600ms`。

如果当前节点可用，只是另一个节点更快（差值 ≤ 600ms），保持当前节点不切换。600ms 是稳定性优先的较大阈值；想让切换更敏感可调小 `tolerance`，`interval` 控制周期复测间隔。

## 这个方案如何做到低维护

- **海外公开 AI 全部交给上游**：默认启用 MetaCubeX/meta-rules-dat 的海外宽口径聚合 `category-ai-!cn`、俄语区 `category-ai-ru`，并把上游独立的 Apple Intelligence 分类作为单独一条规则纳入，共 258 条（2026-12-16 快照），AI 规则排在最前。
- **国内 AI 走正常流量**：不启用 `category-ai-cn` 等国内 AI 聚合；DeepSeek、豆包、Kimi、通义、智谱等继续向下匹配，由 `cn-site` 直连或兜底 `PROXY` 正常处理。
- **AI 周边分两类处理**：AI 厂商自有/专属的认证、CDN、API、实验主机多数已包含在上游海外聚合内；Cloudflare/hCaptcha 等跨行业共享的人机校验以及少量共享登录辅助，由本地的 `AI-EDGE` 规则显式处理（见下文）。
- **公开非 AI 规则同样交给上游**：广告、内网域名、保留 IP、国内域名、国内 IP 均使用上游 MRS 规则集。
- **本地只保留个人规则与极少量共享校验**：WireGuard 内网、自建站点直连、Google Voice 特殊出口，以及 hCaptcha/Cloudflare Challenge/WorkOS 精确主机；新增自建 AI 网关只需在配置顶部加一行规则。
- **自动更新**：规则集与订阅都由 Mihomo 按 `interval` 自动刷新，本仓库无需每日改列表。

## 文件说明

| 路径 | 说明 |
| --- | --- |
| `mihomo/config.example.yaml` | 原生 Mihomo 配置模板：AI 独立策略组 + 上游规则集 + 个人覆盖 |
| `config.ini` | 现有 ACL4SSR / subconverter 外部配置，已同步为同口径的新结构 |
| `docs/AI规则审查与重构.md` | 现状审计、开源规则调研、设计决策、验证结果与风险说明 |
| `rule/*.list`、`itvlist.txt` | 旧版手工规则与无关 IPTV 历史文件，已不被新 `config.ini` 引用；暂保留作回滚，不再建议扩展 |

## 定制规则

- 自建海外 AI 网关/特殊 AI 站点：在 `rules:` 最顶部、三条 AI `RULE-SET` 之前添加，例如 `- DOMAIN-SUFFIX,ai.example.com,AI`。
- 自建/个人站点直连：在个人定制区添加 `- DOMAIN-SUFFIX,example.com,DIRECT`。
- 个人特殊出口：仿照 `HomeWireGuard` / `US` 组和对应规则添加。
- 公开服务的域名不要在本仓库手工抄写；默认用上游聚合集，确需精确控制时可在 `rule-providers` 中按需启用上游细分分类（见模板注释）。

## AI 周边检测/共享域名怎么处理

1. **AI 自身及专属周边**：上游海外聚合已包含 OpenAI 的认证/CDN/静态资源、Anthropic/Claude 的内容与预览域、Gemini 的 API/RPC/CDN、Copilot/Cursor 的代理与更新域等，直接随 AI 入 `AI` 组。
2. **共享人机校验/登录辅助**：`challenges.cloudflare.com`、`hcaptcha.com` 等不是 AI 专属，若并入 `AI` 会影响其它网站。默认把它们交给 `AI-EDGE`，而 `AI-EDGE` 默认跟随 `AI`：AI 选定某个地区-家宽池后，校验与 AI 使用同一池内最终节点，避免“AI 走 A 节点、校验走 B 节点”的出口不一致。如不需要此行为，在策略组把 `AI-EDGE` 切到 `PROXY` 或 `DIRECT` 即可，无需改规则。
3. **未纳入的共享域**：Stripe/Intercom 已作为注释可选示例（默认走普通 `PROXY`）；reCAPTCHA 与 `www.google.com` 同域，HTTPS 无法只按 `/recaptcha` 分流，不把整个 Google 导入 AI。
4. **注意**：上游 `category-ai-!cn` 的“海外”口径仍包含 `kimi.ai`、`qwen.ai`、`qoder.com`、`coze.com`、`trae.ai` 等中国厂商的国际域名；它们不属于国内直连 AI 聚合，默认仍随海外 AI。若希望这些 `.ai/.com` 国际域名也走正常流量，需要在 AI 规则前单独加排除（见审查报告）。

## 上游与许可

原生模板规则集来自 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) 的 `meta` 分支（GPL-3.0），由 Mihomo 运行时拉取；`config.ini` 通过 subconverter 拉取同一上游 YAML，并额外引用 [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)（CC-BY-SA-4.0）的 `ChinaDomain.list`。本仓库不再分发上游规则数据，详见审查报告。
