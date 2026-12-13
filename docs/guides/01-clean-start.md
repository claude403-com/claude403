> 原文同步自 [claude403.com](https://claude403.com/guide/clean-start/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# 开始前：基础准备

配网络之前，把要用的工具准备好，再把这台电脑上旧的代理设置、Claude 数据和缓存清干净。

本篇速览

- **全新电脑、没装过 Claude 也没改坏过代理？** 直接跳过本篇，去 [02 · VPS 与节点配置](./02-network.md)。
- **旧设备重来或留过中转 / 代理设置？** 按下面挑对应的节清干净，具体检查和删除都交给 Agent，动手前会先备份。
- **清完先别登 Claude**，等第 3 篇网络验收过了再登。Anthropic 不公开风控规则，教程按官方红线、工程机制与社区踩坑经验整理，目标是减少暴露与误伤，不保证 100% 不封。

<a id="prerequisites"></a>

## 01 · 你需要准备什么

- **一个本地 coding agent**：下文拿 Codex 举例，其他 Agent 也一样。后面的配置和清理都交给它，你只管购买、登录和确认。
- **一种长期可控的付款方式**：美区 Apple ID（App Store）、Google Play，或账单地址真实的信用卡、借记卡。选法和注意事项见[支付与订阅](./05-account.md#payment-check)。

<details>
<summary>没有明确证据付款卡必须是出口所在国家发行的实体信用卡</summary>

官方的付款说明里，信用卡和借记卡都接受，要求账单地址和银行记录对得上，没有要求发卡国和代理出口是同一个国家。也有人用和出口不同国家的卡订阅成功了。不过作者在同一篇里只提了线路是自建的美国 VPS，没写付款那一刻走的是哪个出口。

> 「一张新加坡卡，成功通过了Claude订阅。」
>
>
>
> — [gengdaJ](https://x.com/gengdaJ/status/2108363527971041650)（反例 · 2026-10-09）

</details>

<a id="agent-network"></a>

## 02 · 配置时别让 Agent 自己断网 按需

如果主设备上的 Codex 自己也要靠代理上网，别让它直接改这台电脑的代理客户端、TUN 或 DNS。配置一改坏或者客户端一重启，它自己先断网，卡在半路没法接着修。

两种办法二选一：

- **换一个不用代理、能直连的本地 Agent** 来做网络配置（最省事）。
- **用第二台设备上的 Agent，走内网 SSH 连进主设备改**。两台设备在同一个局域网里最稳；跨网可以都装上 Tailscale 并登录同一账号（后面开 TUN 时会顺手把 Tailscale 设直连，但主设备断了外网时 Tailscale 也可能连不上）。

<details>
<summary>展开看：用第二台设备 SSH 接入主设备（4 条指令）</summary>

先趁主设备还有网，按顺序发下面 4 条指令（第 4 步的用户名和 IP 可在页面上方「我的配置」填一次自动替换）：

交给 Agent 步骤 1：在主设备上开启远程登录（SSH） 发给主设备上的 Agent

<details>
<summary>查看完整指令</summary>

```
在这台电脑上打开远程登录（SSH），只做下面这些，做完把结果报告给我：
1. 打开远程登录，只允许当前用户登录。
2. 告诉我这台电脑的局域网 IP、Tailscale IP（装了的话）和当前用户名。
3. 需要管理员密码的地方告诉我，由我自己输入。
4. 除了远程登录本身和防火墙里放行它的设置，其他设置都不要改。
```

</details>

交给 Agent 步骤 2：在第二台设备生成 SSH 密钥并打印公钥 发给第二台设备上的 Agent

<details>
<summary>查看完整指令</summary>

```
在这台电脑上生成一把 ed25519 SSH 密钥（已有就复用），把公钥那一行显示给我。私钥留在这台电脑上，不要显示。生成和查看用的命令按这台电脑的系统来。
```

</details>

交给 Agent 步骤 3：把公钥加进主设备的授权列表 发给主设备上的 Agent，紧接着附上上一步生成的公钥

<details>
<summary>查看完整指令</summary>

```
把我接着发给你的那一行公钥加进这台电脑当前用户的 SSH 授权列表，让另一台设备能用密钥登录：
1. 文件位置按这台电脑的系统决定（macOS 和 Linux 是 ~/.ssh/authorized_keys，Windows 按它的规则放）。
2. 先把要执行的命令给我看，等我确认后再执行。
3. 已有的内容保持不动，同一行不要重复添加；文件和目录的权限按 SSH 的要求设好。
4. 加完告诉我加进了哪个文件，以后怎么删掉这一行。
```

</details>

交给 Agent 步骤 4：从第二台设备免密 SSH 连进主设备 发给第二台设备上的 Agent

<details>
<summary>查看完整指令</summary>

```
通过 SSH 连到我的主设备（<用户名>@<主设备 IP>），用刚才生成的密钥登录，先确认不用输密码就能连上。后面的配置都在主设备上执行，不要改这台电脑的设置。改网络相关的配置前先备份，改完告诉我怎么恢复。
```

</details>

**配完收尾：**等[分流篇的验收](./03-routing.md#check)全部通过后，关掉主设备的远程登录，并删掉刚才加进去的那行公钥。

</details>

<a id="proxy-leftover"></a>

## 03 · 清理旧代理残留

**还没开 TUN、现在全靠系统代理或代理环境变量上网？先跳过这节。**等第二篇 [05 · 把节点导入本机客户端](./02-network.md#client) 开好 TUN 再回来清，免得把 Agent 自己弄断网。已经开了 TUN，或按第 02 节用第二台设备远程操作的，现在就能做。

把系统代理、shell 启动文件、npm、Git、Homebrew 和 Claude `settings.json` 里以前留下的代理或中转地址清干净，省得后面跟 TUN 叠在一起出怪问题。钥匙串和登录凭据留到下一节处理。

交给 Agent 检查并清理本机残留的代理与中转设置 含 8 项检查命令，改动前会先备份

<details>
<summary>查看完整指令</summary>

```
按下面的清单检查这台电脑上残留的代理设置，并逐项清理干净：
1. 清单是 macOS 的命令；Windows、Linux 按同样的检查项换成对应系统的命令和位置。
2. 先判断我现在靠什么上网：代理客户端的 TUN、系统代理，还是代理环境变量，把结果告诉我。
3. 跑一遍清单，把发现的每一项列给我：在哪个文件、指向什么地址、什么用途。
4. 要删的正是我现在上网用的那一项时，先停下问我，不要动它。
5. 清理前先备份要改的文件和配置；需要管理员密码的地方告诉我，由我自己输入。
6. 逐项清掉：关闭系统代理；shell 启动文件（包括 ~/.zprofile、~/.bash_profile）、npm、Git、Homebrew 只删代理那几行，其他设置不动；~/.claude/settings.json 和 ~/.claude/settings.local.json 里有代理或中转地址的（HTTP_PROXY、HTTPS_PROXY、ALL_PROXY、NO_PROXY，或 ANTHROPIC_BASE_URL 这类指向中转地址的项），备份后整个文件删掉，不要只删这几项；环境变量里的同类项一并清掉。这一步只管代理和转发，钥匙串和 shell 启动文件里的登录凭据都不要动。全程不要显示任何密码或令牌。
7. 清完新开一个终端，再跑一遍清单：第 1 项全部是 0，其余各项没有输出或者是 null，才算干净；没通过就继续处理，直到全部通过。
8. 最后告诉我改了哪些地方、备份放在哪、怎么恢复；删了 settings 文件的，列出原文件里还有哪些设置（只写键名，不显示值）。

检查清单如下：
# 1. 系统代理（应该全 0）
scutil --proxy | grep -E "HTTPEnable|HTTPSEnable|SOCKSEnable"
# 2. 当前 shell 环境变量
env | grep -iE "proxy"
# 3. shell 启动文件里有没有硬编码代理或中转地址
grep -iE "proxy|base_url" ~/.zshrc ~/.zprofile ~/.zshenv ~/.bashrc ~/.bash_profile ~/.profile 2>/dev/null
# 4. npm / yarn / pnpm 配置
npm config get proxy
npm config get https-proxy
cat ~/.npmrc 2>/dev/null | grep -i proxy
# 5. Git 配置
git config --global --get http.proxy
git config --global --get https.proxy
# 6. Claude Code 自己的 settings.json 和 settings.local.json 里的代理和转发地址
grep -iE "proxy|base_url" ~/.claude/settings.json ~/.claude/settings.local.json 2>/dev/null
# 7. 环境变量里指向中转地址的项（重点关注 ANTHROPIC_BASE_URL）
env | grep -iE "base_url"
# 8. Homebrew
brew config | grep -i proxy
```

</details>

**怎么算过：**Agent 新开一个终端重跑检查清单，系统代理全为 0，其余几项无输出或为 null。

如果 `~/.claude/settings.json` 或 `~/.claude/settings.local.json` 被整个删掉了，里面你自己需要的权限、hooks、模型等设置，等[分流篇验收](./03-routing.md#check)通过后照备份手动加回。env 里的代理、中转地址、登录凭据和 `apiKeyHelper` 不要加回。

<a id="claude-data"></a>

## 04 · 清理 Claude 本地数据

**不要用 Claude Code 自身来执行本节的清理任务。**请换 Codex 或其他本地 Agent 执行，或按清单手动清理，以免边运行边删自身状态文件导致清理不全或写回旧标识。

换号重开或想从干净状态开始时，推荐把 Claude 桌面端、Claude Code 和浏览器留在本机的数据清一遍，防止旧登录凭据、旧设备标识和 Stripe 缓存与新号串用。清理只改本机，删不掉服务端记录。

- **会清掉**：登录凭据（含 macOS 钥匙串、Windows 凭据管理器、`~/.config/claude-code` 以及环境变量里残留的 `ANTHROPIC_*` / `CLAUDE_*`）、设备标识、缓存、日志、旧备份，以及浏览器里的 Claude 与 `stripe.com` 站点数据（清理 Stripe Link 缓存，如其他网站依赖 Stripe Link 可按需跳过）。
- **不会丢**：会话历史默认保留由你决定；skills、插件和 `CLAUDE.md` 不动；`~/.claude.json` 备份后删除，之后只把 `mcpServers` 加回。
- **换机迁移别整包复制**：换新电脑或迁移备份时，不要把旧机的 `~/.claude.json`（含 `machineID`、`userID` 与已登录账号记录）或桌面端应用数据目录整包复制过去，避免带入旧设备标识和旧号信息。

交给 Agent 列出并清理 Claude 本地数据 用 Codex 或其他本地 Agent 执行，先只读列出并备份，等你确认再删

<details>
<summary>查看完整指令</summary>

```
注意：不要用 Claude Code 自身来执行本节的清理任务，请改用 Codex 或其他本地 Agent，或手动执行。

按下面的清单清理这台电脑上 Claude 的本地数据，先只读列出，不要删：
1. 清单按 macOS 写；Windows、Linux 换成对应的位置，清单里已经给了主要的对应路径。
2. 动手前完全退出 Claude 桌面端（包括它的辅助进程）和所有 Claude Code 进程，确认没有残留进程再继续；不要关终端和其他应用。
3. 结果按清单的类别分组，每条写路径、大小和用途，不存在的注明没有；输出里不要显示令牌、密码或密钥的内容。
4. 删除前把要删的内容备份到一个带时间戳的目录。“会话历史”默认保留，列出来由我选；“保留不动”一类不要删；其他类别等我确认后再删。
5. ~/.claude.json 备份后整个删掉，Claude Code 下次启动会重新生成；删之前从备份里认出 mcpServers（我的用户级 MCP 配置）。~/.claude/settings.json、~/.claude/settings.local.json 里有清单列出的登录凭据的，也备份后整个删掉。shell 启动文件只删清单里列出的凭据那几行，其他设置不动。
6. 钥匙串只显示服务名和账户名，不显示密码；凭据类的项只写键名，不显示值。
7. 删完再按清单列一遍，确认要删的都没了、要保留的都还在。
8. 最后告诉我删了什么、备份在哪、怎么恢复；备份的 ~/.claude.json 里有哪些 MCP 服务器（只写名字），新账号登录后怎么只把 mcpServers 加回新生成的 ~/.claude.json（其他键都不要恢复）；删了 settings 文件的，列出原文件里还有哪些设置（只写键名，不显示值）。

清单如下：
# 1. 登录凭据与账号标识
钥匙串（macOS）：服务名为 Claude Code-credentials、以 Claude Code-credentials- 开头、Claude Safe Storage（桌面端用来加密本地登录数据的密钥）的条目
钥匙串检查命令（只显示服务名和账户名，不显示密码）：
security find-generic-password -s "Claude Code-credentials" 2>/dev/null | grep -E '"svce"|"acct"'
security dump-keychain 2>/dev/null | grep -iE '"svce".*(claude|anthropic)'
Windows 凭据管理器（Credential Manager）：所有名称或目标含 claude、anthropic 的凭据条目（可用 cmdkey /list 列出）
~/.claude/.credentials.json（Linux、Windows 上 Claude Code 的登录凭据）
~/.config/claude-code（部分版本或系统上的 Claude Code 配置目录）
~/.claude/settings.json、~/.claude/settings.local.json：env 里有 CLAUDE_CODE_OAUTH_TOKEN、ANTHROPIC_API_KEY、ANTHROPIC_AUTH_TOKEN 这类登录凭据，或者设了 apiKeyHelper 的，备份后整个文件删掉
shell 启动文件（~/.zshrc、~/.zprofile、~/.zshenv、~/.bashrc、~/.bash_profile、~/.profile）和当前环境变量里所有 ANTHROPIC_* 与 CLAUDE_* 残留项（重点核对 CLAUDE_CODE_OAUTH_TOKEN、ANTHROPIC_API_KEY、ANTHROPIC_AUTH_TOKEN、ANTHROPIC_BASE_URL 等，只列键名不显示值）
~/.claude/.user-id、~/.claude/.machine-id
~/.claude.json（在 ~/.claude 文件夹外面，存着账号信息、用户级 MCP 配置和各项目设置）：备份后整个删掉，Claude Code 下次启动会重新生成
# 2. 桌面端设备标识
~/Library/Application Support/Claude/ant-did、ant-device-registry.json
Windows：%APPDATA%\Claude 等目录下的同名文件，另有 .machine-id、machine-id
# 3. 桌面端登录与网页存储
~/Library/Application Support/Claude（以及 Claude-3p、com.anthropic.claudefordesktop）下的 Cookies、Local Storage、Session Storage、IndexedDB、Service Worker、Network、WebStorage、Sessions、Storage、blob_storage、Network Persistent State、TransportSecurity、Trust Tokens、SharedStorage、DIPS 等站点和会话数据
~/Library/HTTPStorages/com.anthropic.claudefordesktop
~/Library/WebKit/com.anthropic.claudefordesktop
~/Library/Preferences/com.anthropic.claudefordesktop.plist
~/Library/Preferences/ByHost/com.anthropic.claudefordesktop*.plist
~/Library/Saved Application State/com.anthropic.claudefordesktop.savedState
Windows：%APPDATA%\Claude、%LOCALAPPDATA%\Claude（及 Claude-3p）下的同类数据；微软商店版在 %LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude 和 ...\LocalCache\Local\Claude 下
# 4. 旧备份（里面可能还留着旧账号和登录信息）
~/.claude/backups
~/.claude.json.backup、~/.claude.json.backup.*
# 5. 缓存、遥测和日志
~/.claude 下的 statsig、telemetry、stats-cache.json、usage-data、usage.jsonl、cache、paste-cache、todos、ide、daemon*、downloads、.last-update-result.json
~/Library/Caches/claude-cli-nodejs、~/Library/Caches/com.anthropic.claudefordesktop*
~/Library/Logs/Claude、~/Library/Logs/DiagnosticReports/Claude*、~/Library/Application Support/CrashReporter/Claude*
桌面端目录里的 Cache、Code Cache、GPUCache、logs、Crashpad
Linux：~/.cache/claude-cli-nodejs，~/.config/Claude 下的 Cache、Code Cache、GPUCache、logs
Windows：%LOCALAPPDATA%\claude-cli-nodejs、%LOCALAPPDATA%\Claude\logs
# 6. 会话历史（默认保留，由我选；删了就没法在本机找回这些对话）
~/.claude 下的 projects、sessions、history.jsonl、file-history、plans、image-cache、uploads、session-env、tasks、shell-snapshots、debug、feedback-bundles、jobs
桌面端目录里的 local_sessions、claude-code-sessions、local-agent-mode-sessions
# 7. 保留不动
skills、plugins、hooks 目录、commands、CLAUDE.md，以及项目目录里的文件
用户级 MCP 配置在 ~/.claude.json 里，随它一起删掉，新账号登录后只从备份加回 mcpServers
```

</details>

交给 Agent 清理所有浏览器里的 Claude 与 Stripe 站点数据 不碰其他网站的登录状态；新建浏览器资料时不要重登旧号关联的 Google 账号

<details>
<summary>查看完整指令</summary>

```
清掉这台电脑上所有浏览器里 Claude 与 Stripe 相关的站点数据：
1. 网站范围：claude.ai、claude.com、anthropic.com、stripe.com 及它们的子域名；数据包括 Cookie、Local Storage、IndexedDB、缓存和 Service Worker。清理 stripe.com 可一并清掉 Stripe Link 缓存，但如果我平时在其他网站依赖 Stripe Link 自动填卡，动手前先问我是否跳过 stripe.com。
2. 先列出我装了哪些浏览器，以及每个浏览器有几个个人资料，每个资料都要清。
3. 动手前让我先关掉对应的浏览器。能用命令安全清理的直接清；需要额外权限或只能在设置里删的（例如 Safari），告诉我在浏览器设置里怎么手动删。
4. 只清这几个网站的数据，不要动其他网站的登录。
5. 清完用命令或浏览器设置里的站点数据列表确认这几个网站的数据已经删掉；不要打开 claude.ai 或其他 Claude 网站，网络还没配好。
```

</details>

**怎么算过：**Agent 复查清单确认要删的已清空、要留的都在。删完先别急着登录，等[分流篇验收](./03-routing.md#check)通过再登；如果同时新建浏览器资料，**不要重登被封账号关联的旧 Google 账号**。新号第一次登录后，只从备份把 `mcpServers` 加回新生成的 `~/.claude.json`，账号信息、项目设置和首次向导都别恢复，再检查一下 MCP 和 skills 能否正常用。被删掉的 settings 文件按[第 03 节](#proxy-leftover)方式加回。

<a id="dns-cache"></a>

## 05 · 清除 DNS 缓存

清掉系统和浏览器缓存的旧地址，防止换完线路后程序继续连以前缓存下来的本地或污染 IP。后面[导入节点](./02-network.md#client)和[改完 Fake IP](./03-routing.md#transport) 后，需要再清一次。

交给 Agent 清除系统和浏览器的 DNS 缓存

<details>
<summary>查看完整指令</summary>

```
清除这台电脑的系统 DNS 缓存，以及我常用浏览器的 DNS 缓存（Chrome 系浏览器可在 chrome://net-internals/#dns 清除主机缓存）。用什么命令按我的系统决定；需要管理员密码的地方告诉我，由我自己输入。
```

</details>

**怎么算过：**命令执行完，重新打开浏览器即可。

<a id="local-data"></a>

## 06 · 残留扫描兜底 可选

前面已经按已知路径清过一遍。想再彻底兜个底，可以让 Agent 按关键词把整台电脑扫一遍，找出漏网之鱼。先只列清单，删哪些由你挑，项目里的工作资料默认保留，别见带 Claude 的目录就整删。

交给 Agent 全盘扫描 Claude / Anthropic 残留 先列出清单，确认后再备份删除

<details>
<summary>查看完整指令</summary>

```
在这台电脑上做一次 Claude 残留的全盘扫描，先只列出，不要删：
1. 关键词：claude、anthropic（不区分大小写），以及 clau.de。
2. 范围是整台电脑，不只常见目录。下面是 macOS 的位置，Windows、Linux 按同样的类别换成对应系统的位置：用户目录和其中的隐藏目录；~/Library 下的 Application Support、Caches、Preferences、Containers、Group Containers、Saved Application State、LaunchAgents、HTTPStorages、WebKit；/Library、/private/var/folders、/tmp；系统偏好设置（defaults domains）、登录项、钥匙串条目；所有已安装浏览器的配置目录。需要管理员权限的目录告诉我，由我自己输入密码。
3. 文件名、目录名都要查；配置文件、plist，以及浏览器的 Local Storage、IndexedDB 这类数据，按内容也查一遍。
4. 结果按应用本体、缓存、会话和登录凭据、配置、浏览器站点数据、我的项目资料分组，每条写路径和用途；输出里不要出现令牌、密码或密钥内容。
5. 我项目里的 CLAUDE.md、.claude 目录、skills 这类工作资料单独列出，默认保留。
6. 等我确认删哪些再动手：删除前先备份到一个带时间戳的目录；删完再全盘扫一遍，除了我说要保留的，结果应该为空。
```

</details>

**怎么算过：**确认清理后复扫一遍，除你保留的资料外结果为空。等[分流篇验收](./03-routing.md#check)通过后再登录；如果重新删过 `~/.claude.json`，照[第 04 节](#claude-data)只恢复 `mcpServers`。

封过号的电脑不必重装系统或换硬件，按本篇清理干净即可（反例见下方证据框）。删本地数据解除不了已有账号限制，收到停用通知先保存截图，直接看[申诉与退款指引](./07-appeal.md)。

<details>
<summary>没有明确证据封过号的电脑要换掉</summary>

有人觉得封过很多次号的设备可能已经被标记了，但没有给出依据。也有人在封过号的电脑上清掉本地记录，接着照常在用。

> 「我两台封过号的 MacBook，清完都在正常用。」
>
>
>
> — [suyuan1711](https://x.com/suyuan1711/status/2102744129235193975)（反例 · 2026-09-23）

</details>

<a id="related-faq-heading"></a>

## 相关常见问题

- <details>
  <summary>登录过受限账号的设备，是否必须重装或清空？</summary>

  不用重装，按第一篇的做法清理就行。先清掉旧代理设置和钥匙串里的 Claude 凭据，再让 Codex 按 claude、anthropic 关键词把整台电脑扫一遍，顺手清掉各浏览器里 Claude 相关网站的 Cookie 和站点数据。电脑上 Claude Code 的设备标识存在 ~/.claude.json（含 machineID、userID 与已登录账号记录），桌面端的在应用数据目录（userData）里，都不绑硬件，清掉会重新生成；不清直接换号，或换机迁移时把这两处整包复制过去，服务端看到的就是同一台设备。手机端要区分平台：Anthropic Trust Center 子处理商列表包含 Sift，其开源 Android SDK（SiftScience/sift-android）会读取 SIM 卡国家码（getSimCountryIso）和按应用签名派生的 ANDROID\_ID，所以安卓端清数据或重装同签名应用换不掉设备标识；iOS 16+ 隐私限制不同，不暴露永久硬件 ID 且已收紧运营商国家接口，不要将两者混为一谈。项目里的 CLAUDE.md、.claude 目录这类工作资料默认留着，删东西前先备份。删本地文件不会解除服务器限制，也没有明确证据表明能降低封号风险，主要是防止旧登录信息和新账号串用。

  [去常见问题页看这一条](../faq.md#faq-old-device)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519) [gkxspace：钥匙串与应用支持目录里的残留](https://x.com/gkxspace/status/2101993381303820704) [AYi：三处常漏的本机残留](https://x.com/AYi_AInotes/status/2106639522586829094)

  </details>
- <details>
  <summary>多设备、虚拟机、云电脑和远程使用，要检查哪些区别？</summary>

  关键是分清程序到底跑在哪台机器上，查出口也要在真正发起请求的那台设备上查。远程操作本地电脑，和直接把程序跑在云主机上并不一样。每一台用到的设备，都要分别核对程序运行位置、实际登录的账号、代理路径和凭据放在哪。更新、重装或迁移之后，记得重新查一遍会话和分流，不用的设备直接撤掉访问权限。

  [去常见问题页看这一条](../faq.md#faq-multiple-devices)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) [Claude Code 网络配置](https://code.claude.com/docs/en/network-config)

  </details>

[步骤有误或过期？去 GitHub 公开仓反馈](https://github.com/claude403-com/claude403/issues/new/choose)
