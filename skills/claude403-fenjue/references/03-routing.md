# 第 3 步：规则分流

目标：电脑上 Claude 的流量都走策略组 `<your_group_name>` 里唯一的节点 `<your_vps_name>`，方案是 TUN + Fake IP + 嗅探；代理断开时 Claude 应用和 Claude Code 连不出去；运行中的配置和参考配置逐项一致。

教程：https://claude403.com/guide/routing/

## 开始前

- 问读者平时用全局还是规则模式，填进 `<全局或规则>`。区别见 https://claude403.com/guide/routing/#mode。常开全局的跳过第 2、3 节。
- 代理客户端里还有机场订阅或别的代理节点的，告诉读者要移除，只留节点 `<your_vps_name>`。暂时移除不了的，至少停掉订阅的自动更新。读者同意再动。

## 1. TUN、UDP、DNS、嗅探和 IPv6

提示词连同后面的参考配置整块执行：

```text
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

做完按第 1 步再清一次 DNS 缓存，让读者重新打开浏览器。

## 2. 国内应用直连（只有规则模式）

```text
帮我把常用的国内应用设为直连，让它们的 UDP 不经节点。先查清我电脑上正在用的是哪个代理客户端、什么版本，再按它的语法来：
1. 查出我电脑上装了哪些常用的国内社交、视频、网盘类应用，列给我看。
2. 给这些应用加直连规则：按进程名，或者按它们的域名，用客户端支持的写法。
3. 规则放在指向策略组 <your_group_name> 的规则之后、其他规则之前。不要动 Claude 规则，也不要改策略组 <your_group_name>。
4. 改之前先备份当前配置。
5. 改完告诉我加了哪些规则、各对应哪个应用，以及怎么撤销。
```

## 3. Claude 规则（只有规则模式）

```text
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

## 4. 代理断开时不让 Claude 直连（可选保守项）

笔记本合盖休眠唤醒的前一两秒或代理客户端崩溃时，后台桌面端/网页心跳可能短暂走本地直连。本节需要额外配置规则，先问读者要不要做；跳过的话提醒养成“休眠唤醒先看代理图标、代理断了不开 Claude”的习惯。

```text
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

验收：代理客户端退出后替身目标连不上，抓包没有发往 Anthropic IP 段的包；代理重新打开后替身目标能打开，替身规则已撤掉，分流规则和策略组 `<your_group_name>` 都恢复。

## 5. 核对运行中的配置

这段要在一个没参与配置的新 Codex 会话里跑，免得按记忆确认。把换好占位的整段提示词（含两份参考配置）给读者，让读者新开一个 Codex 会话发过去，再把最后那张表贴回来。

```text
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

验收：表里全部一致。有不一致的，按表里写的覆盖来源改正，改完再让读者开一个新会话核对，直到全部一致。全部一致后进第 4 步。

## 不过怎么办

- 某个提示词执行到一半出错，先按它给的回滚办法恢复，把情况告诉读者。
- 运行时核对反复不一致，多半是客户端界面设置、覆写脚本或机场订阅改掉了配置，按表里的“被什么覆盖”一项处理。
- 配置一致、检测页还是不过的，到第 5 步的排查处理。

教程：https://claude403.com/guide/routing/#transport、https://claude403.com/guide/routing/#clash-rules、https://claude403.com/guide/routing/#fail-closed、https://claude403.com/guide/routing/#troubleshoot
