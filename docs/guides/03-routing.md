> 原文同步自 [claude403.com](https://claude403.com/guide/routing/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# 规则分流配置

让电脑和手机访问 Claude 的流量都走同一个节点，代理断了也不直连。这里用 TUN、Fake IP 和嗅探，设置交给本地 Codex，最后用检测页验收。

本篇速览

- **想省事选全局模式**：做完 [02 · 基础网络配置](#transport)，跳过第 03 节，直接去 [05 · 验收](#check)。
- **想国内直连选规则模式**：按顺序做完第 02、03 节，再去 [05 · 验收](#check)。
- **其余按需**：[04 · 断线保护](#fail-closed)、[06 · 手机接入](#mobile-access)和 [07 · 排查](#troubleshoot)需要时再看。开始前可点开上方「我的配置」填一次 VPS 名和策略组名，全页指令自动替换。
- **边界说明**：Anthropic 不公开风控规则，本篇按工程分流机制与常见踩坑整理，目标是杜绝国内出口/DNS/IPv6 泄露，不保证 100% 不封。

<a id="mode"></a>

## 01 · 先开 TUN，再选全局或规则

**不管选全局还是规则模式，TUN、Fake IP 和嗅探三样都要开，同时关掉系统代理。**开了 TUN，整台电脑的 TCP、UDP 和 DNS 才会统一进代理客户端；Fake IP 和嗅探负责还原域名，规则模式再加 IP 段、ASN 和进程规则兜底。照第二篇 [05 · 导入节点](./02-network.md#client) 做过的话，系统代理已经关了，第 02 节会再核对一次。

先决定平时用哪种模式：

- **全局模式**：所有流量都走你的 VPS，步骤最少。做完第 02 节直接跳过第 03 节去验收。缺点是国内应用也会绕到 VPS，接了住宅出口的话流量消耗更快。
- **规则模式**：Claude 走 VPS，国内网站和应用照常直连，省 VPS 流量。多做一步第 02 节的 DNS 分流和第 03 节的 Claude 规则。

**策略组只放一个节点（推荐照做）：**第 02 节会让 Agent 建一个手动选择的策略组 `<your_group_name>`（默认叫 `Claude`），里面只放你在第二篇起名的 `<your_vps_name>`，不放直连、不自动测速、不故障转移。节点挂了就干脆连不上，不会偷偷切线，出口固定也好排查。

**客户端里只留自建 VPS 节点，别同时挂机场订阅。**订阅更新可能覆盖或挤掉你自己的规则，规则漏掉时 Claude 也会跑去机场出口。能移除就移除，实在暂时移不掉至少关掉订阅自动更新。

<details>
<summary>展开看：为什么只开系统代理不够？</summary>

- **系统代理管不全**：它只覆写系统设置，基本只管认这项设置的 HTTP/HTTPS（TCP）。QUIC（UDP 443）、WebRTC 和 DNS 查询会绕开客户端直连，网页测着正常、应用里仍可能漏。
- **规则对 TCP 和 UDP 都生效**：前提是流量进了客户端（靠 TUN）且节点开了 UDP（第 02 节配）。外层走 TCP 也能转 UDP，见 [代理外层用 TCP 是否代表 UDP 被阻止](../faq.md#faq-tcp-udp)。
- **全局模式没开 TUN 也一样会漏**：全局只是把进了客户端的连接全发给节点，没进来的 UDP 和 DNS 照样直连。

相关概念见 FAQ：[系统代理、TUN、全局和规则的区别](../faq.md#faq-proxy-modes) · [开了 TUN 为什么拿不到域名](../faq.md#faq-tun-domain) · [Fake IP 是什么](../faq.md#faq-fake-address) · [嗅探是什么](../faq.md#faq-sniffing)

</details>

<a id="transport"></a>

## 02 · 把 TUN、UDP、DNS、嗅探和 IPv6 交给 Codex

全局和规则模式共用下面这条指令。Agent 会自己识别你的客户端和版本，按对应语法配好策略组 `<your_group_name>`、TUN、Fake IP、嗅探、三路 DNS（代理走远端解析、直连走国内 DoH、局域网走系统 DNS）以及关闭客户端内核与 DNS 两处 `ipv6: false`。

交给 Agent 配置客户端的 TUN、Fake IP、嗅探、DNS 与 IPv6 全局和规则模式通用，附 Clash / Mihomo 参考配置，Agent 会自动适配你的客户端

<details>
<summary>查看完整指令</summary>

```
检查并调整我电脑上正在用的代理客户端（你自己查出是哪个客户端、什么版本）。我的 VPS 节点叫 <your_vps_name>，我用的是 <全局或规则> 模式：
1. 先备份当前配置。改动写在订阅更新不会覆盖的地方，其他节点和规则保持不动。
2. 确认有一个策略组，名字是 <your_group_name>，手动选择，只包含节点 <your_vps_name>，没有就新建，已有的不要改名；全局和规则模式都要有。组里不要放 DIRECT，也不要用自动测速或故障转移。后面的 DNS 查询和分流规则都发往策略组 <your_group_name>。
3. 确认 TUN 模式已开启、系统代理已关闭，两样不要同时开。需要我授权的地方告诉我。
4. UDP：客户端的 UDP 转发和节点的 UDP 都打开，让 UDP 也走节点；节点的 UDP 封装用 XUDP，Mihomo 内核不写也默认是 XUDP，其他客户端按它的写法确认或显式写上；节点不支持 UDP 时拒绝，不要回落到直连。
5. TUN、嗅探和 DNS 按下面的参考配置设置：Fake IP 模式，由客户端接管本机的 DNS 查询，走代理的域名交给 VPS 端解析；客户端自己要解析的查询用 DoH 经策略组 <your_group_name> 发出；局域网名字交给系统 DNS。节点地址是域名时，节点域名要有直连解析的途径，避免解析循环。
6. 在客户端里关闭 IPv6，让流量只走 IPv4：参考配置顶层的 ipv6: false 关的是客户端内核的 IPv6；dns 段里的 ipv6: false 只是不返回 IPv6 地址，不等于 IPv6 流量被接管，两处都要按客户端的写法设上。
7. 如果我用规则模式，按规则判定直连的连接用国内 DoH 解析（参考配置里的 direct-nameserver）；按 IP 匹配的规则加 no-resolve，不在本地触发解析。
8. 如果我用全局模式，把全局出口（GLOBAL）选为策略组 <your_group_name>。
9. 本机装了 Tailscale 的，确保 100.64.0.0/10 和 Tailscale 进程直连，不被 TUN 接管。
10. 检查并关闭我常用浏览器的“安全 DNS”（DoH），让浏览器的查询交给代理客户端。
完成后告诉我改了哪些地方、怎么恢复。

参考配置如下，按我的客户端适配，没有对应项的告诉我：
ipv6: false                      # 客户端内核不处理 IPv6

tun:
  enable: true
  stack: mixed
  auto-route: true
  dns-hijack: [any:53]           # 接管本机所有 DNS 查询

sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true     # 用嗅探出的域名替换目标，交给 VPS 解析
  sniff:
    TLS: {ports: [443, 8443]}
    HTTP: {ports: [80, 8080-8880]}
    QUIC: {ports: [443]}

dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter: ['+.lan', '+.local', 'geosite:private']
  default-nameserver: [223.5.5.5, 119.29.29.29]             # 只解析下面 DoH 服务器自己的域名
  proxy-server-nameserver: ['https://223.5.5.5/dns-query']  # 节点地址是域名时才需要
  nameserver:                                                # 默认：国外 DoH，经策略组 <your_group_name> 发出
    - 'https://1.1.1.1/dns-query#<your_group_name>'
    - 'https://8.8.8.8/dns-query#<your_group_name>'
  direct-nameserver:                                         # 按规则判定直连的连接，用国内 DoH 解析
    - https://223.5.5.5/dns-query
    - https://doh.pub/dns-query
  nameserver-policy:                                         # 局域网名字交给系统（路由器）DNS
    '+.lan,+.local': system
```

</details>

**怎么算过：**Agent 改完并重载客户端后，去第一篇 [05 · 清除 DNS 缓存](./01-clean-start.md#dns-cache) 清一次系统和浏览器缓存，同时关掉浏览器的“安全 DNS”，防止浏览器绕过客户端 DNS 模块自己直连解析。具体效果留到 [05 · 验收](#check) 统一核对。

关掉 IPv6 只是为了防止 IPv6 绕开只跑 IPv4 的节点直连，不是 IPv6 本身有问题；系统层面有没有漏 IPv6 到第 05 节第 6 步查。

<details>
<summary>展开看：TCP、UDP、DNS 在两种模式下怎么走（流向图与对照表）</summary>

- 走节点（经 VPS）
- 直连
- 本机处理

<a id="flow-rule"></a>

规则模式

指向策略组 `<your_group_name>` 的规则放在所有规则最前面

TCP

1. 应用
2. TUN 接管
3. 客户端按规则匹配

- 1. 命中 Claude 规则
  2. 策略组 `<your_group_name>`
  3. 节点 `<your_vps_name>`
  4. Claude
- 1. 命中直连规则（国内网站等）
  2. 直连
- 1. 其余
  2. 按你的需要直连或走节点 `<your_vps_name>`

节点就是你的 VPS。如果接了住宅出口，进了节点的流量都会再从住宅 IP 出去。

UDP

1. 应用
2. TUN 接管
3. 客户端按规则匹配

- 1. 命中 Claude 规则
  2. 策略组 `<your_group_name>`
  3. 装进到 VPS 的 TCP 连接转发（XUDP）
  4. VPS
- 1. 命中直连规则
  2. 直连，原生 UDP，速度不受影响

同一套规则对 UDP 同样生效。如果 VPS 接了不支持 UDP 的住宅出口，进了节点的 UDP 会在 VPS 上被拦掉。

DNS

1. 应用发出查询
2. TUN 劫持 53 端口

- 1. 其他域名
  2. 立即返回 Fake IP（198.18.x.x）
  3. 连接时还原成域名（嗅探补漏）
  4. 按规则匹配

  - 1. 命中策略组 `<your_group_name>`
    2. 域名交给 VPS 解析，本机不解析
  - 1. 命中直连规则
    2. 国内 DoH 解析（`direct-nameserver`）
    3. 直连
- 1. 局域网名字（`.lan` / `.local`）
  2. 交给系统解析

客户端自己需要解析时，经策略组 \<your\_group\_name\> 发 DoH（1.1.1.1 / 8.8.8.8）。

Claude 走节点，国内照常直连。

<a id="flow-global"></a>

全局模式

全局出口选策略组 `<your_group_name>` 或节点 `<your_vps_name>`

TCP

1. 应用
2. TUN 接管
3. 不看规则
4. 节点 `<your_vps_name>`
5. VPS

国内网站也会绕到 VPS。如果接了住宅出口，全部流量都从住宅 IP 出去，住宅流量消耗更大。

UDP

1. 应用
2. TUN 接管
3. 不看规则
4. 全部装进到 VPS 的 TCP 连接转发（XUDP）
5. VPS

国内应用的 QUIC、语音和视频也会走节点，速度会变慢。如果 VPS 接了不支持 UDP 的住宅出口，这部分 UDP 会在 VPS 上被拦掉。

DNS

1. 应用发出查询
2. TUN 劫持 53 端口

- 1. 其他域名
  2. 立即返回 Fake IP（198.18.x.x）
  3. 连接时还原成域名（嗅探补漏）
  4. 域名交给 VPS 解析
- 1. 局域网名字（`.lan` / `.local`）
  2. 交给系统解析

全部走节点，最省心，国内应用会慢。

|  | 全局模式 | 规则模式 |
| --- | --- | --- |
| 策略组 `<your_group_name>` | 只放节点 `<your_vps_name>`，手动选择，不放直连、不自动测速、不故障转移。 | 只放节点 `<your_vps_name>`，手动选择，不放直连、不自动测速、不故障转移。 |
| DNS | 走代理的域名交给 VPS 解析，本地不做真实解析。客户端自己要解析时，用 DoH 经策略组 `<your_group_name>` 发出。局域网名字交给系统 DNS。 | 走代理的域名交给 VPS 解析，本地不做真实解析。客户端自己要解析时，用 DoH 经策略组 `<your_group_name>` 发出。局域网名字交给系统 DNS。 |
| DNS 分流 | 不需要，没有直连的连接。 | 按规则判成直连的连接用国内 DNS 解析。 |
| UDP | 进了客户端的 UDP 全部发给节点，经 TCP 转发，速度较慢。 | 命中 Claude 规则的 UDP 发给节点，直连的国内网站照常直连。 |
| 嗅探 | 开启 TLS、HTTP、QUIC 嗅探，Fake IP 没还原出域名时按 SNI / Host 补上。 | 开启 TLS、HTTP、QUIC 嗅探，Fake IP 没还原出域名时按 SNI / Host 补上。 |
| IPv6 | 在客户端里关闭，只走 IPv4：顶层和 dns 段的 `ipv6: false` 都设上。 | 在客户端里关闭，只走 IPv4：顶层和 dns 段的 `ipv6: false` 都设上。 |

</details>

<a id="udp-over-tcp"></a>

### 如果国内应用发图、语音或看视频变慢

走节点的 UDP 会装在到 VPS 的 TCP 连接里转发，比直连慢（如果接了不支持 UDP 的住宅出口，进节点的 UDP 会在 VPS 上直接被拦掉，见[第二篇 04 节](./02-network.md#stability)）。全局模式下国内应用也会走节点；如果介意，切到规则模式，再让 Agent 把常用国内应用设成直连：

交给 Agent 把常用国内应用设为直连 仅规则模式需要，避免微信、视频等国内应用的 UDP 绕路

<details>
<summary>查看完整指令</summary>

```
帮我把常用的国内应用设为直连，让它们的 UDP 不经节点。先查清我电脑上正在用的是哪个代理客户端、什么版本，再按它的语法来：
1. 查出我电脑上装了哪些常用的国内社交、视频、网盘类应用，列给我看。
2. 给这些应用加直连规则：按进程名，或者按它们的域名，用客户端支持的写法。
3. 规则放在指向策略组 <your_group_name> 的规则之后、其他规则之前。不要动 Claude 规则，也不要改策略组 <your_group_name>。
4. 改之前先备份当前配置。
5. 改完告诉我加了哪些规则、各对应哪个应用，以及怎么撤销。
```

</details>

<a id="clash-rules"></a>

## 03 · 规则模式：把 Claude 规则交给 Codex 规则模式

**常开全局模式直接跳过这一节**，往下看 [05 · 验收](#check)（需要断线保护再看第 04 节）。

把 Claude 的域名、IP 段、ASN 和进程兜底规则全放到所有规则最前面，统一指向策略组 `<your_group_name>`（只有第一行 Anthropic 的 IPv6 段直接 `REJECT`，逼它退回 IPv4）。清单里也顺带放进了 `claude403.com`、`ipleak.net`、`browserleaks.com` 和 2 台测 WebRTC 用的 STUN 域名（其余 STUN 故意不放，用来测规则外连接）。

交给 Agent 写入 Claude 分流规则（域名、IP、ASN 与进程兜底） 放所有规则最前面，Agent 会按你的客户端语法转换

<details>
<summary>查看完整指令</summary>

```
把下面这组规则加进我电脑上正在用的代理客户端的当前配置。先查清是哪个客户端、什么版本，再按它的语法来：
1. 先备份当前配置。规则放在所有规则的最前面，顺序不变。
2. 规则末尾的 <your_group_name> 指策略组 <your_group_name>，就是之前建好的、只含节点 <your_vps_name> 的手动选择组；找不到这个策略组就先停下告诉我，不要另建、改名或改用其他组。第一条 IPv6 规则的去向是 REJECT，不要改成策略组。
3. 客户端语法和下面不同的，按它的语法转换，不要漏掉任何一条。
4. GEOSITE 和 IP-ASN 规则需要客户端加载对应的数据库，先确认数据库可用、分类能匹配上；客户端不支持的就跳过这几条并告诉我。
5. 最后几条是按进程匹配的兜底规则，需要客户端支持按进程匹配（保留第一行的 find-process-mode，或客户端里的等效设置）；不支持的客户端跳过这几条并告诉我。如果我的 Claude Code 是用 npm 装的（进程名是 node），也告诉我。
6. 规则写在订阅更新不会覆盖的地方，其他节点和规则保持不动；TUN、UDP、DNS、嗅探和 IPv6 的设置保持现状。
完成后告诉我改了哪些地方、怎么恢复。

规则如下，按我的客户端适配，没有对应项的告诉我：
find-process-mode: always

rules:
  # Anthropic 的 IPv6 段直接拒绝，让 Claude 改走 IPv4
  - IP-CIDR6,2607:6bc0::/32,REJECT,no-resolve
  # 核心域名
  - DOMAIN-SUFFIX,anthropic.com,<your_group_name>
  - DOMAIN-SUFFIX,claude.ai,<your_group_name>
  - DOMAIN-SUFFIX,claude.com,<your_group_name>
  - DOMAIN-SUFFIX,clau.de,<your_group_name>
  - DOMAIN-SUFFIX,claudemcpclient.com,<your_group_name>
  - DOMAIN-SUFFIX,claudemcpcontent.com,<your_group_name>
  - DOMAIN-SUFFIX,claudeusercontent.com,<your_group_name>
  # CDN 与基础设施
  - DOMAIN,anthropic.com.cdn.cloudflare.net,<your_group_name>
  - DOMAIN,servd-anthropic-website.b-cdn.net,<your_group_name>
  # 认证与内容服务
  - DOMAIN,anthropic.auth0.com,<your_group_name>
  - DOMAIN,anthropic-com.ghost.io,<your_group_name>
  - DOMAIN,challenges.cloudflare.com,<your_group_name>
  - DOMAIN-SUFFIX,hcaptcha.com,<your_group_name>
  - DOMAIN-SUFFIX,withpersona.com,<your_group_name>
  # 监控与数据上报
  - DOMAIN-SUFFIX,sentry.io,<your_group_name>
  - DOMAIN-SUFFIX,statsigapi.net,<your_group_name>
  - DOMAIN-SUFFIX,segment.io,<your_group_name>
  - DOMAIN-SUFFIX,growthbook.io,<your_group_name>
  - DOMAIN,browser-intake-us5-datadoghq.com,<your_group_name>
  - DOMAIN-KEYWORD,datadog,<your_group_name>
  - DOMAIN-KEYWORD,sentry,<your_group_name>
  - DOMAIN-KEYWORD,sift,<your_group_name>
  # 支付
  - DOMAIN-SUFFIX,stripe.com,<your_group_name>
  - DOMAIN-SUFFIX,stripe.network,<your_group_name>
  - DOMAIN-SUFFIX,stripecdn.com,<your_group_name>
  # 客服与第三方组件
  - DOMAIN-SUFFIX,intercom.io,<your_group_name>
  - DOMAIN-SUFFIX,intercomcdn.com,<your_group_name>
  - DOMAIN-SUFFIX,usefathom.com,<your_group_name>
  # 域名分类（需要客户端已加载 geosite 数据库）
  - GEOSITE,anthropic,<your_group_name>
  - GEOSITE,category-ntp,<your_group_name>
  # 检测页（用于第 05 节验证分流）
  - DOMAIN-SUFFIX,claude403.com,<your_group_name>
  - DOMAIN-SUFFIX,ipleak.net,<your_group_name>
  - DOMAIN-SUFFIX,browserleaks.com,<your_group_name>
  - DOMAIN,stun.l.google.com,<your_group_name>
  - DOMAIN,stun.cloudflare.com,<your_group_name>
  # IP 段 / ASN 兜底
  - IP-CIDR,160.79.104.0/21,<your_group_name>,no-resolve
  - IP-ASN,399358,<your_group_name>,no-resolve
  # 进程兜底：Claude 应用和 Claude Code 发出的、上面没匹配到的连接
  # macOS：Claude 应用包内所有进程，包括 Helper、更新器等
  - 'PROCESS-PATH-REGEX,(?i).*/Claude[.]app/Contents/.*,<your_group_name>'
  # macOS / Linux / Windows：Claude 主进程及原生 Claude Code
  - 'PROCESS-NAME-REGEX,(?i)^claude([.]exe)?$,<your_group_name>'
  # Claude Helper 及其 Renderer / GPU 等变体
  - 'PROCESS-NAME-REGEX,(?i)^claude helper(.*)?$,<your_group_name>'
  # macOS / Linux：独立 Claude Code 的版本安装目录
  - 'PROCESS-PATH-REGEX,.*/[.]local/share/claude/versions/.*,<your_group_name>'
  # 下方保留原有其他规则和最终 MATCH 规则
```

</details>

**怎么算过：**Agent 写入规则并确认排在全部规则最前面、语法校验通过，具体走线留到 [05 · 验收](#check) 核对。

<details>
<summary>展开看：这些规则分别管什么</summary>

### 核心域名

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `anthropic.com` | 域名后缀 | Anthropic 主站及 API，包含 api.anthropic.com、cdn.anthropic.com、mcp.anthropic.com、console.anthropic.com、workbench.anthropic.com。 |
| `claude.ai` | 域名后缀 | Claude 网页与相关账号服务。 |
| `claude.com` | 域名后缀 | Claude 产品网站、平台与文档等入口。 |
| `clau.de` | 域名后缀 | 短链接与跳转入口。 |
| `claudemcpclient.com` | 域名后缀 | MCP 客户端相关通信。 |
| `claudemcpcontent.com` | 域名后缀 | MCP 内容与交互组件资源。 |
| `claudeusercontent.com` | 域名后缀 | 用户内容、附件等资源。 |

### CDN 与基础设施

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `anthropic.com.cdn.cloudflare.net` | 精确域名 | Cloudflare CDN 主机。 |
| `servd-anthropic-website.b-cdn.net` | 精确域名 | 网站静态资源 CDN。 |

### 认证与内容服务

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `anthropic.auth0.com` | 精确域名 | Auth0 托管认证入口。 |
| `anthropic-com.ghost.io` | 精确域名 | Ghost 托管的博客／内容服务。 |
| `challenges.cloudflare.com` | 精确域名 | Cloudflare 人机验证组件。打开 Claude 时弹出的验证从这里加载。验证过程中出口一变，这次验证就会失效，所以和 Claude 走同一出口。出口一致时，也可能因为浏览器设置等别的原因反复验证。 |
| `hcaptcha.com` | 域名后缀 | hCaptcha 人机验证组件。注册等环节可能出现，和 Claude 走同一出口。 |
| `withpersona.com` | 域名后缀 | Persona 证件与自拍验证页。被要求身份验证时从这里加载，和 Claude 走同一出口。 |

### 监控与数据上报

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `sentry.io` | 域名后缀 | Sentry 错误监控域名。 |
| `statsigapi.net` | 域名后缀 | Statsig 功能开关与实验服务。 |
| `segment.io` | 域名后缀 | Segment 数据上报。 |
| `growthbook.io` | 域名后缀 | GrowthBook 功能开关。 |
| `browser-intake-us5-datadoghq.com` | 精确域名 | Datadog 浏览器性能上报接收地址。 |
| `datadog` | 域名关键词 | 补充匹配其他 Datadog 接收主机。 |
| `sentry` | 域名关键词 | 补充匹配带 sentry 的主机名。 |
| `sift` | 域名关键词 | 补充匹配 Sift 相关主机名。关键词本身不能证明服务归属。 |

### 支付

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `stripe.com` | 域名后缀 | Stripe 付款页脚本与接口，如 js.stripe.com、api.stripe.com。 |
| `stripe.network` | 域名后缀 | Stripe 付款页的风控与设备识别，如 m.stripe.network。 |
| `stripecdn.com` | 域名后缀 | Stripe 付款页静态资源。 |

### 客服与第三方组件

| 域名 | 匹配方式 | 用途 |
| --- | --- | --- |
| `intercom.io` | 域名后缀 | Intercom 客服组件与通信。 |
| `intercomcdn.com` | 域名后缀 | Intercom 组件静态资源。 |
| `usefathom.com` | 域名后缀 | Fathom 访问统计脚本与上报。 |

### 域名分类、IP 段与 ASN

- `GEOSITE,anthropic`：社区维护的 Anthropic 域名分类，补上面清单遗漏。
- `GEOSITE,category-ntp`：常见 NTP 时间服务器走节点。NTP 只同步 UTC、报文不含时区，保守留着，依赖第 02 节开启的 UDP 代理。
- `IP-CIDR`：Anthropic IPv4 段兜底。
- `IP-CIDR6`：Anthropic IPv6 段放第一行直接拒绝（REJECT），让 Claude 退回 IPv4。
- `IP-ASN,399358`：按 Anthropic 自治系统号兜底。

GEOSITE 和 IP-ASN 依赖客户端加载对应数据库；IPv6 拒绝、IPv4 段和 ASN 均带 `no-resolve`，防止为匹配规则先在本地解析一次。

### 进程兜底

| 规则 | 匹配对象 |
| --- | --- |
| `.*/Claude[.]app/Contents/.*` | Claude.app 包里的全部进程，包括 Helper、更新器和浏览器扩展桥接。 |
| `^claude([.]exe)?$` | 名为 claude 或 claude.exe 的进程，覆盖桌面版主进程、原生 Claude Code 和编辑器插件自带的 claude。 |
| `^claude helper(.*)?$` | Claude Helper 的各个变体（Renderer、GPU 等）。 |
| `.*/[.]local/share/claude/versions/.*` | `~/.local/share/claude/versions` 下的原生 Claude Code。 |

npm 装的 Claude Code 进程名是 `node`，进程规则抓不到（只能靠域名规则兜住），建议换原生安装。Claude Code 调起的外部命令和单独跑的 MCP 插件同理，只要访问 Anthropic 域名就会命中域名规则。手机客户端一般不支持按进程匹配。

</details>

<a id="fail-closed"></a>

## 04 · 代理断开时不让 Claude 直连 可选

**看情况再上（Fail-Closed）：**代理客户端崩溃、更新重启或 TUN 掉线时，以及**笔记本合盖休眠再唤醒的前一两秒**（代理通道可能尚未重建），后台桌面端或打开的网页心跳可能短暂走本地直连，界面还没弹出超时前握手包就已经发出去。本节需要额外配置规则，想省事可以先跳过，养成“休眠唤醒先看代理图标、代理断了不开 Claude”的习惯；想防后台静默漏连，再按下面配 Fail-Closed。

前面的单节点策略组和开机自启顺序已经管住了正常运行时。补上“中途断线”这一截有四种常见路子，让 Agent 查完你的系统和客户端再挑方案：

- **靠使用习惯**：零改动，但客户端后台崩了你可能没察觉。
- **只给 Claude 指定本机代理端口**：代理一停端口立刻拒绝；缺点是只管认代理变量的进程，桌面版从 Dock 启动不一定吃，且和 TUN 共存要先理清。
- **按程序设防火墙规则**：最彻底，锁死 Claude 只能走代理路径；缺点是配错会直接连不上，且程序更新后路径可能变。
- **监控 + 自动退出/提醒**：发现断线再动作，中间仍可能有瞬间漏包，适合搭配上面用。

交给 Agent 评估并配置代理断线防直连（Fail-Closed） 先查清你的系统与客户端给出方案，配完会用替身目标做抓包验证

<details>
<summary>查看完整指令</summary>

```
我的代理客户端开着 TUN 模式，节点是 <your_vps_name>。先查清我的系统和代理客户端版本，再按它们的情况选方案。目标是：代理客户端没运行、崩溃或 TUN 断开时，Claude 桌面版和 Claude Code 的连接直接失败，不能从本地网络直连出去。
1. 先说明你打算用哪种方式、会改哪些地方、对日常使用有什么影响、怎么完全撤销，等我确认后再动手。
2. 改之前先备份要改的配置。
3. 不要动我的其他程序和全局代理设置。
4. 改完带我验证，全程不打开 Claude 应用、不运行 claude：
   - 先让我完全退出 Claude 应用和 Claude Code，再退出代理客户端。
   - 用替身目标验证：把同一套阻断机制临时也套到一个和 Anthropic 无关的测试目标上（例如 ipleak.net，或按你选的方案换成别的地址或程序）。代理客户端退出后访问替身目标，应当连不上。
   - 代理退出期间，在本机物理网卡上抓包，确认没有任何发往 Anthropic IP 段（160.79.104.0/21、2607:6bc0::/32）的包。这一步只看后台有没有残留的 Claude 进程在连，不要主动发起请求。
   - 让我重新打开代理客户端，确认替身目标能正常打开，然后撤掉替身规则。
   - 确认分流规则和策略组 <your_group_name> 都已恢复、当前选中节点 <your_vps_name> 之后告诉我。这时也先不要让我打开 Claude 应用，后面验收通过后再打开。
把每一步的结果告诉我。
```

</details>

**怎么算过（千万别拿真实 Claude 测试）：**彻底退出 Claude 和代理客户端 → 用非 Anthropic 替身目标（如 `ipleak.net`）测出连不上 → Agent 在物理网卡抓包确认没有发往 Anthropic IP 段的包 → 重开代理、撤掉替身规则并核对策略组恢复正常。此时仍先别开 Claude，等第 05 节验收过再开。

<details>
<summary>没有明确证据让 Claude 读到代理设置，会增加封号风险</summary>

软件读得到代理设置，不等于服务端就会按它封号。Claude Code 官方文档里就有用代理环境变量配置网络的说明，也有人直接让 Claude 帮忙改代理配置，半年来一直稳定使用。

> 「我都直接让 Claude 优化我的 Surge 配置，它知道 Anthropic 流量会走代理」
>
>
>
> 「我简单总结下我目前为止使用的方式，过去半年一直稳定使用」
>
>
>
> — [wangray](https://x.com/wangray/status/2105658146685608265)（反例 · 2026-10-01）

</details>

<a id="check"></a>

## 05 · 验收

**本节重点看四张核心卡：**打开[出口检测](https://claude403.com/check/)，确认**出口、DNS、WebRTC、IPv6** 四项全部通过。“时区和语言”属于可选保守项，没改时检测页只会标黄“需要确认”、不会拉红整页，想对齐再看下一篇 [04 · 时区和语言](./04-locale-privacy.md)。

1. **切到你平时用的模式**：平时用规则模式就保持规则模式测，别切全局，否则测不出规则有没有生效。
2. **核对实际生效的运行时配置**：配置文件写对不等于真生效，客户端界面开关或覆写脚本可能把它盖掉。**请新开一个 Agent 会话**发下面这条（别用刚改配置的会话，防止它按记忆确认），同时核对客户端里没有残留机场订阅：

   交给 Agent 新开会话核对运行中的客户端配置 附第 02、03 节参考配置，对不上就改完再开新会话复查

   <details>
   <summary>查看完整指令</summary>

   ```
   这是一次独立核对。读取我电脑上正在用的代理客户端当前实际生效的运行时配置（是哪个客户端、什么版本你自己查），不要只看配置文件：可以用客户端的控制接口、运行时配置查看功能，或它最终生成的配置。只读，不要修改任何设置。
   1. 拿下面两份参考配置逐条对照运行时配置：参考里的每一个字段、每一条规则，运行时里有没有、值是否一致、顺序是否一致，Claude 相关规则必须在所有规则最前面。客户端语法不同的，按语义对应。第一份管 TUN 和 DNS 劫持、嗅探（TLS、HTTP、QUIC）、Fake IP 与 DoH、直连域名的国内 DNS、IPv6 关闭；第二份是分流规则，全局模式下不看规则，第二份跳过，在表里注明。
   2. 系统代理已关闭。
   3. 策略组 <your_group_name> 是只含节点 <your_vps_name> 的手动选择组，没有 DIRECT、自动测速或故障转移，当前选中节点 <your_vps_name>。
   4. 当前模式是 <全局或规则>；全局模式下全局出口选的是策略组 <your_group_name> 或节点 <your_vps_name>。
   5. 节点 <your_vps_name> 开启了 UDP，UDP 封装是 XUDP。
   6. 客户端里没有机场订阅，也没有节点 <your_vps_name> 以外的代理节点。
   最后输出一张表：项目 / 参考值 / 实际值 / 是否一致 / 不一致时被什么覆盖（客户端界面设置、覆写脚本、机场订阅等）。全部一致就明确说“全部一致”。

   参考配置如下：
   # 参考配置一：TUN、嗅探、DNS 和 IPv6
   ipv6: false                      # 客户端内核不处理 IPv6

   tun:
     enable: true
     stack: mixed
     auto-route: true
     dns-hijack: [any:53]           # 接管本机所有 DNS 查询

   sniffer:
     enable: true
     force-dns-mapping: true
     parse-pure-ip: true
     override-destination: true     # 用嗅探出的域名替换目标，交给 VPS 解析
     sniff:
       TLS: {ports: [443, 8443]}
       HTTP: {ports: [80, 8080-8880]}
       QUIC: {ports: [443]}

   dns:
     enable: true
     ipv6: false
     enhanced-mode: fake-ip
     fake-ip-range: 198.18.0.1/16
     fake-ip-filter: ['+.lan', '+.local', 'geosite:private']
     default-nameserver: [223.5.5.5, 119.29.29.29]             # 只解析下面 DoH 服务器自己的域名
     proxy-server-nameserver: ['https://223.5.5.5/dns-query']  # 节点地址是域名时才需要
     nameserver:                                                # 默认：国外 DoH，经策略组 <your_group_name> 发出
       - 'https://1.1.1.1/dns-query#<your_group_name>'
       - 'https://8.8.8.8/dns-query#<your_group_name>'
     direct-nameserver:                                         # 按规则判定直连的连接，用国内 DoH 解析
       - https://223.5.5.5/dns-query
       - https://doh.pub/dns-query
     nameserver-policy:                                         # 局域网名字交给系统（路由器）DNS
       '+.lan,+.local': system

   # 参考配置二：分流规则
   find-process-mode: always

   rules:
     # Anthropic 的 IPv6 段直接拒绝，让 Claude 改走 IPv4
     - IP-CIDR6,2607:6bc0::/32,REJECT,no-resolve
     # 核心域名
     - DOMAIN-SUFFIX,anthropic.com,<your_group_name>
     - DOMAIN-SUFFIX,claude.ai,<your_group_name>
     - DOMAIN-SUFFIX,claude.com,<your_group_name>
     - DOMAIN-SUFFIX,clau.de,<your_group_name>
     - DOMAIN-SUFFIX,claudemcpclient.com,<your_group_name>
     - DOMAIN-SUFFIX,claudemcpcontent.com,<your_group_name>
     - DOMAIN-SUFFIX,claudeusercontent.com,<your_group_name>
     # CDN 与基础设施
     - DOMAIN,anthropic.com.cdn.cloudflare.net,<your_group_name>
     - DOMAIN,servd-anthropic-website.b-cdn.net,<your_group_name>
     # 认证与内容服务
     - DOMAIN,anthropic.auth0.com,<your_group_name>
     - DOMAIN,anthropic-com.ghost.io,<your_group_name>
     - DOMAIN,challenges.cloudflare.com,<your_group_name>
     - DOMAIN-SUFFIX,hcaptcha.com,<your_group_name>
     - DOMAIN-SUFFIX,withpersona.com,<your_group_name>
     # 监控与数据上报
     - DOMAIN-SUFFIX,sentry.io,<your_group_name>
     - DOMAIN-SUFFIX,statsigapi.net,<your_group_name>
     - DOMAIN-SUFFIX,segment.io,<your_group_name>
     - DOMAIN-SUFFIX,growthbook.io,<your_group_name>
     - DOMAIN,browser-intake-us5-datadoghq.com,<your_group_name>
     - DOMAIN-KEYWORD,datadog,<your_group_name>
     - DOMAIN-KEYWORD,sentry,<your_group_name>
     - DOMAIN-KEYWORD,sift,<your_group_name>
     # 支付
     - DOMAIN-SUFFIX,stripe.com,<your_group_name>
     - DOMAIN-SUFFIX,stripe.network,<your_group_name>
     - DOMAIN-SUFFIX,stripecdn.com,<your_group_name>
     # 客服与第三方组件
     - DOMAIN-SUFFIX,intercom.io,<your_group_name>
     - DOMAIN-SUFFIX,intercomcdn.com,<your_group_name>
     - DOMAIN-SUFFIX,usefathom.com,<your_group_name>
     # 域名分类（需要客户端已加载 geosite 数据库）
     - GEOSITE,anthropic,<your_group_name>
     - GEOSITE,category-ntp,<your_group_name>
     # 检测页（用于第 05 节验证分流）
     - DOMAIN-SUFFIX,claude403.com,<your_group_name>
     - DOMAIN-SUFFIX,ipleak.net,<your_group_name>
     - DOMAIN-SUFFIX,browserleaks.com,<your_group_name>
     - DOMAIN,stun.l.google.com,<your_group_name>
     - DOMAIN,stun.cloudflare.com,<your_group_name>
     # IP 段 / ASN 兜底
     - IP-CIDR,160.79.104.0/21,<your_group_name>,no-resolve
     - IP-ASN,399358,<your_group_name>,no-resolve
     # 进程兜底：Claude 应用和 Claude Code 发出的、上面没匹配到的连接
     # macOS：Claude 应用包内所有进程，包括 Helper、更新器等
     - 'PROCESS-PATH-REGEX,(?i).*/Claude[.]app/Contents/.*,<your_group_name>'
     # macOS / Linux / Windows：Claude 主进程及原生 Claude Code
     - 'PROCESS-NAME-REGEX,(?i)^claude([.]exe)?$,<your_group_name>'
     # Claude Helper 及其 Renderer / GPU 等变体
     - 'PROCESS-NAME-REGEX,(?i)^claude helper(.*)?$,<your_group_name>'
     # macOS / Linux：独立 Claude Code 的版本安装目录
     - 'PROCESS-PATH-REGEX,.*/[.]local/share/claude/versions/.*,<your_group_name>'
     # 下方保留原有其他规则和最终 MATCH 规则
   ```

   </details>
3. **打开[出口检测](https://claude403.com/check/)，看“出口”卡**：

   - **Claude 出口 IP = 你的 VPS（或住宅出口 IP）**，且和**检测页出口一致**（不一致去检查第 03 节有没有 `DOMAIN-SUFFIX,claude403.com`）。
   - **在 Anthropic 支持地区内**：不在支持名单内，或落在乌克兰被官方排除的 5 个行政区（克里米亚、顿涅茨克、赫尔松、卢甘斯克、扎波罗热），都会判“不通过”，需要换支持地区节点（见[第二篇 01 节](./02-network.md#choose)）。
   - **国内直连 IP**：规则模式显示你本地 IP 正常；全局模式显示 VPS IP 正常。换过出口记得回[第二篇 06 节](./02-network.md#ip-score)重查 IP 评分。
4. **看“DNS”卡**（默认跑 2 轮；怀疑偶发泄露就勾选「DNS 深度检测」跑 8 轮重测；复查可用 [ipleak.net](https://ipleak.net/)、[DNS Leak Test](https://www.dnsleaktest.com/) Extended test 或 [BrowserLeaks DNS](https://browserleaks.com/dns)）：

   - **通过**：解析器都不在国内且转发的客户端网段（ECS）不在国内（公共 DNS、VPS 机房或住宅运营商都正常，城市不同不算泄露）。
   - **不通过**：出现国内运营商/国内公共 DNS，或解析器在境外但 ECS 网段在国内 → 回到[第 02 节](#transport)重查 DNS、Fake IP 和浏览器安全 DNS。
   - **需要确认 / 未完成 / 失败 / 暂不可用**：查不到国家的看运营商名核对，没跑完的重测或用 ipleak.net 复查。
5. **看“WebRTC”卡**（6 台国外 STUN 计入判定，另列 3 台国内 STUN 仅作参考，正常项默认折叠；浏览器直接交出公网地址会单列「本机地址」行；复查可用 [BrowserLeaks WebRTC](https://browserleaks.com/webrtc) 或 [ipleak.net](https://ipleak.net/)）：

   - **核心红线**：“计入判定”组和「本机地址」行里，**不能出现本地宽带或手机网络的公网 IP**。只出现在“参考：国内 STUN”组里不算失败。
   - **通过**：只看到出口 IP、12 秒内没探出公网地址（拦 UDP 或住宅不支持 UDP 时常见）、或浏览器禁用了 WebRTC，以及本机仅 `.local` / 私有内网地址，均算通过。
   - **不通过 / 需要确认**：出现国内直连 IP 判不通过；出现其他公网 IP 确认是不是你的 VPS，不是就按不通过处理。第 03 节只把 Google 和 Cloudflare 两台 STUN 写进了规则，其余 4 台走兜底规则；要彻底挡住本机公网地址，只能在浏览器里限制 WebRTC。
6. **看“IPv6”卡**（复查可用 [Test IPv6](https://test-ipv6.com/)）：

   - **通过**：显示没有 IPv6 出口（电脑网卡本身有 IPv6 地址但测不出出口也算正常）。
   - **不通过且在国内**：IPv6 从本地漏出去了 → 回[第 02 节](#transport)关客户端 IPv6。
   - **不通过且在境外**：多半是 VPS 的 IPv6 → 回[第二篇 03 节](./02-network.md#proxy)让 Agent 改成出站只用 IPv4。
7. **核对 Claude 应用和 Claude Code 的实际线路**：网页正常不代表桌面端和终端也走了节点。**规则模式下不要用未进规则的 `ipinfo.io` 测终端出口**，以代理客户端连接日志里命中的策略组和节点为准。已登录的按 Agent 提示发条消息即可；还没账号的打开应用、终端跑 `claude` 停在登录页别动，等注册完再回来完整测一次：

   交给 Agent 核对 Claude 应用与 Claude Code 的实际走线 只读不改，等它给出的核对表全部通过才算过

   <details>
   <summary>查看完整指令</summary>

   ```
   这是一次只读核对，不要修改任何设置。检测页只测了浏览器，我要确认 Claude 应用和 Claude Code 也走了预期线路：
   1. 查出我电脑上正在用的代理客户端和版本，打开它的连接记录（或控制接口里的连接列表）。
   2. 需要我操作时告诉我，等我做完再看：我已经登录的，在 Claude 应用里发一条消息、在 Claude Code 里跑一个简单任务；我还没有账号的，只启动 Claude 应用、在终端运行 claude，停在登录页就行，不登录、不发消息。
   3. 按 anthropic、claude 相关的域名和进程筛选，列出每条连接的进程名、协议（TCP / UDP）、目标、命中的规则、策略组和最终节点。
   4. 确认 Claude 应用和 Claude Code 的连接都进了策略组 <your_group_name>，出口是节点 <your_vps_name>；没有走 DIRECT 或别的节点，也没有 UDP 443 直连。
   最后输出一张表：应用 / 连接数 / 策略组 / 节点 / 是否通过。有不通过的，列出那几条连接和它们命中的规则。
   ```

   </details>
8. **任何一项没过**：去看 [07 · 验收不过怎么办](#troubleshoot)，修完回到第 1 步重测。

**怎么算过：**运行时配置一致，检测页 出口 / DNS / WebRTC / IPv6 四张卡全部通过，且应用走线核对表全绿。

<a id="retest"></a>

### 以后什么时候要重新验收

代理客户端或系统大更新后、换设备后、换节点/VPS/住宅出口后，回到第 1 步完整重测一次。

<details>
<summary>没有明确证据WebRTC 暴露本地 IP 就会封号</summary>

某些网络和浏览器设置下，WebRTC 会暴露额外的公网地址，这是能查出来的隐私问题。不过有人自述 WebRTC 泄漏、语言全中文，发帖时账号仍正常（未附检测记录）。保守起见，验收仍按“不能出现本地公网 IP”来判。

> 「WebRTC 泄漏、语言全中文」
>
>
>
> 「目前三个号都还正常，也没触发过 KYC」
>
>
>
> — [boltguo](https://x.com/boltguo/status/2109108338831282437)（反例 · 2026-10-11）

</details>

<a id="mobile-access"></a>

## 06 · 手机接入同一节点 按需

要在手机上用 Claude App、走 App Store / Google Play 内购，或证件验证时扫码转手机，等电脑过完第 05 节再来配这一节，让手机和电脑走同一个节点 `<your_vps_name>`，出问题更好排查。

1. **装客户端并扫码导入同一节点**：在手机装支持 VLESS + REALITY 的客户端，让电脑上的 Agent 直接从 VPS 配置生成二维码。**二维码和分享链接含节点密钥，只在本机生成扫码，别发到聊天软件、云笔记或网盘。**

   交给 Agent 生成手机客户端扫码用的节点二维码 发给电脑上的 Agent，只在终端显示后扫码

   <details>
   <summary>查看完整指令</summary>

   ```
   帮我把节点 <your_vps_name> 导入我手机上的代理客户端，手机客户端支持 VLESS + REALITY，由我扫码导入：
   1. 节点参数到 <your_vps_name> 上的 Xray 配置里读，和电脑上的节点 <your_vps_name> 保持一致；REALITY 的公钥由服务器上的私钥推出来，私钥留在服务器上，不要发给我。节点名用 <your_vps_name>，UDP 和电脑上一样打开。
   2. 在本机生成手机客户端能导入的分享链接，再在本机生成二维码图片并打开给我扫。链接里有 UUID 等密钥：不要把链接原文贴在回复里，不要用在线二维码服务，也不要存进云同步目录；临时文件放在本机临时目录，我扫完就删掉。
   3. 告诉我手机上导入后要核对哪几项，和电脑上的节点 <your_vps_name> 对一遍。
   ```

   </details>
2. **选模式并关 IPv6 / DNS 走代理**：手机上图省事直接开全局模式选 `<your_vps_name>`；用规则模式就按第 03 节配好策略组和规则（跳过不支持的进程规则）。打开 UDP 转发（不支持就把 UDP 设成拒绝、不直连）；关掉客户端 IPv6（国内手机流量普遍带 IPv6）并确认 DNS 走代理。
3. **开断线保护**：客户端里有“始终开启 / 断开时阻止联网”就打开；系统层再按平台配一下：

   - **Android**：设置 → 网络 → VPN → 点客户端旁设置图标，打开“始终开启的 VPN”和“屏蔽未使用 VPN 的连接”。
   - **iPhone**：系统没有同等屏蔽项，“按需连接”只管重连、断开间隙仍可能直连。打开 Claude App 前先确认代理连着，断了先别用。
4. **安卓手机别插国内 SIM 卡（推荐照做）**：装了 Claude App 的安卓机建议不插国内 SIM 卡（双卡拔掉国内那张），且清数据或重装同签名应用换不掉设备标识。公开依据：Anthropic Trust Center 子处理商列表包含 Sift，其开源 Android SDK（`SiftScience/sift-android`）会读取 SIM 卡国家码（`getSimCountryIso`）和按应用签名派生的 `ANDROID_ID`。iOS 16+ 隐私限制不同，不暴露永久硬件 ID 且已收紧运营商国家接口，不要将两者混为一谈。
5. **境外卡开热点给电脑时关掉家用 Wi-Fi 自动加入（必须做到）**：如果用境外流量卡开热点给电脑联网，务必关闭电脑上家用 Wi-Fi 的「自动加入」，防止热点断开时电脑静默回切国内 Wi-Fi 裸连。

**怎么算过：**在手机浏览器分别用 **Wi-Fi 和手机流量**各打开一次[出口检测](https://claude403.com/check/)：出口（含支持地区）、DNS（含 ECS）、WebRTC、IPv6 四项按第 05 节标准全部通过，且 Claude 出口 IP 和电脑一致、手机流量下同样没有 IPv6 出口。时区和语言留到下一篇处理。以后客户端/系统更新或换节点、换手机时重测一次。

<a id="troubleshoot"></a>

## 07 · 验收不过怎么办 按需

1. **先重对运行时配置**：回到第 05 节第 2 步，新开一个 Agent 会话重跑核对，先排除写错、被客户端开关覆写或残留机场订阅。
2. **配置没问题但检测还是红**：打开[出口检测](https://claude403.com/check/)，点顶部**「分享结果」**，在弹窗底部点**「复制纯文本」**（不含真实 IP），粘到下面指令第一行后面发给 Agent 排查：

   交给 Agent 带着脱敏检测报告排查验收失败项 先在分享弹窗里复制纯文本，粘在指令第一行后面再发给 Agent

   <details>
   <summary>查看完整指令</summary>

   ```
   先告诉你哪一项没过、检测页上看到了什么：

   我的代理客户端运行时配置已经和参考配置核对过，全部一致，但检测还是不过。原因可能在客户端配置以外，也可能是参考配置本身不适合我的系统或客户端版本。请按下面几个方向排查，我的系统和代理客户端是什么、什么版本你自己查：
   1. 浏览器：是否自己开了安全 DNS（加密 DNS），有没有扩展改了 DNS 或 WebRTC 设置。
   2. IPv6：系统层面的 IPv6 流量有没有被 TUN 接管，会不会从本地网卡直接出去；网卡或路由器有没有下发 IPv6 的 DNS 服务器。
   3. Claude Code：是不是用 npm 装的（进程名是 node，按进程写的规则匹配不到）；它自己、它拉起的子进程和 MCP 服务连 Anthropic 相关域名的那部分，有没有都进策略组 <your_group_name>。连其他网站的不用核对。
   4. 代理环境变量：终端和系统里有没有 HTTP_PROXY、HTTPS_PROXY、ALL_PROXY、NO_PROXY 这类变量指向别处。
   5. 启动顺序：Claude 桌面版是不是比代理客户端先启动，它的连接没被客户端接管。
   6. 休眠唤醒：代理客户端的 TUN 在休眠唤醒后有没有恢复。
   7. 参考配置本身：在我的系统和客户端版本上，有没有不适用、被忽略或写法不对的项。
   要求：
   - 先只读检查，把发现和打算怎么改告诉我，等我确认后再改。
   - 改之前先备份要改的配置，一次只改一项，改完让我复测。
   - 不要改路由器，不要停掉整台电脑的网络，也不要直接禁用整台电脑的 UDP 或 IPv6；必须动系统设置的，先告诉我影响。
   最后告诉我：原因是什么、改了哪些地方、怎么回滚。
   ```

   </details>
3. **修完回到第 05 节第 1 步重测**，直到四张卡和应用走线全绿。

### 两个常见兜底排查

- **Claude Code 登录 OAuth 回调一直卡住**：检查代理客户端是否把 `localhost`、`127.0.0.1`、`::1` 放进直连/Bypass 白名单。没放行时，浏览器完成授权后发往本地回调端口的请求会被代理劫持，导致终端一直等不到登录结果。
- **客户端和 VPS 都关了 IPv6，检测页仍报国内 IPv6 泄露（兜底方案）**：默认仍优先在客户端和 VPS 侧关闭，不自动动整机网卡。如果这两处确认无误仍检出国内 IPv6 泄露，且确认关闭后不影响纯 IPv6 校园网或内网使用，可在系统网卡层关闭 IPv6（macOS 执行 `networksetup -setv6off Wi-Fi`；Windows 在网卡属性中取消勾选 TCP/IPv6），再用 `curl -6 -s --max-time 4 https://ifconfig.co` 验真，应连接失败或超时无输出。

想看原理点这里：[DNS 泄露是什么](../faq.md#faq-dns-definition) · [WebRTC 内网地址算不算泄露](../faq.md#faq-webrtc-check) · [IPv6 要不要关](../faq.md#faq-ipv6-check) · [为什么网页正常应用不对](../faq.md#faq-app-routing)

<a id="related-faq-heading"></a>

## 相关常见问题

- <details>
  <summary>节点地区、共享出口和频繁切换要注意什么？</summary>

  固定用自己搭的 VPS 节点，先拿它把全套检查做完，别一边换地区一边改浏览器和账号资料。策略组设成手动选择，只放这一个节点，不开自动轮换和故障转移，也别和机场这类共享节点混放在同一个客户端里。以后换了节点、VPS 或住宅出口，记下改动并重新验收，出问题方便还原。

  [去常见问题页看这一条](../faq.md#faq-node-stability)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)

  </details>
- <details>
  <summary>系统代理、TUN、全局和规则模式有什么区别？</summary>

  系统代理和 TUN 管的是流量怎么进代理客户端，全局和规则管的是进了客户端之后往哪发。系统代理只是把代理地址填进系统设置，只有认这个设置的程序才会走它，基本只覆盖 TCP 上的 HTTP 和 HTTPS，像 QUIC、WebRTC 和 DNS 查询通常不走它。TUN 则是用虚拟网卡接管整台电脑的流量，TCP、UDP 和 DNS 都会先进客户端。流量进来以后，全局模式会全部发给节点，规则模式则按规则分流。没开 TUN 的时候，哪怕切到全局模式，UDP 和 DNS 一样会漏。

  [去常见问题页看这一条](../faq.md#faq-proxy-modes)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

  </details>
- <details>
  <summary>开了 TUN，为什么客户端会拿不到域名？</summary>

  因为 TUN 是透明代理，程序不知道有代理，会先自己查 DNS 拿到 IP 再去连。客户端在虚拟网卡里拦到的只剩“连某个 IP 的 443 端口”，域名已经丢了。没了域名会带来三个麻烦。规则只能按 IP 写，但 Claude 用的是 Cloudflare 这类 CDN，IP 多、会变，还跟别的网站共用，按 IP 写既容易漏又容易误伤。本地查到的 IP 也不一定对，可能被污染，也可能是 CDN 分给国内线路的地址。而且本地解析这一步本身还可能把查询直接发给本地运营商，造成 DNS 泄露。系统代理倒没有这个问题，程序会把域名直接交给代理。但它管不到不认系统代理的程序，也管不到 UDP、QUIC 和 DNS，所以还是得开 TUN，再用 Fake IP 和嗅探把域名找回来。

  [去常见问题页看这一条](../faq.md#faq-tun-domain)

  依据：编辑说明[liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887) [yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210)

  </details>
- <details>
  <summary>Fake IP 是什么，有什么代价？</summary>

  Fake IP 是在查 DNS 这一步直接拦截。程序查域名时，客户端不去真解析，而是先返回一个假地址（198.18.x.x），同时记下它对应的域名。等程序去连这个假地址，客户端查表把域名找回来匹配规则，走代理的就直接把域名交给 VPS 解析。这样假地址和域名一一对应，不会错配，走代理的域名也不必在本地解析，返回还快。不过它拦不住绕过客户端 DNS 的情况，比如浏览器开了“安全 DNS”、应用自带 DoH、程序写死 IP，以及客户端启动前已经缓存下来的 IP。用它也有三个小代价：关掉客户端后，个别程序可能还缓存着假地址导致连不上，重启那个程序就行。局域网设备这类需要真实 IP 的域名，要加进 Fake IP 的过滤名单。开着客户端时用 nslookup 查到 198.18.x.x 是正常的。不开 Fake IP 也能防止 DNS 泄露，但要同时满足几个条件：TUN 接管 53 端口，默认 DNS 用走节点的 DoH，只有按规则判定直连的才用国内 DNS，禁止回退到系统或运营商 DNS，并关掉浏览器安全 DNS。这样每个域名都要在本地真实解析，配错一项就会泄露，遇到多个网站共用 CDN IP 时，按 IP 还原域名还可能还原错。Fake IP 容错更高，所以本站推荐开。

  [去常见问题页看这一条](../faq.md#faq-fake-address)

  依据：编辑说明[yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210) [liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887) [Hypewangyolo：DNS 泄露修复](https://x.com/Hypewangyolo/status/2073440851653750924)

  </details>
- <details>
  <summary>嗅探是什么？和 Fake IP 什么关系？</summary>

  嗅探是在建立连接时，读取握手阶段本来就是明文的域名字段，也就是 HTTPS 和 QUIC 的 SNI、HTTP 的 Host，不会解密内容。它用来找回域名做规则匹配，开了“覆盖目标”还会把域名交给 VPS 重新解析。如果遇到加密的 SNI（ECH），或者不是 TLS、HTTP 的协议，嗅探就会漏掉。Fake IP 和嗅探是解决同一问题的两道防线，互相补位。浏览器绕过 Fake IP 时，连接里通常还带着 SNI，嗅探能补上。SNI 被加密时，只要 DNS 查询经过客户端，Fake IP 能补上。两道都落空，就只能靠 IP 段、ASN 和进程规则兜底，这也是 Claude 规则末尾那几条的用途。客户端给连接找域名按这个顺序走：目标是假地址，先查 Fake IP 对照表还原域名。不是假地址，就看客户端自己的解析记录里这个 IP 对应哪个域名。还没有，就嗅探握手里的 SNI 或 Host。依然没有，才按 IP 段、ASN 和进程规则匹配。前面要关掉浏览器的“安全 DNS”也是因为这个：它开着时，浏览器自己走 DoH 拿到真实 IP，直接绕过了 Fake IP，只剩嗅探兜底。

  [去常见问题页看这一条](../faq.md#faq-sniffing)

  依据：编辑说明[yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210) [liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887)

  </details>
- <details>
  <summary>规则分流具体怎么配置，并确认真的生效？</summary>

  动手前先备份当前配置，给 Claude 必需的域名指定明确出口，再把这几条规则放到前面，别被宽泛规则抢先匹配。配好后去触发网页、登录和 Claude Code 请求，盯着连接日志核对命中的规则、策略和实际出口，顺手查一下 UDP 流量，以及节点断掉时会不会意外直连。教程里给的是 Clash 通用规则，如果你用别的客户端，直接交给 Codex 按对应语法转换就行。

  [去常见问题页看这一条](../faq.md#faq-routing-config)

  依据：编辑说明[Mihomo 路由规则](https://wiki.metacubex.one/config/rules/) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
- <details>
  <summary>DNS 是什么？DNS 泄露是什么？</summary>

  DNS 就是把网站域名转换成用来连接的地址。你本来想让 DNS 查询走指定的解析器或代理，结果实际发给了本地运营商这类不该走的路径，这就是常说的 DNS 泄露。加密 DNS（比如 DoH）只保护查询内容，不代表这条查询走了代理。开了 TUN 和 Fake IP 之后，客户端会先给本地程序返回一个假地址，等程序真正发连接时，客户端再把域名交给节点，由 VPS 那边解析，本地不会真的去查这些走代理的域名。不过代理节点自己的域名还是得能直接解析，不然会卡进解析循环。

  [去常见问题页看这一条](../faq.md#faq-dns-definition)

  依据：技术文档[MDN：DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS) [Mihomo DNS 配置](https://wiki.metacubex.one/config/dns/)

  </details>
- <details>
  <summary>DNS 泄露怎么查，看到不同国家就算泄露吗？</summary>

  用平时开 Claude 的同一个浏览器和网络，打开本站出口检测页看 DNS 这一项：显示“通过”、解析器里没有本地运营商，且转发的客户端网段（ECS）不在国内，就算过了。解析器虽在境外但 ECS 在国内同样会判不通过，常见于电脑绕过代理直连了境外公共 DNS。看到解析器所在国家跟出口不一样，别直接当成泄露，那常是公共解析器节点或数据库标的位置不同。默认快速检测跑 2 轮、几秒出结果；怀疑偶发泄露，可勾选“DNS 深度检测”（8 轮、约 15 秒）重测。测出国内解析器或国内 ECS 时，逐项排查系统 DNS、浏览器安全 DNS、引导解析和备用解析，并对照客户端日志核对。

  [去常见问题页看这一条](../faq.md#faq-dns-check)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Mihomo DNS 配置](https://wiki.metacubex.one/config/dns/)

  </details>
- <details>
  <summary>WebRTC 泄露怎么查？内网地址也算泄露吗？</summary>

  用平时登录 Claude 的浏览器打开本站出口检测页，看 WebRTC 这一项。检测页分两组展示：计入判定的 6 台国外 STUN 服务器里，不能出现本地宽带或手机网络的公网 IP，看到的都是预期出口 IP、12 秒内没探出公网地址（如 UDP 被代理或防火墙拦掉）或浏览器禁用了 WebRTC，都算通过；另列的 3 台国内 STUN 服务器只作参考，规则模式下直连出现本地 IP 属正常，不计入不通过。如果浏览器直接交出了公网本机地址，会单列“本机地址”行参与判定。192.168、10. 开头这类私有地址和 .local 名称只是局域网信息，不算暴露公网 IP，重点是排查不该出现的公网 IPv4 或 IPv6。WebRTC 走 UDP，线路可能和普通网页不同；本项通过只代表当前浏览器，不能代替对 Claude Code 或其他应用的核对。

  [去常见问题页看这一条](../faq.md#faq-webrtc-check)

  依据：编辑说明[MDN：WebRTC 连接](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>

[更多常见问题](../faq.md)

[步骤有误或过期？去 GitHub 公开仓反馈](https://github.com/claude403-com/claude403/issues/new/choose)
