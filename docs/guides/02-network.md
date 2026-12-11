> 原文同步自 [claude403.com](https://claude403.com/guide/network/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# VPS 与节点配置

自己搭一个固定出口、只有你在用的节点。你买 VPS、准备密钥，剩下的部署和配置交给本地 Codex。

本篇速览

- **动手前**：先在电脑上装好一个支持 VLESS + REALITY 的代理客户端，放着不用配，第 05 节再用。
- **你亲手做 3 件事**：买支持地区的 VPS → 往商家后台贴公钥（或输一次密码）→ 查一下 IP 评分。
- **交给 Agent 做 3 件事**：配免密 SSH → 装 Xray 服务端 → 把节点导入客户端并开 TUN。第 04 节接住宅出口是**可选项**，只用机房 VPS 可以跳过。

<a id="choose"></a>

## 01 · 购买 VPS

- **商家**：推荐 [DMIT](https://www.dmit.io/aff.php?aff=29010) 和 [搬瓦工](https://bandwagonhost.com/order/ecommerce/Los%20Angeles/USCA_2)，按线路、预算和维护条件选。哪家更不容易封号，目前没有明确证据。
- **地区**：必须在 [Anthropic 支持地区名单](https://www.anthropic.com/supported-countries)内，别买香港、澳门。下文拿美国举例，不强制买美国；选其他支持地区时，后面的住宅出口、各设备节点、分流和 DNS 都按新地区对齐。
- **套餐与系统**：系统建议选 Debian，下单前看清续费价格和流量，注册和支付按真实信息填。
- **买完记三样**：打开实例管理页，记下公网 IP、SSH 端口和登录用户名（通常是 root）。

- 买 DMIT 时，下单前先做第 02 节第 1 步让 Agent 生成密钥，下单时直接选上这把钥匙。
- 买完先跳去 [06 · 查询 IP 纯净度](#ip-score) 测一次评分，不行就先换 IP，省得后面返工。

<a id="connect"></a>

## 02 · 准备密钥，让 Codex 连上 VPS

目标是让你在本机终端输入 `ssh <your_vps_name>` 就能直接免密登进 VPS，后面 Agent 部署代理、查日志都走这条命令。`<your_vps_name>` 是你给 VPS 起的名字，同时作 SSH 别名和客户端里的节点名。想自动替换下面指令里的尖括号，点开本页上方的「我的配置」填一次就行。

1. **在本机生成 SSH 密钥**。公钥以 `ssh-ed25519` 开头，可以公开；私钥留在本机，不要发给任何人。

   交给 Agent 生成 ed25519 SSH 密钥并打印公钥

   <details>
   <summary>查看完整指令</summary>

   ```
   在本机生成一把 ed25519 SSH 密钥（已有就复用），把公钥那一行显示给我。用什么命令按我这台电脑的系统决定。
   ```

   </details>
2. **把公钥放到 VPS 上**，按商家二选一：

   - **DMIT（默认禁止 root 密码远程登录）**：后台左侧点 Services → 顶部 SSH Keys → Add Key，粘入公钥并命名保存。没下单就购买时选这把钥匙；已经买好了就进实例点 Access → Change Key，选中后点 Save to Instance，勾选 Agree to mandatory Shutdown 点 Confirm 重启（必须在 DMIT 后台重启，别在系统里自己重启）。
   - **允许密码登录的 VPS（如搬瓦工）**：IP 和 SSH 端口以商家后台为准（搬瓦工的端口通常不是 22）。让 Agent 给你一条命令，粘到本机终端跑一次、提示时自己输一遍 root 密码，以后就免密了。

     交给 Agent 生成上传公钥到 VPS 的命令 拿到命令后自己在终端运行并输入一次 root 密码

     <details>
     <summary>查看完整指令</summary>

     ```
     我的 VPS 公网 IP 是 <VPS 的 IP>，SSH 端口 <端口>，用户名 root，允许密码登录。按我这台电脑的系统，给我一条命令，把刚才那把公钥追加到 VPS 上 root 用户的 ~/.ssh/authorized_keys（macOS、Linux 可以用 ssh-copy-id；Windows 没有这个命令，换成等效写法）。只给命令，由我自己在终端运行、自己输入 root 密码。
     ```

     </details>
3. **配好 SSH 别名并测通**：

   交给 Agent 配置 SSH 别名并测试免密登录

   <details>
   <summary>查看完整指令</summary>

   ```
   这台 VPS 的公网 IP 是 <VPS 的 IP>，SSH 端口 <端口>，用户名 root。把它配成 SSH 别名 <your_vps_name>，并验证 ssh <your_vps_name> 能免密登录。
   ```

   </details>

**怎么算过：**Agent 回复 `ssh <your_vps_name>` 免密登录成功。

**为什么不直接把 root 密码交给 Codex？** 用密钥你最多自己输一次密码。DMIT 默认不允许 root 密码远程登录，发了也用不上。Codex 跑命令时也没法替你在密码提示里输入。而且密码发进聊天就会一直留在记录里。

<a id="proxy"></a>

## 03 · 把代理配置交给 Codex

连上 VPS 后，把 Xray 服务端（VLESS + REALITY，监听 443）和防火墙全交给 Agent 部署。这一步只管服务端，把节点导进本机客户端留到第 05 节。

交给 Agent 在 VPS 上部署 Xray 服务端与防火墙 仅配置服务端，含 BT 与内网拦截规则

<details>
<summary>查看完整指令</summary>

```
请连接 <your_vps_name>，部署一个代理给我的客户端用：
1. 先只读检查系统、已有服务和端口占用；改任何配置前先备份，不动 SSH 和其他服务。443 被占用就先告诉我。
2. 用 Xray 官方发行版的当前稳定版，协议 VLESS + REALITY，flow 用 xtls-rprx-vision，传输 TCP，监听 443。
3. REALITY 的目标站由你挑：境外、支持 TLS 1.3 和 HTTP/2、访问时不跳转的大站。先验证握手，再把 dest 和 serverNames 填成同一个站。
4. UUID、密钥对和 shortId 都现场生成。私钥只留在服务器上，不要发给我。
5. 用 systemd 管理：专用低权限用户运行，只给绑定 443 的权限，开机自启，失败自动重启。配置文件只允许 root 和这个用户读。日志只留 warning，不开访问日志。
6. 出站直接从 VPS 走。如果 VPS 有 IPv6，出站只用 IPv4（Xray 里对应 UseIPv4 策略），并告诉我实际出口 IP。
7. 路由里加两条拦截规则，放在其他出站规则前面：BitTorrent 流量（protocol 为 bittorrent）送到 blackhole 出站；发往内网和保留地址的流量（geoip:private）也送到 blackhole。BT 规则要靠入站嗅探才能识别，先确认 443 入站开了 sniffing，没开就打开，否则这条规则不生效；geoip:private 需要 geoip 数据文件，确认 Xray 能读到它。
8. 配防火墙：入站只放行 SSH 端口和 443，以及系统续租 IP 需要的 DHCP 和 ICMP，出站不限制。启用前先确认实际 SSH 端口，并设好几分钟后自动撤销的回滚；用新连接确认还能登录后，再取消回滚并设为开机加载。
9. 这一步只管服务端，不要动我电脑上的代理客户端，也不要生成客户端配置。验证只在 VPS 上做：服务状态正常、443 在监听、从 VPS 出站的 IP 是它自己的 IPv4，路由里拦截 BT 和内网地址的两条规则都在、排在其他规则前面。
最后告诉我：已验证的结果、需要我做的事、没做完的事、怎么回滚。
```

</details>

**怎么算过：**中间按 Agent 提示确认防火墙回滚测试，最后它回复 443 监听正常、实际出口为 VPS 自己的 IPv4，且 BT 与内网拦截规则排在最前面。

指令里会顺手拦掉 BT 和发往内网地址的流量：独享 IP 跑 BT 容易招来版权投诉、连累 IP 或整台 VPS 被停用；拦内网是防止走节点的流量访问到 VPS 本机和同机房内网服务。

<a id="stability"></a>

## 04 · 可选：给 VPS 接上住宅出口 可选

只用机房 VPS 就能正常用，想给出口套一层静态住宅 IP 再做这节，不然直接跳过看第 05 节。机房出口和住宅出口哪个更不易封、换出口会不会封号，目前都没有明确证据；固定一条验收过的线路，至少人机验证途中不会因为出口跳变反复弹窗，出问题也好查。

**接上之后怎么走：**VPS 上 Xray 的全部出站都会从住宅 IP 出去，电脑客户端不用改，策略组 `<your_group_name>` 照旧只放 `<your_vps_name>`。住宅连不上时直接失败，不回落 VPS 直连。规则模式下只有命中[分流篇 Claude 规则](./03-routing.md#clash-rules)的流量会进来，全局模式全部进来、住宅流量消耗更快；VPS 自身更新等流量不走 Xray。

1. **买住宅代理**：按 **静态 ISP（住宅）**、**独享**、**SOCKS5** 三项来挑，地区一般跟 VPS 选同国（默认美国）方便核对。下单前看清是否固定独享、来源说明和售后，明显比同类便宜的先问清来源；商家要身份验证按真实资料填。这组参数能不能防封没有明确证据。
2. **把凭据存成文件**：商家给的地址、端口、用户名、密码存进本机一个文本文件，不要贴进聊天，把文件路径填进本页上方「我的配置」。
3. **让 Agent 接进 Xray 并实测**：

   交给 Agent 把静态住宅出口接入 VPS 的 Xray 从本机文件读凭据，同时实测 UDP 转发

   <details>
   <summary>查看完整指令</summary>

   ```
   住宅代理的接入信息（地址、端口、用户名、密码）保存在 <文件路径>。请在 <your_vps_name> 上把它接成 Xray 的一个出站，让 Xray 的全部出站都经住宅代理出去：
   1. 全程不要在输出里显示密码。从文件读出凭据后直接写进服务器上的配置，测试命令不要把凭据写在命令行上、留进 shell 历史；测试用的临时文件用完删掉。
   2. 先在 VPS 上直接测试这个住宅代理，告诉我它的出口 IP、国家地区、ASN 类型（ISP / Residential / Hosting），以及是否支持 UDP 转发（实际发 UDP 请求测，不只看商家说明）。
   3. 改之前先备份 Xray 配置。
   4. 新增一个经住宅代理出去的出站，路由改成所有流量都走这个出站，不再从 VPS 直接出去。住宅代理连不上时，请求直接失败，不要回落到 VPS 直连，路由里不要留回落到直连出站的规则。
   5. UDP 按第 2 步的结果处理：住宅代理支持 UDP 的，UDP 也经住宅出去，和 TCP 同一个出口；不支持的，在路由里把全部 UDP 送到 blackhole 出站直接拦掉，让 UDP 请求马上失败。两种情况都不能让 UDP 回落到 VPS 直连，否则这部分流量会从 VPS 的 IP 出去。
   6. 拦截 BT 和内网地址的两条规则（protocol 为 bittorrent、geoip:private，都送到 blackhole）保留并排在最前面，上一步的 UDP 拦截规则（如有）排在它们之后、住宅出站之前；之前没加的现在补上，同样确认 443 入站开了 sniffing、geoip 数据文件 Xray 能读到。
   7. 凭据只写进服务器上的 Xray 配置，配置文件权限只允许 root 和 xray 用户读。
   8. 我的客户端配置不用改。
   9. 改完在 VPS 上经过 Xray 访问几个不同的网站（测试流量要走 Xray，不是直接从 VPS 的 shell 出去），出口都应是住宅 IP；能测 UDP 的，经 Xray 发一个 UDP 请求：走住宅的应从住宅 IP 出去，被拦的应直接失败，都不能从 VPS 的 IP 出去。再确认路由里拦截 BT 和内网地址的两条规则在最前面。
   最后告诉我：住宅出口 IP 和类型、住宅代理是否支持 UDP、UDP 最终是经住宅出去还是被拦掉、怎么切回 VPS 直出、怎么回滚。
   ```

   </details>

**住宅不支持 UDP 时的影响：**很多 SOCKS5 住宅代理不支持 UDP，Agent 会先实测，不支持就在 VPS 上把 UDP 全部拦掉，绝不回落 VPS 直连：

- Claude 网页和 Claude Code 走 HTTPS（TCP），不受影响；浏览器的 QUIC 会自动回落 TCP。
- WebRTC 也没法经 UDP 从 VPS 漏出去。
- 进了节点的语音、视频和游戏用不了。规则模式下国内应用本来就直连，日常要用这类应用选规则模式，再按[国内应用直连设置](./03-routing.md#udp-over-tcp)放行。

**怎么算过：**Agent 经 Xray 实测出口已是住宅 IP，且查出来的 ASN 类型不是 Hosting（显示 Hosting 多半不是住宅先找商家核实；显示 ISP 或住宅也只是辅助核对，不等于真实家宽）。

<details>
<summary>说法不一机房出口更容易封，住宅出口更安全</summary>

两边都有本人经历，但都没有单独控制出口类型这一个变量，比较不了两种出口的封号概率。

> 「之前放过独享机房 IP，但有被封过。」
>
>
>
> — [blyen46](https://x.com/blyen46/status/2108394458429722722)（支持 · 2026-10-09）

> 「我的账号活了半年多，用的就是普普通通的机房网络，网页也用code也用，还挂在远程 VPS 上跑。至今稳如老狗。」
>
>
>
> — [YuzuCMZ](https://x.com/YuzuCMZ/status/2108827344131801401)（反例 · 2026-10-10）

</details>

<details>
<summary>说法不一换一次出口 IP 就会封号</summary>

有人换了一次 IP 登录后被封，但没有排除其他原因。也有人偶尔换 IP，发帖时三个号都还正常。

> 「我在第五个号上亲自作死，仅仅是切换了一次 IP 登录手机 App，立刻喜提秒封。」
>
>
>
> — [voidJan](https://x.com/voidJan/status/2107608561316692381)（支持 · 2026-10-07）

> 「我使用的机房 IP，还偶尔换 IP，也没开过 TUN 模式」
>
>
>
> — [boltguo](https://x.com/boltguo/status/2109108338831282437)（反例 · 2026-10-11）

</details>

<details>
<summary>没有明确证据ASN 显示 ISP 或住宅，就是真住宅</summary>

ASN 类型和用途分类都来自各家查询服务的数据库。有人查到出口在数据库里显示 ISP、不是机房，追查网段归属后发现是代理批发商在用。

> 「它看起来像住宅，但懂行的能认出来。这是「ISP 代理」，不是真住宅。」
>
>
>
> — [bei351009016](https://x.com/bei351009016/status/2108930806995648599)（反例 · 2026-10-10）

</details>

<a id="client"></a>

## 05 · 把节点导入本机客户端

把搭好的节点导进开头装好的代理客户端，并开启 TUN 模式接管整机流量（Claude Code 这类不读系统代理的终端也能覆盖到）。客户端类型和版本由 Agent 自己识别。

交给 Agent 把节点导入本机代理客户端并开启 TUN 自动建策略组、关系统代理、设开机自启

<details>
<summary>查看完整指令</summary>

```
把节点 <your_vps_name> 加进我电脑上正在用的代理客户端（你自己查出是哪个客户端、什么版本）：
1. 加之前先备份客户端配置，不动我已有的节点和规则。客户端里已经有叫 <your_vps_name> 的节点，先告诉我，不要重复导入。
2. 节点参数到 <your_vps_name> 上的 Xray 配置里读；REALITY 的公钥在服务器上由私钥推出来，私钥留在服务器上，不要发给我，也不要写进客户端。节点名用 <your_vps_name>。能直接改客户端配置的就直接加；不能的话，生成导入文件或链接，告诉我在客户端里点哪里导入。
3. 建一个策略组，名字是 <your_group_name>，只包含节点 <your_vps_name>，手动选择并选中它；不要用自动选择、按延迟切换或故障转移。
4. 开启 TUN 模式，同时关掉系统代理，不要两样一起开。本机装了 Tailscale 的，让 100.64.0.0/10 和 Tailscale 进程直连，不被 TUN 接管。需要我授权的地方告诉我。
5. 把代理客户端设为开机自启；如果 Claude 桌面版设了开机自启，把它关掉，免得 Claude 比代理先启动。
6. 测试能正常打开 google.com，并确认经节点出去的 IP 是这台 VPS（VPS 已经接了住宅出口的，应是住宅 IP）。
最后告诉我：节点和策略组在客户端里叫什么、出问题时怎么切回原来的设置。
```

</details>

**怎么算过：**按 Agent 提示完成导入或系统授权后，在浏览器打开 [google.com](https://www.google.com/) 能正常访问。

<a id="ip-score"></a>

## 06 · 查询 IP 纯净度

不用连代理，买完 VPS 先查一次，接了住宅出口再查一次。打开 [Net.Coffee 的 IP 评分查询](https://ip.net.coffee/ip/)，输入 VPS 公网 IP（或住宅出口 IP）看两项：

- **评分低于 70 可以先换 IP**，或者按第 04 节接住宅出口。70 只是经验线，不是官方标准，各家检测站算法不同、分数不通用。
- **运营商类型**：VPS 显示 Hosting（机房）正常；住宅出口一般显示 ISP 或住宅（不等于真实家宽，见第 04 节）。

想交叉核对，把同一个 IP 放进 [ping0.cc](https://ping0.cc/) 和 [ipinfo.io](https://ipinfo.io/) 对照地区、运营商和 ASN。[IP 评分怎么看？](../faq.md#faq-ip-reputation)

<details>
<summary>没有明确证据评分够高就不容易封</summary>

没有找到 70 分和封号结果对应的依据。有人的家宽 IP 在各检测站都显示优质，账号还是被封了。原文没给具体分数，原因也没查清。

> 「这个号隔离安全措施都做齐了还是封了，不知道是不是设备被拉黑了，家宽 IP 各大网站检测都是非常优质。」
>
>
>
> — [xmglab](https://x.com/xmglab/status/2107648353127612484)（反例 · 2026-10-07）

</details>

<a id="related-faq-heading"></a>

## 相关常见问题

- <details>
  <summary>VPS、SSH 和本地 Agent 在这套配置中各做什么？</summary>

  VPS 是你自己管理的远程服务器，SSH 用来登录管理，本地 Agent 指跑在自己电脑上的编程助手，它能调本机 SSH 帮你检查和配置服务器。这套教程里，我们用 SSH 管理 VPS，用 Xray 提供代理服务，再由你选的兼容客户端连上去。注意 SSH 能登上去，不等于代理已经配好了。

  [去常见问题页看这一条](../faq.md#faq-vps-ssh)

  依据：编辑说明[OpenSSH：连接命令](https://man.openbsd.org/ssh) [Xray：VLESS 配置](https://xtls.github.io/config/inbounds/vless.html)

  </details>
- <details>
  <summary>一定要用住宅 IP 吗？机房 IP 行不行？</summary>

  不是非用住宅 IP 不可，目前说法不一：有人用机房 IP 被封过，换住宅后正常，也有人一直用机房线路，账号用了两年照样正常。光看 IP 类型决定不了账号会不会出事，先确认线路稳不稳、请求是否按预期走、账号满不满足服务条件。本站教程把 Net.Coffee 信任评分 70 当作考虑换 IP 或接住宅出口的经验线，但分数只作参考。手上已有能用的线路，先把出口、DNS、IPv6 和 UDP 查一遍，再决定要不要换。

  [去常见问题页看这一条](../faq.md#faq-residential-ip)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519) [blyen46：机房 IP 被封过，改用住宅](https://x.com/blyen46/status/2108394458429722722) [kevinma\_dev\_zh：机房线路、中文沟通，账号用了两年](https://x.com/kevinma_dev_zh/status/2104114796048347647)

  </details>
- <details>
  <summary>住宅、静态、独享 IP 是一回事吗？</summary>

  不是一回事，这是三个不同的维度。住宅、机房和移动网络指 IP 的网络归类，静态、动态指地址会不会变，独享、共享指最终那个公网 IP 是你一个人用还是多人共用。这三项可以任意组合，固定独享的地址也可能是机房的，住宅地址也可能多人共享。ISP、Hosting、VPN 只是数据库标签，不同数据库标出来可能不一样，标了 ISP 或“双 ISP”也不等于独享家宽。买之前分开问清楚：重连、续费和故障切换会不会换 IP，卖家说的独享到底是账号、端口还是最终的公网 IP。

  [去常见问题页看这一条](../faq.md#faq-ip-labels)

  依据：编辑说明[3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
- <details>
  <summary>链式代理的最终出口是哪一跳？住宅出口更安全吗？</summary>

  最终出口是住宅代理那一跳。设备先连 VPS，再由 VPS 连住宅代理，目标网站看到的是住宅代理的公网出口（它的接入主机地址不一定等于出口地址）。本站第二篇的做法是让 VPS 上全部出站经住宅代理出去，连不上直接失败，不回落到 VPS 直连；哪些流量进这个节点，由客户端规则决定。它能换掉出口，但也多了一层连接和维护环节，没有证据证明一定降低封号概率。

  [去常见问题页看这一条](../faq.md#faq-chain-proxy)

  依据：编辑说明[Mihomo：链式代理](https://wiki.metacubex.one/config/proxies/dialer-proxy/) [AYi：住宅代理与链式方案](https://x.com/AYi_AInotes/status/2106639522586829094)

  </details>
- <details>
  <summary>IP 纯净度、ASN 和信任评分应该怎么看？</summary>

  本站教程参考 Net.Coffee 的信任评分（0 到 100，越高越可信），低于 70 再考虑换 IP 或接住宅出口。70 只是经验线，不是官方标准，高于 70 也不保证不弹验证或不被封；同一 IP 在不同查询站的分数和分类可能不同，不能混着比。ASN 是管理一组路由的自治系统编号，用来查归属组织和网络类型。VPS 查出机房很正常，住宅出口标了 ISP 或住宅也不等于真实家宽，城市定位也代表不了完整路由，都要结合实际连通性和客户端日志一起看。

  [去常见问题页看这一条](../faq.md#faq-ip-reputation)

  依据：编辑说明[3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
