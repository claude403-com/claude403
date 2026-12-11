> 原文同步自 [claude403.com](https://claude403.com/guide/notice/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# 看懂封号提示

Claude 账号用不了时，先保存完整提示，分清是网络连接、登录验证、组织权限，还是账号停用的问题。这页按常见提示整理了排查方法和官方说明，涉及网络或客户端配置时，可以继续按[焚决](./README.md)逐项排查。

<a id="first-heading"></a>

## 先确认这几件事

1. **完整提示原文。**截图或复制全文，包括错误码和英文原句，不要只记一个词。
2. **出现在哪里。**claude.ai 网页、桌面或手机 App、Claude Code、API 控制台，还是登录页。
3. **有没有收到邮件通知。**保存邮件，记下收到的日期和时间。
4. **个人账号还是组织账号。**是你自己订阅的 Free、Pro、Max、Ultra，还是公司或团队（Team、Enterprise、API 组织）分配的账号。
5. **发生时间。**第一次看到提示的日期、时间和你所在的时区。

<a id="kinds-heading"></a>

## 常见提示分别可能是什么

下面每类都附了官方说明出处。同一个词出现在不同地方，意思可能不一样，要结合上面确认的信息一起看。

<a id="notice-403"></a>

<a id="notice-403-title"></a>

### 403 / Forbidden（拒绝访问）

**可能是什么**

这是通用的“拒绝访问”错误，本身不等于封号。按官方 Claude Code 常见问题的说法，登录后报 403，通常是管理员还没给工作区开通 Claude Code，或者公司网络代理在干扰。

**可以先做**

先看有没有同时收到通知邮件，再用网页登录 claude.ai，看有没有受限页面。个人账号如果网页正常、只有 Claude Code 报 403，先按分流篇[验收](./03-routing.md#check)里核对应用线路那一步查，常见情况是 Claude Code 的连接没走节点。公司或团队账号如果只有某个工具报 403，先找组织管理员确认工作区权限。

官方说明 [Claude Code 常见问题](https://support.claude.com/en/articles/14554922-claude-code-user-faq)

<a id="notice-suspended"></a>

<a id="notice-suspended-title"></a>

### Suspended / Banned（账号被暂停或封禁）

**可能是什么**

通常是登录后看到受限页面，或者收到通知邮件。官方申诉说明里列出的封号原因包括：反复违反使用政策、在不支持的地区创建账号、违反服务条款。

**可以先做**

先把提示和邮件保存好。登录被封账号之前，先按分流篇[验收](./03-routing.md#check)确认网络。如果觉得是误封，可以按官方说明登录被封账号提交申诉，具体步骤见[申诉与退款](./07-appeal.md)。

官方说明 [申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) [支持地区政策](https://www.anthropic.com/supported-countries)

<a id="notice-disabled"></a>

<a id="notice-disabled-title"></a>

### Disabled（账号已停用）

**可能是什么**

在官方申诉说明里，“停用”和暂停、终止一样，指的都是账号被封。但如果是 Claude Code 登录后报 400 错误、提示组织已停用，按官方常见问题的说法，是电脑上另外设的 API Key 环境变量覆盖了登录，和账号被封不是一回事。

**可以先做**

先看提示出在哪里。如果是网页或 App 出现受限页面，按账号被封处理。如果只在 Claude Code 里报错，先按官方常见问题检查登录方式，核对步骤见[Claude Code 的登录和配置](./06-tools-usage.md#config)。

官方说明 [申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals) [Claude Code 常见问题](https://support.claude.com/en/articles/14554922-claude-code-user-faq)

<a id="notice-on-hold"></a>

<a id="notice-on-hold-title"></a>

### On hold（组织被暂停）

**可能是什么**

你本人的账号正常，但所在的组织因为异常活动被暂停了。按官方说明，这种情况登录后会看到受限页面，里面列出每个被暂停的组织。

**可以先做**

按官方说明，可以对受影响的组织点 Request a review，请安全团队复查。

官方说明 [申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

<a id="notice-organization"></a>

<a id="notice-organization-title"></a>

### 组织受限（Team、Enterprise、API 组织）

**可能是什么**

用公司或团队分配的账号时，能用哪些功能归组织管理员管。管理员没开通某项功能，或者组织本身被暂停，都可能让你用不了。

**可以先做**

先问组织管理员。按官方支持说明，Team 计划和 API 控制台组织里的非管理员成员，需要由所有者或管理员代你联系人工支持。

官方说明 [获取支持](https://support.claude.com/en/articles/9015913-how-to-get-support) [Claude Code 常见问题](https://support.claude.com/en/articles/14554922-claude-code-user-faq)

<a id="notice-general"></a>

<a id="notice-general-title"></a>

### 一般访问错误（登录失败、页面报错、服务中断）

**可能是什么**

登录不上、页面报错、回复中断，不一定和账号状态有关，也可能是服务故障或网络问题。

**可以先做**

先去官方服务状态页看有没有正在处理的故障。如果登录不上，又要处理订阅、退款或数据，可以在帮助中心右下角的消息窗口选 I can’t login。

官方说明 [服务状态页](https://status.claude.com/) [获取支持](https://support.claude.com/en/articles/9015913-how-to-get-support)

<a id="cases-heading"></a>

## 去案例库看相似经历

案例库从公开帖子里整理作者本人的账号情况，可以按账号状态、登录方式、使用客户端、付费方式、申诉结果、退款结果、出口类型、系统时区筛选，每条都带原句和原帖链接。相似经历只用来对照，不能代替官方判定，也不说明你的原因和别人一样。

- [看被封的账号](https://claude403.com/cases/?status=%E8%A2%AB%E5%B0%81)
- [看被封后恢复的账号](https://claude403.com/cases/?status=%E8%A2%AB%E5%B0%81%E5%90%8E%E6%81%A2%E5%A4%8D)
- [看最近的账号事件时间线](../timeline.md)
- [下一步：申诉与退款](./07-appeal.md)

官方页面之后可能更新，以官方页面为准。
