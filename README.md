# mihomo_rules

一套个人自用的 [Mihomo（Clash.Meta）](https://github.com/MetaCubeX/mihomo) 配置与规则集：节点来自一个或多个订阅（`proxy-providers`），流量先进入 `⚙️路由`，再按服务、地区和预设策略组选择出口。

> **内核要求：Mihomo v1.19.33 及以上。**

- 主配置：[profile/mihomo.yaml](profile/mihomo.yaml)
- 精简版：[profile/mihomo_lite.yaml](profile/mihomo_lite.yaml)

> 字段含义和行为以 Mihomo [官方文档](https://wiki.metacubex.one/config/) 为准，本文主要解释**本仓库这份配置的用法和取舍**。

## 快速开始

### 填写自己的订阅

仓库里的 `Node-1`、`Node-2` 地址是占位示例，不能直接使用。修改 `proxy-providers` 下的 `url`、`path` 字段，或按[导入订阅](#导入订阅)新增订阅。
> [!WARNING]
> 若在中国大陆使用，首次启动拉取订阅前，必须先处理 [DNS 配置问题](#问题一默认-dns-在大陆不可达订阅拉取不到)，否则在大陆网络下很可能卡在第一步：解析不到订阅域名。


## DNS 配置

官方字段说明见 [DNS 配置](https://wiki.metacubex.one/config/dns/)，这份配置的 DNS 设计目标：

1. **普通流量尽量不泄露 DNS**：未被策略覆盖的域名默认交给境外 DoH，避免DNS泄露。
2. **CN 域名规则兼顾海内外使用**：`rule-set:CN_geosite` 默认同时填写境内外 DNS；保留海外 DNS 是为了**海外使用配置时的兼容性**。如果主要在大陆使用，可按下文改为只保留国内 DNS，避免 CN 域名被海外解析器解析到海外节点。

### 问题一：默认 DNS 在大陆不可达，订阅拉取不到

Mihomo 下载 HTTP provider（`Node-1`、`Node-2`）前，需要先解析订阅链接里的域名。首次启动时，如果解析这一步失败，订阅直接拉取失败。

可选两种改法。**推荐方案 A。**

<a id="dns-option-a"></a>

#### 方案 A（推荐）：只给订阅域名加国内 DNS 规则

保持 `nameserver` 仍然只有境外 DNS，仅在 `nameserver-policy` 里为**你实际使用的订阅域名**增加一条国内解析规则。下面的完整示例同时包含问题二中将 `CN_geosite` 改为纯国内 DNS 的写法；如果只处理订阅解析，可以保留原来的 `private_geosite`、`CN_geosite` 块。

```yaml
dns:
  nameserver-policy:
    # 新增：只让订阅域名走国内 DNS；把 sub.example.com 换成实际订阅主机名
    'sub.example.com':
      - https://223.5.5.5/dns-query

    # 如果同一主域下有多个订阅主机，可用通配写法替代精确域名：
    # '+.example.com':
    #   - https://223.5.5.5/dns-query

    'rule-set:private_geosite':
      - system
      - https://223.5.5.5/dns-query

    'rule-set:CN_geosite':
      - https://223.5.5.5/dns-query
      - https://1.12.12.12/dns-query
```

要点：

- 把 `sub.example.com` 换成订阅 URL 的真实主机名（`https://` 后到第一个 `/` 之前的部分）。只改这一个占位域名，不要照抄。
- 多个机场使用不同域名时，可以只写一条，用这个机场的节点来连接境外 DNS。
- 只把“拉订阅用的域名”交给了国内 DNS；访问的普通域名仍然默认走境外 `nameserver`，泄露面最小。

#### 方案 B（不推荐长期使用）：把国内 DNS 加进默认解析列表

如果暂时只想让所有域名都能解析，可以在默认 `nameserver` 中直接加入国内 DNS：

```yaml
dns:
  nameserver:
    - https://cloudflare-dns.com/dns-query
    - https://dns.google/dns-query
    # 直接加入国内 DNS：方便，但不防泄露
    - https://223.5.5.5/dns-query
    - https://dns.alidns.com/dns-query
```

或者干脆只保留国内 DNS。两种做法都能缓解“订阅拉不到”，但代价是：

- 未命中策略的**所有域名**都可能向国内 DNS 发起查询，防泄露效果下降；
- 境外域名可能得到受污染或调度不理想的答案。

### 问题二：大陆使用时，CN 域名有小概率被解析到海外

`nameserver-policy` 的 `rule-set:CN_geosite` 块当前是：

```yaml
    'rule-set:CN_geosite':
      - https://cloudflare-dns.com/dns-query
      - https://dns.google/dns-query
      # China DNS
      - https://dns.alidns.com/dns-query
```

**如果主要在大陆使用，可把整个 `CN_geosite` 块改成只含国内 DNS：**

```yaml
    'rule-set:CN_geosite':
      - https://223.5.5.5/dns-query
      # - https://doh.pub/dns-query
```

---

## 导入订阅

### 步骤 1：修改 `Node-1` / `Node-2`

找到 `proxy-providers`，替换 `url`：

```yaml
proxy-providers:
  Node-1:
    <<: *JNTM                 # 继承 interval / health-check，保留
    type: http
    url: "https://你的订阅域名/api/v1/client/subscribe?token=你的令牌"
    path: "./proxy_provider/providers_1.yaml"
    proxy: 🎯默认
    override:
      additional-prefix: "1🐔"
      # 其余 proxy-name 映射保持原样
    filter: "^(?!.*(剩余|到期|官网|迎面走来的你让我如此蠢蠢欲动))"

  Node-2:
    <<: *JNTM
    type: http
    url: "https://你的第二个订阅/api/v1/client/subscribe?token=你的令牌"
    path: "./proxy_provider/providers_2.yaml"
    proxy: 🎯默认
    override:
      additional-prefix: "2🐒"
    filter: "^(?!.*(114514))"
```

## 多订阅

### 新增一个 HTTP 订阅

在 `proxy-providers` 下仿照已有项加一块即可，例如第三个订阅 `Node-3`：

```yaml
proxy-providers:
  # ... Node-1、Node-2 保持原样 ...

  Node-3:
    <<: *JNTM
    type: http
    url: "https://第三个订阅.example/api/v1/client/subscribe?token=令牌"
    path: "./proxy_provider/providers_3.yaml"
    proxy: 🎯默认
    override:
      additional-prefix: "3✈️"
      proxy-name:
        - pattern: "Singapore|新加坡"
          target: "🇸🇬"
        - pattern: "United States|美国"
          target: "🇺🇸"
        - pattern: "Japan|日本"
          target: "🇯🇵"
        - pattern: "Hong Kong|香港"
          target: "🇭🇰"
        - pattern: "Taiwan|台湾"
          target: "🇹🇼"
    filter: "^(?!.*(剩余|到期|官网|流量|过期|Traffic|Expire)).*"
```

1. **provider 名称唯一**：不要重复使用 `Node-3`，也不要和已有名称冲突。
2. **path 唯一**：例如 `providers_3.yaml`，不要复用 `providers_1.yaml`。

#### 常用名称覆写

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `additional-prefix` | 字符串 | 给该 provider 的所有节点名添加固定前缀，例如 `"3✈️"`。用于区分订阅来源；不要包含地区词或旗帜。 |
| `proxy-name` | 列表 | 对节点名做正则替换，每项包含 `pattern`（要替换的正则）和 `target`（替换文本）。例如 Node-1 把 `"新加坡"` 替换为 `"🇸🇬"`；也支持捕获组，如 `pattern: "IPLC-(.*?)倍"`、`target: "iplc x $1"`。 |

> proxy-providers 参数解析见 [官方文档](https://wiki.metacubex.one/config/proxy-providers/)


### 移除订阅

- 把对应 provider 整块注释或删除。

---

### 在图形客户端里使用

Clash Verge Rev、Mihomo Party、FlClash 等使用 Mihomo 内核的客户端都可以作为运行外壳，但要区分两件事：

- 作为**本地配置/本地文件**导入本仓库的 `mihomo.yaml`（或复制到其配置目录后加载），让它保留完整规则；
- 机场的**订阅 URL** 填进配置里的 `proxy-providers`，而不是在客户端里再“导入订阅”生成一份会覆盖本配置的新配置。

不同客户端处理不同；优先使用它提供的“本地文件/高级配置”入口，并确认运行目录中实际生效的 `dns`、`proxy-providers` 和 `proxy-groups` 没有被客户端模板覆盖。

---


## 分流与策略组

### 流量走向

```text
应用流量
  └─ rules（只有一条 MATCH）→ ⚙️路由
       ├─ 🔀规则（rematch 自定义代理）→ sub-rules 从上到下匹配
       │                                  → 各服务组 → 具体节点 / 上游组 / 直连 / 阻断
       └─ 你在 ⚙️路由中手动选择的其他组或节点
```

- `rules:` 只有 `MATCH,⚙️路由`，即几乎所有流量都先交给 `⚙️路由` 选择。
- `🔀规则` 是 `type: rematch` 的自定义代理，绑定 `target-sub-rule: rematch_sub-rule`。在 `⚙️路由` 里选中它，才会进入 `sub-rules` 做服务分流。
- `sub-rules.rematch_sub-rule` 从上到下匹配，命中即停。当前顺序概览：

```text
private_geosite / private_geoip        → DIRECT（内网/私有地址直连）
GoogleFCM_geosite                      → FCM（该组默认 ➡️直连）
SteamCN_geosite                        → China
Steam_geosite                          → Steam
Telegram、Spotify、Meta、GitHub、PikPak、Discord、TikTok、Pornhub、Crypto
Gemini、xAI、Anthropic、OpenAI、YouTube、Netflix、Apple、Microsoft、Google、Cloudflare
                                       → 对应服务组
CN_geoip                               → China
MATCH                                  → 🌐其他（兜底）
```

- 因为规则顺序很重要，自定义规则时要连同 `rule-providers`、`sub-rules` 一起看；不要只改 `rules:` 顶层。
- 国内域名解析走 `CN_geosite`（DNS 策略），国内 IP 路由走 `CN_geoip`（`sub-rules`），二者不是同一个规则集。

### 策略组速览

| 策略组 | 作用 / 使用建议 |
| --- | --- |
| `⚙️路由` | 总入口选择器。默认在 `🔀规则` 上时启用服务分流；选具体节点/组则把这部分流量固定走该出口。 |
| `🔀规则` | rematch 代理，配合 `sub-rules` 实现按服务、按国内 IP 的自动分流。 |
| `🎯默认` | 主出口选择器，也是多数服务组、`proxy-providers` 下载以及各子组引用的上游组。一般先把它选到一个可用节点或自动组。 |
| `🌐其他` | `sub-rules` 最终兜底目标，未命中任何规则的流量走这里。 |
| `China` / `🇨🇳...` | 国内 IP / 国内节点相关的选择，内含手动、故障转移、自动等子组；按你订阅里是否有回国/国内节点来选。没有国内节点时不要指望它直连，应改成 `➡️直连` 或别的可用组。 |
| 服务组（`Telegram`、`OpenAI`、`Google`、`GitHub`、`Steam` 等） | 每个服务单独选出口。多数默认继承自 `Select_General`（默认 `🎯默认`），可针对某服务切换地区或直连。`FCM` 默认直连。 |
| 地区组（`🇸🇬`、`🇺🇸`、`🇯🇵`、`🇰🇷`、`🇭🇰`、`🇹🇼`、`🇨🇳`；完整版还有 `🇨🇦`、`🇦🇺`、`🇬🇧`、`🇫🇷`、`🇩🇪`） | 每个地区下有 `手动选择`、`故障转移`、`自动选择`、`负载均衡`（完整版）等组，可把服务组指向这些组，而不是固定单节点。 |
| 预设组 `🟧A手动选择` / `🟦B手动选择`、`🟠A故障转移` / `🔵B故障转移`、`🔶A自动选择` / `🔷B自动选择` | 两套快捷预设：A 默认以新加坡开头，B 默认以美国开头。把服务组指向预设组，可以一键整体切换地区策略。 |
| `🧩手动其他`、`📋手动全部`、`🧩故转其他`、`📋故转全部`、`🧩自动其他`、`📋自动全部`、`🧩均衡其他`、`📋均衡全部` | “其他”组按 `FilterOthers` 排除已知地区；“全部”组包含全部非 `🔀规则` 节点。用于兜底或测速全部节点。 |
| `中转`、`落地`、`🔗链式代理`、`⛔静默阻断`、`↩️绕过`、`↩️单条绕过` | 完整版隐藏/高级组。`中转` 默认 `⛔阻断`；链式用法见上文。普通代理不需要动这些。 |

### 组类型与行为

| 类型 | 行为 |
| --- | --- |
| `select` | 手动选择，`profile.store-selected: true` 会记住上次选择。首次没有记录时选第一项或 `default-selected` 指定的项（具体以面板显示为准）。 |
| `url-test` | 对组内节点测速，选择延迟最低者；默认 `tolerance: 50` ms，`interval: 300` 秒，`lazy: true`，URL 为 `https://www.gstatic.com/generate_204`，期望 204。 |
| `fallback` | 按列表顺序使用第一个健康检查通过的节点；前面节点挂了自动切下一个。 |
| `load-balance` | 完整版提供，`strategy: consistent-hashing`，按一致性哈希把连接分布到多个节点，适合下载类场景，但可能让同一网站的登录态/地区漂移，按需使用。 |
| `rematch` | 仅 `🔀规则` 使用，把匹配交给 `sub-rules`。 |

每个组的 `include-all: true` 会自动纳入所有节点和 provider 的节点；`filter` 正则再做地区/其他筛选。`FilterSG` 等会排除 `🔗` 开头和中转/落地节点，也排除 `🔀规则`，避免把代理组自身当作普通节点递归引用。

### 常见调整

- **只用某个节点**：在 `⚙️路由` 或相应服务组里直接选节点（节点名带 `1🐔`、`2🐒` 等前缀标明来源）。
- **某服务换地区**：在对应服务组里选择目标地区组，例如 `OpenAI` 选 `🇯🇵自动选择`；或先在地区组里手动选好节点。
- **想全部走同一出口**：在 `⚙️路由` 里选 `🎯默认` 或某个具体节点/地区组即可；此时不再按服务分流，因为总入口已经绕过了 `🔀规则`。
- **某服务强制直连**：在该服务组里选择 `➡️直连`；强制阻断选 `⛔阻断`。`↩️绕过`/`↩️单条绕过` 是 PASS 类高级行为，普通使用可忽略。
- **更新节点后分组为空**：先看 provider 是否拉到节点、节点名是否包含地区关键词/旗帜，再检查 `Filter*` 正则。

---

## 常见问题排查

### 订阅更新失败 / provider 一直为空

按顺序检查：

1. **DNS**：日志里若出现 `lookup`、`no such host`、`i/o timeout`，先按方案 A 给订阅域名加国内 DNS 规则；`default-nameserver` 里加国内 DNS 不等于方案 A。
2. **首次启动没有可用节点**：`proxy: 🎯默认` 还没有节点可用，按“首次启动”临时 `DIRECT` 或先用 `file` provider。
3. **订阅地址/令牌**：令牌过期、被重置、套餐到期；浏览器直接打开 URL 看返回是否是 Clash/Mihomo YAML。
4. **地址格式**：返回 JSON 或 HTML 登录页，并非 Mihomo 可解析的 YAML。
5. **filter 过严**：排除规则把正常节点也过滤了；临时去掉 `filter` 测试。

### 国内网站慢 / 显示海外定位 / 偶尔打不开

- 如果你在大陆使用，检查 `rule-set:CN_geosite` 是否仍混有 Cloudflare、Google，并按问题二改成纯国内 DNS；海外使用保留混合配置即可。
- 检查 `CN_geosite.mrs` 是否成功加载、是否被 `MATCH,real-ip` 以外的因素影响。
- 检查 `China` 组选中的是不是一个可用的国内/回国节点；没有国内节点时可改为 `➡️直连` 或换其他组。

### 海外网站慢 / 疑似 DNS 泄露

- 确认 `nameserver` 没有被加入国内 DNS（方案 B 应只作临时）。
- 确认 `respect-rules: true` 与 `proxy-server-nameserver` 同时存在。
- 在面板的连接/日志中确认目标域名命中的是直连还是代理。

### 启动失败

- **内核版本过低**：升级到 Mihomo v1.19.33+，尤其是 `mips` TUN 栈、`rematch`、规则模式 `fake-ip-filter` 需要较新版本。
