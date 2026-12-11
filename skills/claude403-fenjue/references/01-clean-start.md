# 第 1 步：开始前，基础准备

目标：安排好配置时怎么不让自己断网，再把这台电脑上的旧代理设置、旧 Claude 数据和 DNS 缓存清掉。

教程：https://claude403.com/guide/clean-start/

## 读者自己做的

- 准备一种以后付款用的方式，现在不用付。怎么选见 https://claude403.com/guide/account/#payment-check。
- 选第二台设备的：两台在同一个局域网，或者都装好 Tailscale、登录同一个账号。Tailscale 的登录由读者自己完成。
- 需要管理员密码的地方，由读者自己输入。

## 1. 配置时别让自己断网

先问读者用哪种方式（https://claude403.com/guide/clean-start/#agent-network）：

- 第二台设备上的 Codex 通过 SSH 连进主设备操作；
- 一个不走代理也能联网的 agent，这种直接跳到第 2 节。

用第二台设备的，下面四段要在不同设备上执行。跑在你所在的设备上的，你直接执行；在另一台上的，把换好占位的整段提示词给读者，让读者发给那台设备上的 Codex，把结果贴回来。主设备的网络还正常时就做。

主设备执行，打开远程登录：

```text
在这台电脑上打开远程登录（SSH），只做下面这些，做完把结果报告给我：
1. 打开远程登录，只允许当前用户登录。
2. 告诉我这台电脑的局域网 IP、Tailscale IP（装了的话）和当前用户名。
3. 需要管理员密码的地方告诉我，由我自己输入。
4. 除了远程登录本身和防火墙里放行它的设置，其他设置都不要改。
```

第二台设备执行，生成密钥：

```text
在这台电脑上生成一把 ed25519 SSH 密钥（已有就复用），把公钥那一行显示给我。私钥留在这台电脑上，不要显示。生成和查看用的命令按这台电脑的系统来。
```

主设备执行，紧接着把那行公钥发过去：

```text
把我接着发给你的那一行公钥加进这台电脑当前用户的 SSH 授权列表，让另一台设备能用密钥登录：
1. 文件位置按这台电脑的系统决定（macOS 和 Linux 是 ~/.ssh/authorized_keys，Windows 按它的规则放）。
2. 先把要执行的命令给我看，等我确认后再执行。
3. 已有的内容保持不动，同一行不要重复添加；文件和目录的权限按 SSH 的要求设好。
4. 加完告诉我加进了哪个文件，以后怎么删掉这一行。
```

第二台设备执行，`<用户名>`、`<主设备 IP>` 用主设备报告的值：

```text
通过 SSH 连到我的主设备（<用户名>@<主设备 IP>），用刚才生成的密钥登录，先确认不用输密码就能连上。后面的配置都在主设备上执行，不要改这台电脑的设置。改网络相关的配置前先备份，改完告诉我怎么恢复。
```

之后的配置都由第二台设备上的 Codex 经 SSH 在主设备上做，后面各步说的“本机”“这台电脑”都指主设备。本 skill 现在跑在主设备上的，请读者在第二台设备上也装好本 skill，从这一节的最后一段接着做。

验收：第二台设备不输密码就能 SSH 进主设备。

## 2. 清理旧代理残留

先判断读者现在靠什么上网。还靠系统代理或代理环境变量上网（代理客户端没开 TUN）、又没有用第二台设备的，先跳过这一节，等第 2 步把节点导入客户端、开好 TUN 后再回来做。不然要清的正是你自己上网用的那一项。

```text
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

验收：新开终端重跑清单，全部通过。

被整个删掉的 `~/.claude/settings.json`、`~/.claude/settings.local.json`，告诉读者：里面权限、hooks、模型这类自己要的设置，等第 5 步验收通过后照备份手动加回；env 里的代理、中转地址、登录凭据和 apiKeyHelper 不加回。

## 3. 清理 Claude 本地数据（换号重开推荐照做）

先问读者要不要从干净状态重新开始，要的才做。**不要用 Claude Code 自身来执行本节清理任务**（请改用 Codex 或其他本地 Agent，或手动执行）。清理可防止旧登录凭据、旧设备标识、`~/.config/claude-code`、`ANTHROPIC_*` / `CLAUDE_*` 环境变量、Windows 凭据管理器条目及 Stripe Link 缓存与新号串用；删除只改本机，删不掉服务器上的账号记录。

```text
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

