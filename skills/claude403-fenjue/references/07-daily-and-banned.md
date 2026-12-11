# 第 7 步：日常使用与被封之后

这一步按需查，平时不主动跑。读者登录 Claude Code 后要核对配置、想关可选上报、遇到报错，或者账号被停用时，读对应的一节。

教程：https://claude403.com/guide/tools-usage/、https://claude403.com/guide/appeal/

## 核对 Claude Code 的登录和配置

读者装好 Claude Code、登录之后做一次。Claude Code 提示组织被停用（organization disabled）时，也先做这一次：环境里的 API Key 会覆盖订阅登录，看起来像账号出了问题。

提醒读者：用官方安装脚本装，不用 npm；登录方式选 claude.ai 订阅账号，不选 API Key；授权页在注册用的浏览器资料里打开。https://claude403.com/guide/tools-usage/#config

```text
帮我核对 Claude Code 的登录和配置。先只读检查，把结果报告给我，等我确认再改：
1. Claude Code 的版本和安装方式，是不是用官方安装脚本装的。不是的话，告诉我怎么换成官方版本。
2. 运行 claude auth status（当前版本的命令不同，就用对应的命令）：登录方式应是 claude.ai 账号的订阅登录，不是 Console 的 API Key；告诉我订阅类型。
3. 查有没有 ANTHROPIC_BASE_URL、ANTHROPIC_API_KEY、ANTHROPIC_AUTH_TOKEN、模型映射这类会改变请求去向或认证方式的设置，以及残留的 NODE_TLS_REJECT_UNAUTHORIZED（容易引发 TLS 报错或 ECONNRESET）。范围：当前环境变量、shell 启动文件、~/.claude/settings.json，以及我各个项目里的 .claude/settings.json 和 .claude/settings.local.json（项目放在哪不确定就先问我）。再看有没有装切换 Claude Code 后端的工具，装了的话是不是切在官方。
4. 确认也没有 HTTPS_PROXY、HTTP_PROXY、ALL_PROXY：网络已经由代理客户端的 TUN 接管，不需要这些变量。例外：我按分流篇「代理断开时不让 Claude 直连」那一节，有意只给 Claude Code 设了指向本机代理端口的变量，这种保留，在报告里注明在哪设的、指向哪个端口。同时核对代理客户端的直连/Bypass 白名单已放行 localhost、127.0.0.1 和 ::1，防止浏览器 OAuth 登录回调被代理劫持导致终端一直卡住。
5. 输出里的密钥和令牌一律打码，只显示前后几位。
6. 有问题的逐项列出来，等我确认。改之前先备份，改完新开一个终端再查一遍，应该全部干净。
```

验收：改完新开终端再查一遍，全部干净。

## 关掉可选上报

```text
帮我关掉 Claude Code 的可选上报：
1. 把 DISABLE_TELEMETRY、DISABLE_ERROR_REPORTING、CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC 三项合并进 ~/.claude/settings.json 的 env，值都是 "1"。
2. 文件不存在就新建；已有内容全部保留，不要覆盖其他设置。
3. 改之前先备份，写完读回一遍，确认文件格式正确、三项都在。
4. 下次启动 Claude Code 才生效，不要重启我正在运行的会话。
```

执行前告诉读者两个副作用：`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 会一起关掉自动更新，之后要定期手动更新（例如 `claude update`），不想关自动更新的只设前两项；关掉遥测或非必要流量会一起关掉功能开关，Remote Control 可能用不了。由读者决定设哪几项。https://claude403.com/guide/tools-usage/#telemetry-settings

验收：`~/.claude/settings.json` 格式正确，读者选的几项都在 env 里，原有设置都在。

## 日常提醒

只用官方客户端（网页、官方桌面端和手机 App、官方安装脚本装的 Claude Code），不把订阅的登录授权、Cookie 接进第三方工具，第三方工具用 Console 的 API Key。目前个人套餐分为 Pro、Max（原 Max 5x）与 Ultra（原 Max 20x，已验证 Ultra 账号取消 5 小时限额仅按周总量控制）。额度留点余量，遇到 429 或限额提示别反复重试、等重置时间；领取官方赠送额度/免费重置或绑定 GitHub 等第三方账号前先确认在已验收同一桌面环境。省额度 5 条建议与 `CLAUDE.md` 克制写法见 https://claude403.com/guide/tools-usage/#usage。https://claude403.com/guide/tools-usage/#official-client

## 报错先分清

先让读者保存完整提示，分清是哪一种（https://claude403.com/guide/tools-usage/#errors）：

- 五小时或每周限额提示：额度用完，不是封号，等重置。
- 服务繁忙、系统错误：平台故障，看官方状态页，稍后再试。
- Claude Code 连不上、超时、报 `ECONNRESET` / TLS 错误，或者只有 Claude Code 报 403：回到第 5 步验收，并按上面配置核对排查是否残留 `NODE_TLS_REJECT_UNAUTHORIZED`；不过就按第 5 步排查处理。
- Claude Code 浏览器 OAuth 登录授权后终端一直卡住：检查代理客户端直连/Bypass 白名单是否放行 `localhost`、`127.0.0.1`、`::1`。
- 提示组织被停用：先做上面的配置核对。
- 模型拒答或内容警告：单次请求触及安全护栏，不等于停用，不要换着说法反复试探（逆向/渗透测试、批量蒸馏、生化高敏易触发拦截或封禁；合规防御安全或生命科学专业研究者可经 `https://portal.anthropic.com/` 申请官方验证通道）。
- 收到停用邮件、网页提示账号停用：按下面“被封之后”处理。看不懂提示的，先看 https://claude403.com/guide/notice/。

