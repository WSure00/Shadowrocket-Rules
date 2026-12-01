> **本仓库是 fork。** 下面先写清楚我在上游基础上改了什么，
> [原作者文档](#以下为上游原文)在后半部分原样保留。
>
> 上游：[LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)

# 本 fork 的改动

导入链接（注意是本 fork，不是上游）：

```
https://raw.githubusercontent.com/WSure00/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf
```

## 节点自动化：只管开关，不选节点

上游的 `🚀 节点选择` 默认落在 `PROXY`，需要手动挑节点。本 fork 加了一层自动兜底：

| 策略组 | 类型 | 说明 |
|--------|------|------|
| `♻️ 自动` | fallback | 按 香港 → 台湾 → 日本 → 美国 → 其他 → DIRECT 顺序自动故障转移 |
| `🚀 节点选择` | select | 默认项改为 `♻️ 自动`（上游是 `PROXY`） |

配合测速参数收紧，切换更快：

| 参数 | 上游 | 本 fork |
|------|------|---------|
| `interval` | 600 | **450** |
| `tolerance` | 0 | **50** |
| `timeout` | 5 | **2** |

`🌍 非中国` 和 `🐟 漏网之鱼` 的默认项也从 `PROXY` 改成 `🚀 节点选择`，
让它们跟着主策略走，不用分别设置。

## AI 服务专用组：💬 ChatGPT 节点

OpenAI 不对香港/澳门提供服务，港澳节点访问 ChatGPT 会被拒。新增一个排除港澳的 url-test 组：

| 策略组 | 类型 | 说明 |
|--------|------|------|
| `💬 ChatGPT 节点` | url-test | 全部节点中排除香港、澳门（及剩余流量/官网等信息节点）后自动测速选优 |
| `🤖 AI 服务` | select | 默认项改为 `💬 ChatGPT 节点`（上游是 `🇺🇸 美国节点`），美国组仍可手动切换 |

测速属性（`url`/`interval`/`tolerance`/`timeout`）不单独配置，每次生成时**照抄 `🇺🇸 美国节点`**，
只替换组名和 `policy-regex-filter`。

## 其他改动

| 项 | 上游 | 本 fork | 为什么 |
|----|------|---------|--------|
| 头部注释 | `可分享版` + 固定的 `更新时间` | `自用版` + `生成时间` + `Author` | `生成时间`**每次同步都会刷新**，记录这份配置对齐到上游的时刻 |
| `update-url` | 指向上游 | **指向本 fork** | 指向上游的话，App 每次更新配置都会拉回原版，把所有个人改动覆盖掉 |
| `ipv6` | `false` | **`true`** | 启用 IPv6 |
| 台湾节点组名 | `🇹🇼 台湾节点` | **`🇨🇳 台湾节点`** | 仅改组名；`policy-regex-filter` 里的 `🇹🇼` 保持不动，它要匹配机场给出的真实节点名 |
| `[MITM]` | 只有 `hostname` | 补 **`h2 = true`**、**`enable = true`** | 开启 MITM 与 HTTP/2 解密 |

新增分流：

- **`🎧 Spotify`** 策略组（默认 `DIRECT`）+ blackmatrix7 Spotify 规则集
- **个人直连表** [`WSure00/ProxyResource`](https://github.com/WSure00/ProxyResource) 置于 `[Rule]` 靠前位置
- **`LinuxDo.list`**（见下节），置于个人直连表**之前**

## 自带规则表：LinuxDo.list

只干一件事：让 [Dexo](https://github.com/Eilgnaw/dexo)（iOS 的 Discourse 客户端）能访问
`linux.do`。论坛本身和客户端里配的三个 DoH 端点都在这份表里，统一走 `DIRECT`。

```
DOMAIN-SUFFIX,linux.do
DOMAIN,edge.47258.xyz
DOMAIN,wsu.ddd.oaifree.com
DOMAIN,gameapi.47258.xyz
```

### 光有规则不够，必须配合 `[Host]` 段

走 `DIRECT` 意味着由 Shadowrocket 用 `[General]` 里的 `dns-server` 自己解析，
而那几个国内 DNS 对 `linux.do` 污染得很彻底（2026-08-02 实测）：

| 解析源 | 返回 | 能否连通 |
|--------|------|----------|
| alidns DoH | `108.160.167.174`（Dropbox 段） | 连不通 |
| `119.29.29.29` | `31.13.75.12`（Facebook 段） | 连不通 |
| `223.5.5.5` | `108.160.167.174` | 连不通 |
| 干净 DoH | `172.66.166.61` / `104.20.16.234` | 真实 Cloudflare |

所以只把规则设成 `DIRECT`、不改解析的话，会出现**规则确实命中了 DIRECT，但页面还是
打不开** —— 解析拿到的是假 IP。overlay 因此会同时往 `[Host]` 段写两行：

```
linux.do   = server:https://wsu.ddd.oaifree.com/query-dns
*.linux.do = server:https://wsu.ddd.oaifree.com/query-dns
```

让 Shadowrocket 自己也用干净 DoH 解析这个域名。`verify()` 会检查这两行在不在 ——
少了它们，规则看着对但打不开，很难查。

真实 IP 是 Cloudflare anycast 会漂，所以规则按域名写、解析交给 DoH，不往 `[Host]`
里钉死 IP。

### 顺序约束

```
1. LinuxDo.list             -> DIRECT
2. shadowrocket-direct.list -> DIRECT   个人直连表（ProxyResource）
```

个人直连表里本来就有 `DOMAIN-SUFFIX,linux.do,China`，策略同样是 `DIRECT`，所以第 1 条
不影响结果；固定顺序只是为了不因上游改动而漂。

同时必须早于 `BlockHttpDNS.list`：那份表每天现拉 blackmatrix7 上游，一旦哪天收录了
表里这类社区 DoH，就会落进默认 `REJECT` 的 `🧱 DNS 防泄露`，表现为静默断网。

### 三个 DoH 端点的实测状态

| 端点 | 2026-08-02 直连实测 |
|------|---------------------|
| `edge.47258.xyz` | HTTP/2 200，0.22s，稳定。**只认 wireformat**，发 dns-json 返回 400 |
| `wsu.ddd.oaifree.com` | HTTP/2 200，0.3~1.8s。wireformat 和 dns-json 都支持，`[Host]` 里用的是它 |
| `gameapi.47258.xyz` | **三个 IP 全不通**，TLS 握完后服务端不协商 ALPN、0 字节超时，源站疑似已死 |

它们本来国内直连就通，走 `DIRECT` 顺带避开了两条只对代理生效的开关
（`block-quic = all-proxy`、`udp-policy-not-supported-behaviour = REJECT`）。

保持上游原样的地方：`AI.list` 等 5 份规则表的 URL 仍指向上游 main（有意如此），
blackmatrix7 等第三方规则集 URL 不动。

## 自动同步上游

每天 03:30（UTC+8）自动同步，直接提交到本 fork 的 main，不走 PR。

`Shadowrocket.conf` 是**生成物**，直接编辑会被下一次同步覆盖。个人改动写在
`tools/overlay.py` 里 —— 它把上游原文经过一串幂等变换生成自用版。仓库不跟踪上游那份
原文，CI 每天现拉现用，所以 git 层面不存在共同修改的文件，永远不会有合并冲突。

```
上游有新提交？──否──> 直接结束
       │
       是
       v
按 SHA 下载 ──> overlay.py ──> 自检 ──> 提交到 fork main
```

| 想做的事 | 怎么做 |
|----------|--------|
| 调整策略组、规则、DNS 等 | 改 `tools/overlay.py` 里的 patch 函数，**同时更新本节以上的改动说明** |
| 本地预览生成结果 | `python3 tools/overlay.py --fetch` |
| 校验现有产物 | `python3 tools/overlay.py --check` |
| 跑回归测试 | `python3 tools/test_overlay.py` |
| 立即同步一次 | Actions → 同步上游 → Run workflow |
| 强制重新生成 | 同上，勾选 `force` |

几个设计约束：

- **上游没新提交就直接结束**。`.upstream-sha` 记着已同步到哪个 commit，
  跟上游 HEAD 一致就不下载、不生成。
- **真同步了就刷时间戳**。上游有新提交但生成结果一字节没变时（比如上游只改了自己的
  README），配置里仍会更新 `生成时间` 并提交 —— 这样从配置就能看出最后一次对齐上游是什么时候。
- **每个 patch 都绑一个锚点**，上游结构变了锚点找不到就直接让 CI 失败。宁可红，
  也不要静默生成一份看着正常但少了规则的配置。
- **按 commit SHA 下载**而不是按分支：上游在下载途中推新提交的话，按分支会拿到一份
  前后不一致的混合版本。
- **CA 私钥永不进入本仓库**。`ca-p12` / `ca-passphrase` 是设备 MITM 根 CA 的私钥，
  公开等于任何人都能为任意域名签发该设备信任的证书。`overlay.py` 的 `verify()` 和
  workflow 的 grep 扫描两道防线都会拦住它。需要 MITM 时在 App 内本地生成并信任证书即可。

### GitHub 页面上的「落后 N 个提交」可以无视

fork 页面会一直显示 `This branch is N commits behind LingJingMaster:main`，
**这个数字永远不会归零，而且会随上游每次推送持续增长。它不代表同步失败。**

GitHub 比的是**提交图谱** —— 问的是"上游那个 commit 对象在不在你的历史里"。
本仓库走的是重新生成的路线：把上游的**内容**经 overlay 生成一遍，从不把上游的
commit 对象合并进来。所以内容是同步的，图谱是分叉的（`status=diverged`）。

> ⚠️ **不要点页面上的 "Sync fork" 按钮。** 那会把上游原版 `Shadowrocket.conf`
> 合并进来，和 overlay 生成的版本正面冲突，个人改动会被搅乱。同步一律交给
> `sync-upstream.yml`。

判断是否真的同步到位，看 `.upstream-sha` 和上游 HEAD 是否一致：

```bash
[ "$(cat .upstream-sha)" = "$(gh api repos/LingJingMaster/Shadowrocket-Rules/commits/main --jq .sha)" ] \
  && echo 已是最新 || echo 有待同步的上游提交
```

或者更省事：看 Actions 里最近一次「同步上游」是不是绿的。

---

# 以下为上游原文

> 下面是原作者 README 的原样保留，描述的是**上游配置**。
> 与本 fork 的差异见上文，不再在此重复标注。
> 如需Clash版本 → [请点击此处](https://github.com/LingJingMaster/Clash-Rules)

---

# 小火箭 Shadowrocket Config

一份开箱即用的 小火箭 Shadowrocket 规则配置
- 支持前沿的苹果智能（Apple Intelligence）
- 在新规下的香港券商访问
- 导入后添加自己的节点或订阅即可使用

## 快速开始

1. 复制配置文件的 Raw 链接：
   `https://raw.githubusercontent.com/LingJingMaster/Shadowrocket-Rules/refs/heads/main/Shadowrocket.conf`
2. 打开 Shadowrocket → 配置 → 右上角 `+` → 粘贴链接 → 下载
3. 点击已下载的配置，设为使用中（✔️）
4. 首页添加你自己的节点或订阅
5. 连通性测试，选择可用节点连接

或者扫描二维码

<img width="200" height="200" alt="ctool-2026-02-26-17-13-16" src="https://github.com/user-attachments/assets/22f1b4f7-3265-493c-9e5a-2b662924ed2f" />

## 分流规则

| 优先级 | 服务 | 默认策略 |
|--------|------|----------|
| 1 | 🧱 DNS 防泄露（HTTPDNS） | REJECT |
| 2 | 📧 邮件服务（IMAP / POP3 / SMTP） | PROXY，可切换 DIRECT 或地区节点 |
| 3 | 🔍 谷歌服务（含 Gemini） | 日本节点，可手动切香港节点 |
| 4 | 🤖 AI 服务（ChatGPT、Claude、苹果智能等） | 美国节点 |
| 5 | 📹 油管视频（含 YouTube 翻译 API） | 节点选择 |
| 6 | 🔒 哔哩哔哩 | DIRECT |
| 7 | 🏠 私有网络 / 局域网 | DIRECT |
| 8 | 📲 电报消息 | 节点选择 |
| 9 | 🐱 代码托管（GitHub、GitLab、Atlassian） | 节点选择 |
| 10 | Ⓜ️ 微软服务 | 节点选择 |
| 11 | 🏦 汇丰香港（含 Reward+） | DIRECT |
| 12 | 🏦 其他香港银行 | DIRECT |
| 13 | 📈 券商服务（富途 / moomoo / 长桥 / 老虎 / 雪盈 / 盈透） | 香港节点 |
| 14 | 🍎 苹果推送 | 节点选择 |
| 15 | 🍏 苹果服务 | DIRECT |
| 16 | 🔒 国内服务 | DIRECT |
| 17 | 🌍 非中国（境外流量） | PROXY |
| 18 | GEOIP CN | DIRECT |
| 19 | 🐟 漏网之鱼（兜底） | PROXY |


## 默认策略

| 服务 | 默认策略 | 可选策略 |
|------|----------|----------|
| 🧱 DNS 防泄露 | REJECT | 节点选择、DIRECT |
| 📧 邮件服务 | PROXY | DIRECT、节点选择、日本节点、香港节点 |
| 🔍 谷歌服务 | 🇯🇵 日本节点 | 🇭🇰 香港节点、节点选择、PROXY、DIRECT |
| 🤖 AI 服务 | 🇺🇸 美国节点 | 节点选择、PROXY、DIRECT |
| 🍎 苹果推送 | 🚀 节点选择 | PROXY、DIRECT |
| 🍏 苹果服务 | DIRECT | 节点选择、PROXY |
| 🏦 汇丰香港 | DIRECT | 🇭🇰 香港节点、节点选择、PROXY |
| 🏦 香港银行 | DIRECT | 香港节点、节点选择、PROXY |
| 📈 券商服务 | 🇭🇰 香港节点 | DIRECT、节点选择、PROXY |
| 🌍 非中国 | PROXY | 节点选择、DIRECT、日本节点 |
| 🐟 漏网之鱼 | PROXY | 节点选择、DIRECT、日本节点 |







## 规则集来源

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) — 主要规则集
- [iab0x00/ProxyRules](https://github.com/iab0x00/ProxyRules) — AI 服务补充规则
- `Mail.list` 收录 Apple、Gmail、Outlook、Yahoo、Yandex 的邮件协议端点
- `Apple.list` 基于 blackmatrix7 Apple 规则，并配套加载 `Apple_Domain.list`，补充 iCloud Photos / Apple CDN 直连域名
- `HK_Broker.list` 补充富途 / moomoo / 长桥 / 老虎 / 雪盈 / 盈透 / TradeUP / Schwab 证券域名及交易 IP 段
- `HSBC_HK.list` 与 `HK_Banks_Direct.list` 收录香港银行网站及 App 服务域名

## Star History

[![Star History Chart](https://api.star-history.com/chart?repos=lingjingmaster/shadowrocket-rules&type=date&legend=top-left)](https://www.star-history.com/?repos=lingjingmaster%2Fshadowrocket-rules&type=date&legend=top-left)

## License

MIT