读者想让浏览器也回到没登录的状态（含 `stripe.com` 与 Stripe Link 缓存），再做这段；如果同时新建浏览器资料，提醒读者不要重登被封账号关联的旧 Google 账号：

```text
清掉这台电脑上所有浏览器里 Claude 与 Stripe 相关的站点数据：
1. 网站范围：claude.ai、claude.com、anthropic.com、stripe.com 及它们的子域名；数据包括 Cookie、Local Storage、IndexedDB、缓存和 Service Worker。清理 stripe.com 可一并清掉 Stripe Link 缓存，但如果我平时在其他网站依赖 Stripe Link 自动填卡，动手前先问我是否跳过 stripe.com。
2. 先列出我装了哪些浏览器，以及每个浏览器有几个个人资料，每个资料都要清。
3. 动手前让我先关掉对应的浏览器。能用命令安全清理的直接清；需要额外权限或只能在设置里删的（例如 Safari），告诉我在浏览器设置里怎么手动删。
4. 只清这几个网站的数据，不要动其他网站的登录。
5. 清完用命令或浏览器设置里的站点数据列表确认这几个网站的数据已经删掉；不要打开 claude.ai 或其他 Claude 网站，网络还没配好。
```

验收：按清单再列一遍，要删的都没了，要保留的都还在。

删完以后，网页、桌面端和 Claude Code 都要重新登录。告诉读者先别登录，等第 5 步验收通过再登。新账号第一次登录后，只把备份里的 `mcpServers` 加回新生成的 `~/.claude.json`，其他键都不恢复。教程：https://claude403.com/guide/clean-start/#claude-data

## 4. 清除 DNS 缓存

```text
清除这台电脑的系统 DNS 缓存，以及我常用浏览器的 DNS 缓存（Chrome 系浏览器可在 chrome://net-internals/#dns 清除主机缓存）。用什么命令按我的系统决定；需要管理员密码的地方告诉我，由我自己输入。
```

清完让读者重新打开浏览器。第 2 步导入节点、第 3 步改完 DNS 设置后，还要再清一次。

## 5. 残留扫描兜底（可选）

读者在第 3 节选了从干净状态开始的，再做全盘扫描。删哪些由读者定，项目里的工作资料默认保留。

```text
在这台电脑上做一次 Claude 残留的全盘扫描，先只列出，不要删：
1. 关键词：claude、anthropic（不区分大小写），以及 clau.de。
2. 范围是整台电脑，不只常见目录。下面是 macOS 的位置，Windows、Linux 按同样的类别换成对应系统的位置：用户目录和其中的隐藏目录；~/Library 下的 Application Support、Caches、Preferences、Containers、Group Containers、Saved Application State、LaunchAgents、HTTPStorages、WebKit；/Library、/private/var/folders、/tmp；系统偏好设置（defaults domains）、登录项、钥匙串条目；所有已安装浏览器的配置目录。需要管理员权限的目录告诉我，由我自己输入密码。
3. 文件名、目录名都要查；配置文件、plist，以及浏览器的 Local Storage、IndexedDB 这类数据，按内容也查一遍。
4. 结果按应用本体、缓存、会话和登录凭据、配置、浏览器站点数据、我的项目资料分组，每条写路径和用途；输出里不要出现令牌、密码或密钥内容。
5. 我项目里的 CLAUDE.md、.claude 目录、skills 这类工作资料单独列出，默认保留。
6. 等我确认删哪些再动手：删除前先备份到一个带时间戳的目录；删完再全盘扫一遍，除了我说要保留的，结果应该为空。
```

验收：删完再扫一遍，除了读者说要保留的，结果为空。

扫完删掉的东西可能导致要重新登录，同样等第 5 步验收通过再登。`~/.claude.json` 只加回 `mcpServers`，不要整个恢复。教程：https://claude403.com/guide/clean-start/#local-data

## 不过怎么办

SSH 连不上、清单重跑不通过、删除后有东西找不回，先停下，把情况告诉读者，按备份恢复。对照教程对应小节：https://claude403.com/guide/clean-start/#agent-network、https://claude403.com/guide/clean-start/#proxy-leftover、https://claude403.com/guide/clean-start/#claude-data。
