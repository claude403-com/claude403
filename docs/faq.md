# 常见问题

按主题查阅 Claude 的网络配置、账号准备和异常排查问题。也可以阅读[在线常见问题](https://claude403.com/faq/)。

## 目录

- [网络与代理](#group-network)
- [账号与邮箱手机号](#group-account)
- [支付与订阅](#group-billing-identity)
- [浏览器与设备](#group-device-browser)
- [地区、语言与定位](#group-locale)
- [Claude Code 与日常使用](#group-tools-usage)
- [隐私设置](#group-privacy)
- [看懂提示和原因](#group-notice)
- [申诉、退款与数据](#group-appeal)
- [怎样参考别人的案例](#group-cases)

<a id="group-network"></a>

## 网络与代理

<a id="faq-residential-ip"></a>

### 一定要用住宅 IP 吗？机房 IP 行不行？

不是非用住宅 IP 不可，目前说法不一：有人用机房 IP 被封过，换住宅后正常，也有人一直用机房线路，账号用了两年照样正常。光看 IP 类型决定不了账号会不会出事，先确认线路稳不稳、请求是否按预期走、账号满不满足服务条件。本站教程把 Net.Coffee 信任评分 70 当作考虑换 IP 或接住宅出口的经验线，但分数只作参考。手上已有能用的线路，先把出口、DNS、IPv6 和 UDP 查一遍，再决定要不要换。

依据：编辑说明

详细步骤：[VPS 与节点配置](./guides/02-network.md#stability)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [blyen46：机房 IP 被封过，改用住宅](https://x.com/blyen46/status/2108394458429722722)
- [kevinma\_dev\_zh：机房线路、中文沟通，账号用了两年](https://x.com/kevinma_dev_zh/status/2104114796048347647)

<a id="faq-dns-definition"></a>

### DNS 是什么？DNS 泄露是什么？

DNS 就是把网站域名转换成用来连接的地址。你本来想让 DNS 查询走指定的解析器或代理，结果实际发给了本地运营商这类不该走的路径，这就是常说的 DNS 泄露。加密 DNS（比如 DoH）只保护查询内容，不代表这条查询走了代理。开了 TUN 和 Fake IP 之后，客户端会先给本地程序返回一个假地址，等程序真正发连接时，客户端再把域名交给节点，由 VPS 那边解析，本地不会真的去查这些走代理的域名。不过代理节点自己的域名还是得能直接解析，不然会卡进解析循环。

依据：技术文档

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [MDN：DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS)
- [Mihomo DNS 配置](https://wiki.metacubex.one/config/dns/)

<a id="faq-dns-check"></a>

### DNS 泄露怎么查，看到不同国家就算泄露吗？

用平时开 Claude 的同一个浏览器和网络，打开本站出口检测页看 DNS 这一项：显示“通过”、解析器里没有本地运营商，且转发的客户端网段（ECS）不在国内，就算过了。解析器虽在境外但 ECS 在国内同样会判不通过，常见于电脑绕过代理直连了境外公共 DNS。看到解析器所在国家跟出口不一样，别直接当成泄露，那常是公共解析器节点或数据库标的位置不同。默认快速检测跑 2 轮、几秒出结果；怀疑偶发泄露，可勾选“DNS 深度检测”（8 轮、约 15 秒）重测。测出国内解析器或国内 ECS 时，逐项排查系统 DNS、浏览器安全 DNS、引导解析和备用解析，并对照客户端日志核对。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Mihomo DNS 配置](https://wiki.metacubex.one/config/dns/)

<a id="faq-webrtc-check"></a>

### WebRTC 泄露怎么查？内网地址也算泄露吗？

用平时登录 Claude 的浏览器打开本站出口检测页，看 WebRTC 这一项。检测页分两组展示：计入判定的 6 台国外 STUN 服务器里，不能出现本地宽带或手机网络的公网 IP，看到的都是预期出口 IP、12 秒内没探出公网地址（如 UDP 被代理或防火墙拦掉）或浏览器禁用了 WebRTC，都算通过；另列的 3 台国内 STUN 服务器只作参考，规则模式下直连出现本地 IP 属正常，不计入不通过。如果浏览器直接交出了公网本机地址，会单列“本机地址”行参与判定。192.168、10. 开头这类私有地址和 .local 名称只是局域网信息，不算暴露公网 IP，重点是排查不该出现的公网 IPv4 或 IPv6。WebRTC 走 UDP，线路可能和普通网页不同；本项通过只代表当前浏览器，不能代替对 Claude Code 或其他应用的核对。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [MDN：WebRTC 连接](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-routing-config"></a>

### 规则分流具体怎么配置，并确认真的生效？

动手前先备份当前配置，给 Claude 必需的域名指定明确出口，再把这几条规则放到前面，别被宽泛规则抢先匹配。配好后去触发网页、登录和 Claude Code 请求，盯着连接日志核对命中的规则、策略和实际出口，顺手查一下 UDP 流量，以及节点断掉时会不会意外直连。教程里给的是 Clash 通用规则，如果你用别的客户端，直接交给 Codex 按对应语法转换就行。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#clash-rules)

- [Mihomo 路由规则](https://wiki.metacubex.one/config/rules/)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-ip-labels"></a>

### 住宅、静态、独享 IP 是一回事吗？

不是一回事，这是三个不同的维度。住宅、机房和移动网络指 IP 的网络归类，静态、动态指地址会不会变，独享、共享指最终那个公网 IP 是你一个人用还是多人共用。这三项可以任意组合，固定独享的地址也可能是机房的，住宅地址也可能多人共享。ISP、Hosting、VPN 只是数据库标签，不同数据库标出来可能不一样，标了 ISP 或“双 ISP”也不等于独享家宽。买之前分开问清楚：重连、续费和故障切换会不会换 IP，卖家说的独享到底是账号、端口还是最终的公网 IP。

依据：编辑说明

详细步骤：[VPS 与节点配置](./guides/02-network.md#stability)

- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-ip-reputation"></a>

### IP 纯净度、ASN 和信任评分应该怎么看？

本站教程参考 Net.Coffee 的信任评分（0 到 100，越高越可信），低于 70 再考虑换 IP 或接住宅出口。70 只是经验线，不是官方标准，高于 70 也不保证不弹验证或不被封；同一 IP 在不同查询站的分数和分类可能不同，不能混着比。除了单一总分，还要进一步看 ASN 类型（真实终端宽带 vs 骨干网或机房）和人类流量占比，避免只看总分误判。ASN 是管理一组路由的自治系统编号，用来查归属组织和网络类型。VPS 查出机房很正常，住宅出口标了 ISP 或住宅也不等于真实家宽，城市定位也代表不了完整路由，都要结合实际连通性和客户端日志一起看。

依据：编辑说明

详细步骤：[VPS 与节点配置](./guides/02-network.md#ip-score)

- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-node-stability"></a>

### 节点地区、共享出口和频繁切换要注意什么？

固定用自己搭的 VPS 节点，先拿它把全套检查做完，别一边换地区一边改浏览器和账号资料。策略组设成手动选择，只放这一个节点，不开自动轮换和故障转移，也别和机场这类共享节点混放在同一个客户端里。以后换了节点、VPS 或住宅出口，记下改动并重新验收，出问题方便还原。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#mode)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)

<a id="faq-proxy-modes"></a>

### 系统代理、TUN、全局和规则模式有什么区别？

系统代理和 TUN 管的是流量怎么进代理客户端，全局和规则管的是进了客户端之后往哪发。系统代理只是把代理地址填进系统设置，只有认这个设置的程序才会走它，基本只覆盖 TCP 上的 HTTP 和 HTTPS，像 QUIC、WebRTC 和 DNS 查询通常不走它。TUN 则是用虚拟网卡接管整台电脑的流量，TCP、UDP 和 DNS 都会先进客户端。流量进来以后，全局模式会全部发给节点，规则模式则按规则分流。没开 TUN 的时候，哪怕切到全局模式，UDP 和 DNS 一样会漏。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#mode)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

<a id="faq-tun-domain"></a>

### 开了 TUN，为什么客户端会拿不到域名？

因为 TUN 是透明代理，程序不知道有代理，会先自己查 DNS 拿到 IP 再去连。客户端在虚拟网卡里拦到的只剩“连某个 IP 的 443 端口”，域名已经丢了。没了域名会带来三个麻烦。规则只能按 IP 写，但 Claude 用的是 Cloudflare 这类 CDN，IP 多、会变，还跟别的网站共用，按 IP 写既容易漏又容易误伤。本地查到的 IP 也不一定对，可能被污染，也可能是 CDN 分给国内线路的地址。而且本地解析这一步本身还可能把查询直接发给本地运营商，造成 DNS 泄露。系统代理倒没有这个问题，程序会把域名直接交给代理。但它管不到不认系统代理的程序，也管不到 UDP、QUIC 和 DNS，所以还是得开 TUN，再用 Fake IP 和嗅探把域名找回来。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#transport)

- [liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887)
- [yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210)

<a id="faq-fake-address"></a>

### Fake IP 是什么，有什么代价？

Fake IP 是在查 DNS 这一步直接拦截。程序查域名时，客户端不去真解析，而是先返回一个假地址（198.18.x.x），同时记下它对应的域名。等程序去连这个假地址，客户端查表把域名找回来匹配规则，走代理的就直接把域名交给 VPS 解析。这样假地址和域名一一对应，不会错配，走代理的域名也不必在本地解析，返回还快。不过它拦不住绕过客户端 DNS 的情况，比如浏览器开了“安全 DNS”、应用自带 DoH、程序写死 IP，以及客户端启动前已经缓存下来的 IP。用它也有三个小代价：关掉客户端后，个别程序可能还缓存着假地址导致连不上，重启那个程序就行。局域网设备这类需要真实 IP 的域名，要加进 Fake IP 的过滤名单。开着客户端时用 nslookup 查到 198.18.x.x 是正常的。不开 Fake IP 也能防止 DNS 泄露，但要同时满足几个条件：TUN 接管 53 端口，默认 DNS 用走节点的 DoH，只有按规则判定直连的才用国内 DNS，禁止回退到系统或运营商 DNS，并关掉浏览器安全 DNS。这样每个域名都要在本地真实解析，配错一项就会泄露，遇到多个网站共用 CDN IP 时，按 IP 还原域名还可能还原错。Fake IP 容错更高，所以本站推荐开。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#transport)

- [yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210)
- [liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887)
- [Hypewangyolo：DNS 泄露修复](https://x.com/Hypewangyolo/status/2073440851653750924)

<a id="faq-sniffing"></a>

### 嗅探是什么？和 Fake IP 什么关系？

嗅探是在建立连接时，读取握手阶段本来就是明文的域名字段，也就是 HTTPS 和 QUIC 的 SNI、HTTP 的 Host，不会解密内容。它用来找回域名做规则匹配，开了“覆盖目标”还会把域名交给 VPS 重新解析。如果遇到加密的 SNI（ECH），或者不是 TLS、HTTP 的协议，嗅探就会漏掉。Fake IP 和嗅探是解决同一问题的两道防线，互相补位。浏览器绕过 Fake IP 时，连接里通常还带着 SNI，嗅探能补上。SNI 被加密时，只要 DNS 查询经过客户端，Fake IP 能补上。两道都落空，就只能靠 IP 段、ASN 和进程规则兜底，这也是 Claude 规则末尾那几条的用途。客户端给连接找域名按这个顺序走：目标是假地址，先查 Fake IP 对照表还原域名。不是假地址，就看客户端自己的解析记录里这个 IP 对应哪个域名。还没有，就嗅探握手里的 SNI 或 Host。依然没有，才按 IP 段、ASN 和进程规则匹配。前面要关掉浏览器的“安全 DNS”也是因为这个：它开着时，浏览器自己走 DoH 拿到真实 IP，直接绕过了 Fake IP，只剩嗅探兜底。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#transport)

- [yueluo\_jz：Fake IP、DoH 与 IPv6](https://x.com/yueluo_jz/status/2106685173047886210)
- [liustack：Fake IP 与 TUN 模式](https://x.com/liustack/status/2108507372557889887)

<a id="faq-ipv6-check"></a>

### IPv6 要不要关闭，怎样判断有没有意外直连？

本站教程的做法是在客户端里关掉 IPv6、只走 IPv4。去本站出口检测页看 IPv6 这一项，显示没有 IPv6 出口就算通过，再核对 IPv4 和 IPv6 的实际出口以及客户端有没有接管。网卡拿到 IPv6 地址本身不算泄露，真正出问题的是 IPv4 走了代理、IPv6 却从本地直连出去（或走了 VPS 的 IPv6 出口）。注意只设“优先 IPv4”不等于禁止 IPv6，只让 DNS 不返回 IPv6 地址也拦不住本地缓存或写死的地址，要确认 IPv6 流量本身不会出站。改设置前先记好怎么恢复。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Mihomo TUN 接管设置](https://wiki.metacubex.one/config/inbound/tun/)

<a id="faq-app-routing"></a>

### 网页正常，为什么 Claude Code 或手机还没走预期线路？

因为不同应用用的代理设置可能不一样，手机上还可能出现 TCP 走代理、UDP 直连的情况。排查时直接用出问题的那个应用重发一次请求，看客户端日志里的协议、命中规则和实际出口。用 Claude Code 的话，顺便检查它进程里实际读到的代理环境变量。光在浏览器里查一次 IP 代替不了这些检查。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

<a id="faq-network-retest"></a>

### 什么时候要重新验收网络？

更新代理客户端或系统，或者换了设备、节点、VPS、住宅出口，都要回到分流篇验收的第 1 步从头完整测一遍，别只查一个 IP 就完事。如果客户端里还保留着订阅，每次订阅更新后也必须复查：更新可能把自建规则覆盖或挤到后面，让 Claude 连接走错出口。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-vps-ssh"></a>

### VPS、SSH 和本地 Agent 在这套配置中各做什么？

VPS 是你自己管理的远程服务器，SSH 用来登录管理，本地 Agent 指跑在自己电脑上的编程助手，它能调本机 SSH 帮你检查和配置服务器。这套教程里，我们用 SSH 管理 VPS，用 Xray 提供代理服务，再由你选的兼容客户端连上去。注意 SSH 能登上去，不等于代理已经配好了。

依据：编辑说明

详细步骤：[VPS 与节点配置](./guides/02-network.md#connect)

- [OpenSSH：连接命令](https://man.openbsd.org/ssh)
- [Xray：VLESS 配置](https://xtls.github.io/config/inbounds/vless.html)

<a id="faq-chain-proxy"></a>

### 链式代理的最终出口是哪一跳？住宅出口更安全吗？

最终出口是住宅代理那一跳。设备先连 VPS，再由 VPS 连住宅代理，目标网站看到的是住宅代理的公网出口（接入主机地址不一定等于最终出口地址）。本站第二篇的做法是让 VPS 上全部出站经住宅代理出去，连不上直接失败，不回落到 VPS 直连；哪些流量进这个节点，由客户端规则决定。进阶容灾可以用双前跳 VPS 互备，两台前跳后端共同指向同一个静态住宅后跳：前跳线路波动需要手动切换时，Claude 侧看到的最终出口 IP 依然保持不变。链式代理能换掉机房出口并降低人机验证概率，但也多了一层费用和维护环节，属于按需选用的方案。

依据：编辑说明

详细步骤：[VPS 与节点配置](./guides/02-network.md#stability)

- [Mihomo：链式代理](https://wiki.metacubex.one/config/proxies/dialer-proxy/)
- [AYi：住宅代理与链式方案](https://x.com/AYi_AInotes/status/2106639522586829094)

<a id="faq-tcp-udp"></a>

### 代理外层使用 TCP，就代表应用 UDP 已被阻止吗？

不是。代理的外层传输和应用发出的请求是两层事：VLESS 可以通过 TCP 连接承载 UDP 请求，QUIC 用的 UDP 443 也需要单独核对。服务端只监听 TCP 端口，不能证明没有 UDP 出站。节点配了 udp: false，也不等于系统禁掉了 UDP。还是得查客户端的规则匹配、回退设置和实际请求日志。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#transport)

- [Xray：UDP 与 XUDP](https://xtls.github.io/config/outbound.html)
- [Mihomo：路由规则](https://wiki.metacubex.one/config/rules/)

<a id="group-account"></a>

## 账号与邮箱手机号

<a id="faq-account-source"></a>

### 代注册、买号、拼车可以吗？怎样确认账号在自己手里？

不建议，也不在本站教程范围内。官方条款不允许自动化注册和共享登录，卖家或代注册者往往仍握着邮箱、找回方式或活跃会话，随时能登录和改密码。账号要自己注册，核对好登录邮箱、当前组织和套餐，自己保存订单记录，登录链接和验证码别交给任何人。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#sharing)

- [goan999999：停止共享、成品号不要买](https://x.com/goan999999/status/2108808846898819524)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

<a id="faq-email-recovery"></a>

### 邮箱一定要老 Gmail 吗？恢复能力怎么检查？

不一定。目前没有明确证据表明老 Gmail 更不容易被封：有人用新注册的 Gmail 正常开了订阅，也有人用了三四年的 Gmail 照样被封，Gmail 和其他邮箱之间也没有可比较的数据。关键是邮箱由你长期控制、能稳定收登录邮件，恢复邮箱、手机号和两步验证都在自己手里，不用临时邮箱，也不买成品邮箱。新注册 Gmail 时，有人说手机连节点在 Gmail App 里注册验证更少，但没有普遍证据，按 Google 页面要求完成验证就行。

依据：社区经验

详细步骤：[账号、支付与 KYC](./guides/05-account.md#email-recovery)

- [tychozzz：手机 Gmail App 注册](https://x.com/tychozzz/status/2107085558216278199)
- [binghe：手机端注册 Gmail](https://x.com/binghe/status/2108769010095706252)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Google 账号安全检查](https://support.google.com/accounts/answer/46526)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [gkxspace：新注册 Gmail 开订阅](https://x.com/gkxspace/status/2101993381303820704)
- [Bobmarcio：用了几年的 Gmail 也被封](https://x.com/Bobmarcio/status/2072937314473451940)

<a id="faq-account-age"></a>

### 新号要“养号”几天？老号一定更安全吗？

不用硬“养号”，老号也不一定更安全。官方没规定新号要等几天才能订阅，也没有规定必须先用免费版、先 Pro 再升 Max 或 Ultra；有人刚注册就直接开高档套餐照样正常。网上流传的天数和顺序各不相同，当参考就行。看别人的老号案例时，要把使用方式、最近改动和观察时长一起看。

依据：社区经验

详细步骤：[账号、支付与 KYC](./guides/05-account.md#age)

- [riba2534：新号直接开订阅](https://x.com/riba2534/status/2106741640367051020)
- [voidJan：不必硬养一周](https://x.com/voidJan/status/2107608561316692381)
- [xiangxiang103：别一上来用光额度](https://x.com/xiangxiang103/status/2106199734931325243)
- [Mileson07：养号顺序说法不一](https://x.com/Mileson07/status/2108030648070127719)

<a id="faq-phone-type"></a>

### 接码号、虚拟号、实体 SIM 和 eSIM 怎么选？

建议避开接码平台和虚拟号，选支持地区实体运营商、能长期持有的号码。官方要求号码在支持地区、能收短信，不接受 VoIP、Google Voice 这类虚拟号，验证后也不能直接更换。挑卡看四点：能收短信、月租低、保号规则明确，并且能写进你的手机。实体卡和 eSIM 只是载体不同，留意部分旅行 eSIM 只有流量不能收短信。国行手机没有 eSIM 的话，可以用 eSIM 写卡工具卡。至于号码归属国要不要和 IP 一致，官方说明里没有这项要求，也没有明确证据表明一致更安全。

依据：官方说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#phone-verification)

- [Claude 手机号验证说明](https://support.claude.com/en/articles/8287232-verify-your-phone-number)
- [YuzuCMZ：别用公共接码](https://x.com/YuzuCMZ/status/2108827344131801401)
- [don\_tech1：远离接码平台](https://x.com/don_tech1/status/2108867349659177046)

<a id="faq-account-sharing"></a>

### 共享账号、一机多号和多设备登录有什么区别？

三种情况性质不同。多设备登录是你本人在自己的电脑和手机上用同一个账号，这可以。共享账号是多人共用同一身份，拼车或交出 Cookie 都违反条款，多人协作要用 Team 成员权限；已经交出去的，先结束对方会话再改邮箱或 Google 密码。一机多号是在同一台电脑上登多个账号，换号时按第一篇「04 · 清理 Claude 本地数据」清掉 ~/.claude.json 和桌面端应用数据，避免新旧账号带着同一个设备标识（是否会因此封号没有明确证据）。个人和工作组织也可能共用同一个登录邮箱，操作前先确认当前选中的组织。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#sharing)

- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

<a id="faq-active-sessions"></a>

### 怎样检查陌生会话，看到陌生城市就要退出吗？

不用光看城市名就立刻退出。去 Claude 设置的账号页翻活跃会话，把设备、浏览器和更新时间跟自己的操作对一遍。页面显示的地点只是 IP 近似定位，先结合自己的网络出口认一下。确认不是自己的会话再结束它，同时去 Google 账号或邮箱里查一遍设备和近期安全活动。

依据：官方说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#sessions)

- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)
- [Google 账号安全检查](https://support.google.com/accounts/answer/46526)

<a id="faq-mail-images"></a>

### 邮件图片和登录链接需要单独处理吗？

这两样要分开看。外部图片可以按你的隐私习惯，在邮箱里设成加载前先询问，但别把“打开邮件就泄露真实位置”当成统一结论，Gmail 等服务本身就有图片保护机制。登录链接直接参与认证，点之前先确认是自己刚发起的登录。官方支持在别的设备上打开邮件，再输入页面显示的验证码。本站的做法是统一在电脑上登录 Claude 的那个浏览器里用，手机上收到邮件就把链接复制到这个浏览器打开，不过没有明确证据表明在手机上点会出问题。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#register)

- [Gmail 外部图片设置](https://support.google.com/mail/answer/145919)
- [yueluo\_jz：跨环境点击登录邮件](https://x.com/yueluo_jz/status/2106685173047886210)
- [suyuan1711：复制链接到登录用的浏览器](https://x.com/suyuan1711/status/2102744129235193975)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

<a id="faq-verification-types"></a>

### 人机验证、邮箱短信验证和证件自拍验证是一回事吗？

不是。人机挑战检查的是当前访问，邮箱和短信确认联系方式在你手里，Persona 证件和自拍才是身份核验。碰到了先保存完整提示并分清是哪一种，再去查浏览器、网络，或者准备本人有效证件。如果已经出现停用页面，那要另走账号复核流程。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#verification-types)

- [Claude 身份验证说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude 手机号验证说明](https://support.claude.com/en/articles/8287232-verify-your-phone-number)

<a id="faq-identity"></a>

### 验证过身份，账号以后就安全了吗？能用接口提前查要不要 KYC 吗？

都不是。官方说明身份验证用于确认身份与安全合规检查，通过核验并不保证账号以后不被封。按 2026 年 11 月后的社区反馈，订阅阶段触发的 Persona 核验与风控触发的 Portal 核验情况不同，不支持地区证件即便通过核验，后续仍可能停用；提交证件前请先权衡隐私成本与结果预期。至于社区流传用未公开的 kyc\_status 组织接口自查的做法，返回无需核验只表示此刻不需要，不能预测付款后是否会弹 KYC，且未公开接口随时可能变动。严禁把 Org ID、Cookie 或 sessionKey 提交给任何第三方检测站，这等同于交出账号控制权。

依据：官方说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#persona)

- [官方身份验证说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)

<a id="group-billing-identity"></a>

## 支付与订阅

<a id="faq-subscription-channel"></a>

### 官网、App Store 和 Google Play 订阅有什么区别？

主要差在订单归谁管、能用什么支付方式，以及后面取消和退款要走哪个入口。付款前先核对商店账号和当前登录的 Claude 账号，付完把商店订单和 Claude 套餐状态都保存下来。出问题先沿原购买渠道查订单，别在另一个渠道重复购买。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#payment-check)

- [Claude 退款与购买渠道](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-billing-region"></a>

### 账单地区、商店地区和网络出口是同一件事吗？

不是。账单资料归支付服务管，应用商店地区决定商店内容和购买条件，出口 IP 只表示那次连接的公网路径。三项要分别核对，并确认满足服务支持条件，账单资料填自己真实的。注意网页改了付款资料，不代表手机商店已经跟着同步。付款时尽量让出口、发卡国、账单地址和商店地区是同一个国家，不过没有明确证据表明不一致就会封号。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#payment-check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-payment-method"></a>

### 实体卡、虚拟卡、代充和网页钱包支付，要核对什么？

用卡前先核对五件事：卡片归属、发行方支持范围、账单资料、余额和验证能力，付完保存能对应到本人订单的凭证。别光凭虚拟卡名称或别人支付成功的经历就跳过这些核对，代充还牵扯账号和付款控制权问题。按 Stripe 官方文档机制，网页结账选 Apple Pay 或 Google Pay 依然走 Stripe 通道并受 Stripe Radar 评估，令牌化钱包仍关联卡指纹与发卡行信息；旧被封卡绑进钱包仍存在关联风险。只有手机 App Store 或 Google Play 应用内购由商店作为收款方隔离卡片信息。多账号共用支付资源的案例可以拿来对照，但不能据此推算出固定的封号数量阈值。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#payment-check)

- [Stripe 文档：Apple Pay 与 Google Pay 支付机制](https://docs.stripe.com/payments/wallets)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)

<a id="faq-ios-giftcard-hold"></a>

### 充完美区礼品卡订阅报「Your purchase could not be completed」怎么办？

刚充大额美区礼品卡点订阅触发此报错，通常是 Apple 账单风控暂停了本次内购。处理分三步：第一步立刻停点，不要连续猛点重试，否则可能升级为停用 Apple ID；第二步前往 Apple 支持页（getsupport.apple.com）选账单与订阅类目联系在线 Chat 或预约回电，如实说明是合法自购礼品卡用于正常软件订阅；第三步等待 24–72 小时收到恢复提示后再试。72 小时是社区常见经验，不是 Apple 官方承诺时限。首次建议先用 $10–$25 小额跑通，平时按月按需充值、留存官方购买收据。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#payment-check)

- [Apple 支持：无法完成购买的处理说明](https://support.apple.com/en-us/118284)

<a id="faq-payment-upgrade"></a>

### 刚注册能直接订阅或升级吗？扣款后没开通怎么办？

可以，确认登录和套餐入口正常后按需要订阅或升级就行。如果扣了款却没开通权益，先核对购买用的商店账号、Claude 邮箱、订单状态和当前组织，再沿原购买渠道联系处理，不要连续重复付款。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#payment-check)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude 退款与购买渠道](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)

<a id="group-device-browser"></a>

## 浏览器与设备

<a id="faq-browser-profile"></a>

### 必须使用指纹浏览器吗？普通浏览器怎样准备？

不用，反而更推荐平时用的普通原版浏览器配合独立个人资料（Profile）。不建议用指纹浏览器有公开依据：第一，Anthropic Trust Center 的 Subprocessors 列表包含 Sift、Arkose Labs、hCaptcha 等反欺诈与人机识别服务；第二，UC Davis 学术研究 FP-Inconsistent 表明，伪造浏览器指纹容易在软硬件属性之间暴露空间与时间不一致；第三，商业指纹识别与反欺诈厂商会直接标记指纹伪装异常。如果日常浏览器登过别的 Claude 账号、装过改指纹或拦截脚本扩展，或还有别人共用，直接新建一个原版浏览器独立个人资料即可，同时不要重登旧号关联的 Google 账号。独立个人资料只隔离账号、扩展和站点数据，不会改变公网出口。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#register)

- [Anthropic Trust Center：Subprocessors](https://trust.anthropic.com/)
- [UC Davis：FP-Inconsistent 指纹一致性研究](https://arxiv.org/abs/2406.07647)
- [Chrome 独立个人资料](https://support.google.com/chrome/answer/2364824)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-incognito"></a>

### 独立浏览器配置和无痕模式分别隔离什么？

长期分开用选独立个人资料，临时排查选无痕模式。独立个人资料会把账号、历史和设置长期分开存。无痕模式只适合临时测一下是不是旧站点数据影响了登录，而且打开期间照样会用临时 Cookie，也不会对网站隐藏你的网络地址。另外，关掉无痕窗口只算清了那次浏览器会话，别误以为其他客户端也都跟着退出了。

依据：技术文档

详细步骤：[账号、支付与 KYC](./guides/05-account.md#register)

- [Chrome 独立个人资料](https://support.google.com/chrome/answer/2364824)
- [Chrome 无痕模式说明](https://support.google.com/chrome/answer/95464)

<a id="faq-browser-extensions"></a>

### 同步、Cookie、定位和扩展应该怎么检查？

先看浏览器同步有没有把旧扩展和旧设置又带回来，再查一遍站点数据，以及定位、相机这些权限。扩展只留自己知道用途的，遇到登录问题就一次停掉一个再复测。清理数据时尽量只清相关站点，别把其他工作的会话和资料一起删掉了。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#register)

- [Chrome 独立个人资料](https://support.google.com/chrome/answer/2364824)
- [Google 账号安全检查](https://support.google.com/accounts/answer/46526)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="faq-old-device"></a>

### 登录过受限账号的设备，是否必须重装或清空？

不用重装，按第一篇的做法清理就行。先清掉旧代理设置和钥匙串里的 Claude 凭据，再让 Codex 按 claude、anthropic 关键词把整台电脑扫一遍，顺手清掉各浏览器里 Claude 相关网站的 Cookie 和站点数据。电脑上 Claude Code 的设备标识存在 ~/.claude.json（含 machineID、userID 与已登录账号记录），桌面端的在应用数据目录（userData）里，都不绑硬件，清掉会重新生成；不清直接换号，或换机迁移时把这两处整包复制过去，服务端看到的就是同一台设备。手机端要区分平台：Anthropic Trust Center 子处理商列表包含 Sift，其开源 Android SDK（SiftScience/sift-android）会读取 SIM 卡国家码（getSimCountryIso）和按应用签名派生的 ANDROID\_ID，所以安卓端清数据或重装同签名应用换不掉设备标识；iOS 16+ 隐私限制不同，不暴露永久硬件 ID 且已收紧运营商国家接口，不要将两者混为一谈。项目里的 CLAUDE.md、.claude 目录这类工作资料默认留着，删东西前先备份。删本地文件不会解除服务器限制，也没有明确证据表明能降低封号风险，主要是防止旧登录信息和新账号串用。

依据：编辑说明

详细步骤：[开始前：基础准备](./guides/01-clean-start.md#local-data)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [gkxspace：钥匙串与应用支持目录里的残留](https://x.com/gkxspace/status/2101993381303820704)
- [AYi：三处常漏的本机残留](https://x.com/AYi_AInotes/status/2106639522586829094)

<a id="faq-multiple-devices"></a>

### 多设备、虚拟机、云电脑和远程使用，要检查哪些区别？

关键是分清程序到底跑在哪台机器上，查出口也要在真正发起请求的那台设备上查。远程操作本地电脑，和直接把程序跑在云主机上并不一样。每一台用到的设备，都要分别核对程序运行位置、实际登录的账号、代理路径和凭据放在哪。更新、重装或迁移之后，记得重新查一遍会话和分流，不用的设备直接撤掉访问权限。

依据：编辑说明

详细步骤：[开始前：基础准备](./guides/01-clean-start.md)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)
- [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

<a id="group-locale"></a>

## 地区、语言与定位

<a id="faq-language"></a>

### 必须用英文系统、英文浏览器或英文提问吗？

不是必须，这属于可选保守项。提问直接用中文、用中文输入法即可，有人一直中文沟通照样长期正常使用。在出口检测页里，语言未对齐只会标黄「需要确认」，不会拉红整页。普通用户可先跳过；如果反复遇到人机验证或追求高一致性，再把打开 Claude 的浏览器首选语言第一位改成英文（美国出口选 English (United States) / en-US，非英语出口首选英文即可），不必动系统语言。Safari 跟随系统语言，不想改系统就换 Chrome 这类能单独设语言的浏览器。桌面端或手机 App 是否改系统语言也属于可选保守项。

依据：社区经验

详细步骤：[时区和语言](./guides/04-locale-privacy.md#language)

- [Hypewangyolo 的时区与语言对齐经验](https://x.com/Hypewangyolo/status/2073440851653750924)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Mileson07 的封号信号梳理](https://x.com/Mileson07/status/2108030648070127719)
- [Enzozhz：东八区、中文环境，每周用满](https://x.com/Enzozhz/status/2083789810058101120)
- [kevinma\_dev\_zh：机房线路、中文沟通，账号用了两年](https://x.com/kevinma_dev_zh/status/2104114796048347647)

<a id="faq-timezone"></a>

### 系统时区要改吗？改成哪里？

属于可选保守项，不是强制要求。改系统时区会影响本机日程与时间显示，目前没有证据说明东八区会单独导致封号，也有人全程东八区长期正常使用。在出口检测页里，时区未对齐只会标黄「需要确认」，不会拉红整页。普通用户可先跳过；如果反复遇到人机验证或追求高一致性，再改成与 Claude 出口同一城市的时区（例如出口在洛杉矶选 America/Los\_Angeles），并让电脑和手机保持一致。

依据：社区经验

详细步骤：[时区和语言](./guides/04-locale-privacy.md#timezone)

- [suyuan1711 的时区跟出口设置](https://x.com/suyuan1711/status/2102744129235193975)
- [Hypewangyolo 的时区与语言对齐经验](https://x.com/Hypewangyolo/status/2073440851653750924)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [voidJan：时区与出口不一致后被封](https://x.com/voidJan/status/2107608561316692381)
- [Enzozhz：东八区、中文环境，每周用满](https://x.com/Enzozhz/status/2083789810058101120)

<a id="faq-location"></a>

### 定位权限、IP 定位和“位置元数据”有什么区别？

这是三件不同的事，只有前两处能在设置里关。第一处是浏览器里的网站位置权限，把 claude.ai 设为阻止就行，也可以干脆把网站位置默认设为拒绝。第二处是 Claude 设置 → 隐私里的位置信息（Location metadata），如果不需要按位置给出的结果就直接关掉。第三处是 IP 定位，它来自你的网络出口，不受前面两处开关影响。官方帮助页写明，平台为安全和反滥用做的粗略位置判断照常进行，网络出口的位置照样看得到。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#privacy)

- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)
- [Claude 位置信息说明](https://privacy.claude.com/en/articles/11186740-does-claude-use-my-location)

<a id="faq-work-hours"></a>

### 需要按出口地区作息、刻意限制每天使用时间吗？

不用刻意按出口地区的作息来用。目前没有明确证据表明需要模拟当地作息，也没有公开的安全使用时长或并发数，有人长期每周把额度用满照样正常。另外，全天在线和全天连续调用是两回事。

依据：社区经验

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#usage)

- [AYi 的 Claude 配置文章](https://x.com/AYi_AInotes/status/2106639522586829094)
- [xiangxiang103 的使用习惯清单](https://x.com/xiangxiang103/status/2106199734931325243)
- [Enzozhz：东八区、中文环境，每周用满](https://x.com/Enzozhz/status/2083789810058101120)

<a id="faq-regions"></a>

### 支持地区是怎么规定的？

以 Anthropic 官方支持地区政策为准。人实际身处不支持地区，或所在机构的总部、控股方在不支持地区，都不在支持范围内；官方申诉说明也把在不支持地区创建账号列为封号原因之一。想知道当前 Claude 出口是否在 Anthropic 支持地区名单内，可以直接打开本站出口检测页（/check/）核对：出口不在支持名单内，或位于香港、澳门以及乌克兰被排除行政区，会直接判不通过。

依据：官方说明

详细步骤：[看懂封号提示](./guides/notice.md)

- [官方支持地区政策](https://www.anthropic.com/supported-countries)
- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="group-tools-usage"></a>

## Claude Code 与日常使用

<a id="faq-authentication"></a>

### 订阅登录、OAuth、API Key 和中转地址分别管什么？

这三样各管一摊。订阅登录（OAuth）用的是 claude.ai 账号的订阅额度。API Key 是 Console 生成的密钥，单独计费。中转地址（ANTHROPIC\_BASE\_URL）决定请求发到哪里。用 Claude Code 应该走订阅登录，让请求直接发给官方。如果环境里残留着 API Key，它会覆盖订阅登录。要是残留着中转地址，请求就会发到别处。登录完让 Codex 核对一遍就行。

依据：编辑说明

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#config)

- [lonely\_goodness 的官方口径整理](https://x.com/lonely_goodness/status/2108769136839213440)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

<a id="faq-third-party-tools"></a>

### 官方客户端、第三方工具和自建集成怎么选择接入方式？

优先用官方客户端，也就是 claude.ai 网页、官方桌面端和手机 App，以及用官方安装脚本装的 Claude Code。别把订阅的登录授权、Cookie 或 Session 接进第三方 Agent 客户端、聚合网关或反代工具，官方规定第三方不能代收、保存或转发 claude.ai 的登录凭据。有指南把这类接入列为封号反馈里常见的一类，但没有样本统计支持“最多”，也有人长期这样用没被封，不过没被封不代表合规。第三方工具要用 Claude，就用 Console 生成的 API Key，这是单独计费的，订阅不自带 API 额度。至于 Agent SDK，只限你用自己的订阅跑自己的脚本，别人基于它做的第三方产品仍要用 API Key。

依据：官方说明

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#official-client)

- [goan999999 的工具与用量检查](https://x.com/goan999999/status/2108808846898819524)
- [AYi 的 Claude 配置文章](https://x.com/AYi_AInotes/status/2106639522586829094)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [waxyslave：订阅接第三方一年未被封](https://www.reddit.com/r/ClaudeCode/comments/1wd1jwg/)

<a id="faq-credential-sharing"></a>

### 多账号轮换和共享凭据会带来什么问题？

都违反官方规则：条款禁止共享登录信息，使用政策禁止用多账号轮换绕限额。登录信息、Cookie 和 API Key 别交给别人，发截图或日志前先去掉里面的 token。API Key 泄漏了直接去 Console 删掉重建，只删截图没用。多人协作直接开 Team 套餐，每人占一个席位。

依据：编辑说明

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#official-client)

- [goan999999 的工具与用量检查](https://x.com/goan999999/status/2108808846898819524)
- [lonely\_goodness 的官方口径整理](https://x.com/lonely_goodness/status/2108769136839213440)
- [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

<a id="faq-usage-limits"></a>

### 长时间运行、并发任务、额度用满后怎样安排？

限额不是封号。目前个人付费方案分为 Pro（$20/月）、Max（$100/月，原 Max 5x）与 Ultra（$200/月，原 Max 20x）；按官方定价页，已验证的 Ultra 账号已取消 5 小时限额，仅按每周总量控制，可在 Settings → Usage 核对是否还有 Current session 栏。达到限额时看一眼重置时间，等到重置再用，别反复重试。网页、桌面端和 Claude Code 共用同一份额度，用多个账号轮换绕限额违反使用政策。平时留点余量是稳妥习惯，但不是官方安全线。

依据：编辑说明

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#usage)

- [Claude 官网：Plans & pricing](https://claude.com/pricing)
- [goan999999 的工具与用量检查](https://x.com/goan999999/status/2108808846898819524)
- [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)
- [Claude 用量与长度限制](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [ponzi\_btc\_eth：额度一刷新就用完，后来被封](https://x.com/ponzi_btc_eth/status/2109100402885198159)
- [Enzozhz：东八区、中文环境，每周用满](https://x.com/Enzozhz/status/2083789810058101120)

<a id="faq-content-warnings"></a>

### 模型拒答、内容警告和账号停用有什么区别？

这是程度完全不同的三回事。一次拒答只说明这次请求没被处理，不等于账号停用；收到正式警告或停用页面时，要看完整措辞才能判断。逆向与渗透测试、批量提取模型推理（蒸馏）以及生化高敏内容容易触发安全拦截甚至封禁，遇到单次拒答不要换着说法反复硬试。合规防御安全研究或生命科学专业研究者，可通过官方验证门户（portal.anthropic.com）申请 Cyber Verification Program 或生命科学项目通道。

依据：官方说明

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#errors)

- [Claude 官方警告与申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)
- [Anthropic：Expanding the Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program)
- [Anthropic：生命科学客座研究者验证通道](https://www.anthropic.com/news/open-call-guest-investigators-life-sciences)

<a id="group-privacy"></a>

## 隐私设置

<a id="faq-model-training"></a>

### “帮助改进 Claude”开关怎么理解？

这个开关不防封，开不开按你自己意愿就行。它在 Claude 设置 → 隐私里，管的是你的对话能不能用来训练模型。官方说明关掉后对话保留 30 天，开着则会保留 5 年。不过被安全系统判定违规的对话，就算关了也可能进入安全审查。改完记得刷新页面，确认开关的实际状态。

依据：编辑说明

详细步骤：[账号、支付与 KYC](./guides/05-account.md#privacy)

- [AYi 的 Claude 配置文章](https://x.com/AYi_AInotes/status/2106639522586829094)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)
- [Claude Code 数据使用](https://code.claude.com/docs/en/data-usage)
- [Claude 模型改进隐私设置](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)

<a id="faq-code-telemetry"></a>

### Claude Code 遥测、错误报告和网页隐私开关一样吗？

不一样。网页的隐私开关管的是账号数据的用途。Claude Code 的遥测、错误报告和非必要流量，要在 ~/.claude/settings.json 的 env 里关，改完下次启动生效。注意关掉遥测会连带关掉功能开关，Remote Control 可能用不了，用得到的话自己权衡。如果关掉非必要流量，就等于同时关掉自动更新、反馈命令、错误报告和遥测。设了它之后要定期手动更新（例如运行 claude update），不想关自动更新的话，只设遥测和错误报告这两项就行。

依据：技术文档

详细步骤：[Claude Code 与日常使用](./guides/06-tools-usage.md#telemetry-settings)

- [Claude Code 数据使用](https://code.claude.com/docs/en/data-usage)
- [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

<a id="group-notice"></a>

## 看懂提示和原因

<a id="faq-403"></a>

### 403 就代表被封了吗？

不一定。403 只是“拒绝访问”的通用错误，不直接等于被封。官方 Claude Code 常见问题里说，登录后报 403，通常是管理员还没给工作区开通 Claude Code，或者公司网络代理在干扰。先看完整提示和报错位置，再查一下邮箱有没有收到通知邮件。

依据：官方说明

详细步骤：[看懂封号提示](./guides/notice.md)

- [Claude Code 常见问题](https://support.claude.com/en/articles/14554922-claude-code-user-faq)

<a id="faq-notice-words"></a>

### On hold、Suspended、Disabled 是同一回事吗？

不能光凭单个词下判断。先把完整提示保存下来，再分清是你本人账号被封了，还是你所在的组织被暂停了。如果是组织被暂停，按官方说明可以在受限页面直接对这个组织点 Request a review。

依据：官方说明

详细步骤：[看懂封号提示](./guides/notice.md)

- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="faq-wave"></a>

### 这是集中出现的问题，还是只有我的账号出问题？

可以去本站的事件时间线看看，对照一下同一时间段的一手报告和员工公开回应。不过就算别人同期也被封了，也不能证明你的原因和他们相同。

依据：编辑说明

<a id="faq-why"></a>

### 账号出问题后，怎样结合本站资料逐项排查？

先把完整提示、出事时间、用的客户端和最近做过的改动记下来，再依次检查服务状态、账号权限、登录凭据和实际网络路径。接着用本站案例库筛选环境相近的案例，点进去看作者当时的操作和后续处理。如果收到了官方通知，也一并对照通知内容来看。

依据：编辑说明

详细步骤：[看懂封号提示](./guides/notice.md)

<a id="group-appeal"></a>

## 申诉、退款与数据

<a id="faq-appeal-entry"></a>

### 官方申诉入口在哪里？

按官方申诉说明，先用被封的账号登录 claude.ai，再打开 claude.ai/restricted 填申诉表单，不登录是打不开的。如果你本人账号正常、只是所在组织被暂停了，就在受限页面对这个组织点 Request a review。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-entry)

- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="faq-appeal-materials"></a>

### 申诉应该准备哪些内容？

提前准备好这几样：账号邮箱和套餐、收到的完整提示原文、发生时间和时区、此前做过的操作，以及已有的工单。写的时候把确定的事实和自己的猜测分开。密码、Cookie 和证件千万不要交给本站或其他第三方，本站不收集这些材料。

依据：编辑说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-entry)

- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="faq-appeal-wait"></a>

### 多久会回复？要不要反复提交？

官方没有给固定处理时间，申诉说明还提示近期回复比平时慢，也不要反复提交。帮助中心的支持本来就是异步处理，同一个问题只保留一个会话就行。如果没收到回复，直接回复申诉结果那封邮件，或者在帮助中心原来那条对话里跟进，重复开新请求通常更慢。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-wait)

- [官方支持说明](https://support.claude.com/en/articles/9015913-how-to-get-support)
- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="faq-cant-login"></a>

### 登录不了，还能取消订阅或处理账单吗？

可以，直接联系官方支持。要是登录不了，或者登录后只看到受限页面、进不了设置，就去帮助中心右下角打开消息窗口，选 I can’t login。那边可以协助取消订阅、检查退款资格和导出数据，但需要核实账号和付款信息。另外注意，这和申诉结果是两件事。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-cancel)

- [官方支持说明](https://support.claude.com/en/articles/9015913-how-to-get-support)

<a id="faq-refund-auto"></a>

### 被封后能退款吗？

一般不退，具体能不能退取决于付款渠道。官方退款说明写明，除了条款规定或法律要求之外，付款不退。官网订阅可以在帮助菜单里查退款资格，要是进不了设置，就去帮助中心的消息窗口选 I can’t login。App Store 买的只能向 Apple 申请，获批后美区 PayPal 原路退回，礼品卡退回 Apple ID 余额。Google Play 买的，付款后 48 小时内可以直接在 Google Play 申请，超过 48 小时再找 Anthropic 支持核查。收到退款邮件、取消续费和钱到账，这三件事要分别确认。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-refund)

- [官方退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)

<a id="faq-refund-cancel"></a>

### 申请退款等于取消续费吗？

不等于。官方退款说明写得很清楚，向 Apple 申请退款不会取消订阅，得另外去取消。按官方取消订阅的说明，建议在下次扣费前至少 24 小时操作。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-cancel)

- [官方退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)
- [官方取消订阅说明](https://support.claude.com/en/articles/8325617-cancel-your-pro-or-max-subscription)

<a id="faq-export"></a>

### 被封后还能导出历史数据吗？

可以试试。按官方说明，因违反使用政策被封的 Free、Pro、Max、Ultra 账号仍可以登录导出数据或删除账号，入口就在申诉表单同一个页面里。不过能导出的范围可能受限。

依据：官方说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-export)

- [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="faq-record"></a>

### 申诉被拒、后来恢复、又被封，该怎么记录？

自己把每次的通知邮件和日期都保留好就行。本站整理案例时，会把后续情况作为同一账号的新观察往下追加，旧状态照样保留。要是重新注册了账号，那就按另一个账号算，不算原账号恢复。

依据：编辑说明

详细步骤：[被封之后：申诉与退款](./guides/07-appeal.md#appeal-entry)

<a id="group-cases"></a>

## 怎样参考别人的案例

<a id="faq-no-guarantee"></a>

### 住宅 IP、英文环境、老邮箱和付费套餐，应该怎样搭配参考？

别把这些条件捆成一套照抄，拆开一项项核对就行。网络看实际路由，邮箱看控制权和恢复能力，套餐按自己需要的功能和额度选，语言按实际使用需要来设。排查时优先解决能观察到的问题，一次只改一项，改完把结果记下来。案例里的组合可以提供检查思路，但不是已经验证过的通用配方。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)

<a id="faq-available-meaning"></a>

### 案例里标“可用”的账号，说明以后也不会被封吗？

不能。“可用”只说明发原帖的时候作者说还能用。刚注册、用了一周和用了半年差别很大，发完帖子之后账号怎么样了，本站不一定知道。

依据：案例证据边界

<a id="faq-config-not-advice"></a>

### 怎样参考别人的配置，哪些地方需要自己验证？

先看清对方的客户端版本、使用阶段和观察时间，再看具体是哪些操作解决了报错。照着配完之后，用自己的连接日志、出口和账号状态复测一遍，动手前记得留好改动前的恢复点。另外，同一作者多个账号的记录要放在一起看，别重复当成多份独立证据。

依据：编辑说明

详细步骤：[规则分流配置](./guides/03-routing.md#check)