## 被封之后

申诉、导出数据、取消续费、退款是四件分开的事，办完一件不代表其他几件也办完了。这四件都由读者自己在网页上办，你只提醒顺序、帮读者理清事实、写申诉草稿。

1. 先按第 5 步验收一遍网络，不过的修好再让读者登录。网络一次修到位，不要来回切，也不要换设备、反复登录。
2. 让读者保存封号邮件、受限页面、订阅状态、付款记录和订单号的截图，记下第一次看到提示的日期、时间和时区。
3. 读者登录 claude.ai，在受限页面先导出数据，收到下载邮件就下载，检查完整。拿到资料前不要删除账号。https://claude403.com/guide/appeal/#appeal-export
4. 读者打开 claude.ai/restricted 提交申诉。同一件事只提交一次。https://claude403.com/guide/appeal/#appeal-entry
5. 读者到当初订阅的平台取消续费，下次扣费前至少 24 小时取消。被封、删 App、申请退款都不等于取消订阅。https://claude403.com/guide/appeal/#appeal-cancel
6. 按付款渠道申请退款，不要先拒付；提醒 App Store 退款获批后美区 PayPal 原路退回、礼品卡退回 Apple ID 余额。https://claude403.com/guide/appeal/#appeal-refund

读者想自己填申诉，把这份模板给他，方括号换成自己的情况，不符合的句子删掉：

```text
# What do you use your account for?
I use Claude mainly for [software development / writing / study]. I work on my own computer through [claude.ai / the desktop app / Claude Code], about [how often, e.g. most weekdays]. I am the only person who uses this account. I am on the [Pro / Max / Ultra] plan, paid through [payment channel, e.g. the website / App Store / Google Play].

# Anything else we should know?
My account [account email] was suspended on [date, time, time zone]. The message I saw was: "[exact text of the notice]". Just before that, I was [what you were doing].
I don't know which activity led to the suspension. I have not shared this account, resold access to it, or used it for anything the Usage Policy prohibits.
Please have a person review my account activity from that day. If a specific action or a specific policy caused this, please tell me which one so I can correct it. If you need to verify my identity, I can complete that through your official process.
Thanks for taking the time to look into this.
```

读者想让你帮忙写的，先请读者讲清自己的情况，再执行下面这段：

```text
帮我写 Claude 账号申诉表单里两个问题的英文回答，按最后附的模板来：
1. 只用我给的事实，不要替我编造，也不要补充我没说过的内容。
2. 模板里方括号的地方换成我的情况；缺的信息先问我，不要猜。和我情况不符的句子直接删掉。
3. 写完两段英文，再给我逐句的中文对照。
我的情况写在模板后面。

模板如下：
# What do you use your account for?
I use Claude mainly for [software development / writing / study]. I work on my own computer through [claude.ai / the desktop app / Claude Code], about [how often, e.g. most weekdays]. I am the only person who uses this account. I am on the [Pro / Max / Ultra] plan, paid through [payment channel, e.g. the website / App Store / Google Play].

# Anything else we should know?
My account [account email] was suspended on [date, time, time zone]. The message I saw was: "[exact text of the notice]". Just before that, I was [what you were doing].
I don't know which activity led to the suspension. I have not shared this account, resold access to it, or used it for anything the Usage Policy prohibits.
Please have a person review my account activity from that day. If a specific action or a specific policy caused this, please tell me which one so I can correct it. If you need to verify my identity, I can complete that through your official process.
Thanks for taking the time to look into this.
```

申诉成功率不高，把申诉当作补救，不要当作必然能回来。要重新开始的，从第 1 步清本机残留开始重新走一遍（不要用 Claude Code 清理自己，顺带清 `stripe.com` 站点数据，新建浏览器资料不重登旧 Google 账号，出过封号的机房 VPS IP 不原样复用）。完整隔离清单见 https://claude403.com/guide/appeal/#appeal-after。
