> 原文同步自 [claude403.com](https://claude403.com/guide/appeal/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# 被封之后：申诉与退款

被封后先确认网络、留好证据，再分头去办导出数据、申诉、取消续费和退款，这几件事各办各的，互不影响。

本篇速览

- **先别乱切节点、别急着开新号**，先确认不是限额或普通验证。
- **按顺序办完 4 件事**（每件互相独立，做完一件不会自动替你办其他件）：[01 验网留证](#banned) → [02 导出数据](#appeal-export) → [03 提交申诉](#appeal-entry) → [05 取消续费](#appeal-cancel) & [06 按渠道退款](#appeal-refund)。
- **打算重开新号**：先看 [07 · 之后](#appeal-after)，避开被封账号用过的资料和环境。
- **边界说明**：Anthropic 不公开复核细则，申诉推翻率不高、商店退款由平台审定，本篇按官方流程与社区实操整理，帮你把能办的事按顺序办稳。

<a id="banned"></a>

## 01 · 先别乱动

1. **登录前先验网（推荐照做）**：回[分流验收](./03-routing.md#check)测一遍，没过先按[排查](./03-routing.md#troubleshoot)修好。导出和申诉都要登录被封号，先排除网络变量。
2. **截全图留证**：把封号邮件、受限页面、订阅状态、付款记录和订单号全截下来，记下首次看到提示的日期、时间和时区。
3. **一次修稳、别反复折腾**：网络一次修到位，别来回切节点或换设备猛登，否则越折腾越难还原经过；所有事办完前先别急着开新号。

### 先分清状态再下手

看不懂英文通知先对照[看懂封号提示](./notice.md)：

| 看到什么 | 是什么 | 怎么办 |
| --- | --- | --- |
| On hold / 所在组织被暂停 | 暂停，可复核 | 登录后在受限页对受影响组织点 **Request a review** |
| Suspended / 账号已停用 | 账号停用 | 按下面顺序导出数据、提交申诉 |
| 账号会保持关闭（will remain closed） | 终审结果 | 申诉基本结束；仍可登录导出数据，再处理续费和退款 |
| 五小时或每周限额提示 | 额度用完，不是封号 | 看[报错先分清](./06-tools-usage.md#errors) |
| 人机验证 / 登录确认 | 验证，不是封号 | 看[人机验证与登录确认](./05-account.md#verification-types) |
| 要求上传证件并实时自拍 | 证件验证，不是封号 | 看[证件与自拍验证](./05-account.md#persona) |

<a id="appeal-export"></a>

## 02 · 导出数据

1. 用被封账号登进 `claude.ai`，受限页面上直接就有导出数据和删除账号选项（与申诉表单同页）。
2. 先点导出；收到下载邮件后尽快下载（链接有时效）。
3. 打开文件核对对话和项目完整。**资料拿到手前，千万不要删除账号。**

可导出范围随违规类型而定；如果没有导出按钮或登录不了，去[帮助中心](https://support.claude.com/)右下角消息窗口选 **I can’t login** 请支持协助。重要资料平时就该在本地留备份。

**怎么算过：**导出包已下载到本地并打开确认内容完整。

<a id="appeal-entry"></a>

## 03 · 提交申诉

**入口：**先用被封账号登录，再打开 [claude.ai/restricted](https://claude.ai/restricted)（不登录打不开）。同一件事提交一次就行，结果会发到账号邮箱。

表单里主要填两栏：**What do you use your account for?**（平时拿来做什么）和 **Anything else we should know?**（申诉重点写这里）。按下面四条写清事实，方便审核核对（不同语气与篇幅均有恢复个案，见下方证据框）：

- **只摆可核对的事实**：账号邮箱、首次看到提示的时间（带时区）、提示原文、平时用的产品（网页 / 桌面端 / Claude Code）以及被封前正在做什么。
- **不知道原因就直说不知道**：不猜不编，不写证明不了的声明（没依据就别写“一直在某地区使用”）。
- **明确请求人工复核**：请对方按当天活动记录复核；若确实违规，请指出具体操作和政策条款，并表示愿意配合补充信息或验证。
- **语气平和直接、用英文写**：不威胁，也不必反复写“请解封”。

交给 Agent 让 Agent 按你的实际情况起草英文申诉信 复制后在末尾附上你的事实和提示原文，模板已附在指令里

<details>
<summary>查看完整指令</summary>

```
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

</details>

<details>
<summary>展开看：纯英文申诉模板（想自己填直接复制）</summary>

把方括号里的内容换成你自己的情况，对不上的句子直接删掉：

```
# What do you use your account for?
I use Claude mainly for [software development / writing / study]. I work on my own computer through [claude.ai / the desktop app / Claude Code], about [how often, e.g. most weekdays]. I am the only person who uses this account. I am on the [Pro / Max / Ultra] plan, paid through [payment channel, e.g. the website / App Store / Google Play].

# Anything else we should know?
My account [account email] was suspended on [date, time, time zone]. The message I saw was: "[exact text of the notice]". Just before that, I was [what you were doing].
I don't know which activity led to the suspension. I have not shared this account, resold access to it, or used it for anything the Usage Policy prohibits.
Please have a person review my account activity from that day. If a specific action or a specific policy caused this, please tell me which one so I can correct it. If you need to verify my identity, I can complete that through your official process.
Thanks for taking the time to look into this.
```

</details>

**怎么算过：**提交时按提示过人机验证，等到页面显示“已收到请求”才算交成功，顺手把表单内容截图留底。

<details>
<summary>说法不一态度强硬更容易申诉成功</summary>

有指南建议态度硬一点、不要去求情，也有人用礼貌的模板，一天多就恢复了。两种语气都有成功的例子，不能确定是语气起了作用。

> 「态度强硬 不要跪求A/解封」
>
>
>
> — [fatmanplaydiec1](https://x.com/fatmanplaydiec1/status/2108907684389069178)（支持 · 2026-10-10）

> 「Thank you for reviewing my case.」……「9月6日：收到官方恢复邮件。从提交申诉到邮件确认，约29小时。」
>
>
>
> — [V8rVIUt4yO20384](https://x.com/V8rVIUt4yO20384/status/2096816695671415177)（反例 · 2026-09-07）

</details>

<details>
<summary>没有明确证据写得越详细、越强调人工复核，越容易成功</summary>

详细写明用途、请求人工复核并成功的例子有，但只交了很短一段申诉、第二天就恢复的也有。目前没有对照数据说明哪种写法更有效。

> 「本来也就是一个实验号，没抱着能拿回来的想法按上面说的这样提交了申诉，结果第二天就解封了，后面还给我补偿了 10 美金」
>
>
>
> — [yxzlwz](https://x.com/yxzlwz/status/2104140163127681255)（反例 · 2026-09-27）

</details>

<a id="appeal-wait"></a>

## 04 · 等待与跟进

- **周期不定**：快的 1 天多，慢的等 2 周，结果发账号邮箱。
- **在原线程跟进，别重复开单**：直接回复结果邮件或在帮助中心原对话里接着写，另开新单只会更慢。
- **放平预期**：按[官方透明度报告](https://www.anthropic.com/transparency/system-trust-reporting)，2026 年上半年封号约 1140 万、申诉约 39.8 万、推翻约 4.2 万（约十分之一），只是总体参考，不预测个案。
- **被拒后**：有新的可核对事实再补交一次，没新信息别刷屏（详见下方证据框）。

<details>
<summary>没有明确证据被拒后隔几天再试，第二次可能成功</summary>

这是指南里的建议，没找到作者本人隔几天重交后成功的原文，申诉两次都没通过的本人经历倒是有。

> 「申诉两次没通过，最后我只能向A社官方致以诚挚的敬意和问候。」
>
>
>
> — [yyyole](https://x.com/yyyole/status/2102583249268867536)（反例 · 2026-09-23）

</details>

<a id="appeal-cancel"></a>

## 05 · 取消续费

**账号被封、删掉 App、申请退款，都不会自动取消订阅**（有人被封后下个月照样被扣费）。务必在下次扣费前至少 24 小时去原订阅平台取消：

- **网页或桌面版**：设置 → Billing 取消。
- **App Store**：iPhone 设置 → Apple 账户 → 订阅 → 找到 Claude 取消。
- **Google Play**：Play 商店 → 订阅管理里取消。
- **登不上或进不了设置**：走[第 02 节](#appeal-export)的帮助中心 **I can’t login** 入口请支持协助取消（需核实账号和付款信息）。

**怎么算过：**原平台显示已取消自动续费，截图留底。

<a id="appeal-refund"></a>

## 06 · 退款

官方政策默认付款不退（除条款规定或法律要求外），能否退回取决于付款渠道：

- **官网或桌面版**：还能进设置就点左下角名字 → 获取帮助（Get help）→ 发消息选 **Claude Refund Request**；登不上走[第 02 节](#appeal-export)帮助中心 **I can’t login** 入口（原邮箱收不到回信可换邮箱联系并抄送原邮箱）。
- **App Store**：只有 Apple 能退，Claude 支持查不到。用付款时的 Apple 账号打开 [reportaproblem.apple.com](https://reportaproblem.apple.com/) → 请求退款，理由写简短事实即可（如 “My Claude account was suspended, so I can no longer use this subscription. Please refund this purchase.”）。获批与否由 Apple 审定；**获批后美区 PayPal 原路退回，礼品卡退回 Apple ID 余额**（如果不消费其他美区服务，礼品卡余额容易滞留）。按事实申请，别当常规手段（社区有申退后 Apple ID 受限的反馈）。
- **Google Play**：付款 48 小时内直接在 Google Play 申请；超过 48 小时找 Anthropic 支持，失效订阅提供 Google Play 邮箱或收据上 `GPA` 开头的订单号。

**别先找银行拒付：**走银行拒付期间，争议结束前官方支持没法处理退款，且社区有拒付连带影响后续用卡或支付身份的反馈。

<a id="appeal-after"></a>

## 07 · 之后：如果打算重新开始 重开必看

申诉失败、决定重开新号时，下面 8 项都会直接或间接指向旧账号，**推荐全部隔离**：

- **邮箱和 Google 账号**：换新的、自己长期掌控的（见[准备邮箱](./05-account.md#email-recovery)）。
- **手机号**：换新的可长期收短信的号（见[准备手机号](./05-account.md#phone-verification)）。
- **付款卡与支付钱包**（含 PayPal）：换没给旧号付过款的卡。
- **应用商店账号**（App Store / Google Play）：旧号走商店订的，不复用同一个商店账号（同一 Apple ID 也不能同时挂两份 Claude 订阅，社区复用结果见账号篇证据框）。
- **证件**：旧号做过 KYC 的同一份证件能认出是同一个人；证件只能用本人真实证件，绝不借别人的（见[证件验证](./05-account.md#persona)）。
- **浏览器资料和 Cookie**：新建一份干净的原版浏览器资料，不要重登被封账号关联的旧 Google 账号。
- **电脑本地残留**：按第一篇[开始前：基础准备](./01-clean-start.md)用 Codex 清干净客户端数据、钥匙串与 `stripe.com` 站点数据（不要用 Claude Code 清理自己）。
- **出口 IP**：出过封号的机房 VPS 出口 IP 不要原样复用，找商家换 IP 或按[第二篇 04 节](./02-network.md#stability)套一层住宅出口；原本就用住宅的找商家换新 IP。换完按需核对[时区和语言](./04-locale-privacy.md)，再从[网络验收](./03-routing.md#check)重走一遍。

每次的通知邮件和日期留好。想看别人的申诉和退款经历，去案例库按申诉结果筛选，点进详情看退款记录（个案仅供参考）。

- [进入案例库](https://claude403.com/cases/)
- [回到：看懂封号提示](./notice.md)
- [常见问题](../faq.md)

<a id="appeal-samples"></a>

<a id="appeal-samples-heading"></a>

## 公开记录对照样本（申诉与退款）

以下精选 12 条样本来自 2026 年 6–10 月公开记录归档，覆盖申诉成功、申诉失败及不同渠道退款经过，存在主动分享偏差，仅供过程参考。

- 被封后恢复申诉成功

  > 昨天让muse试着申诉了一下，没想到竟然真的解封了！

  2026-10-26 · X[查看完整记录](https://claude403.com/cases/C001224/)
- 被封后恢复申诉成功

  > Claude封号竟然申诉成功了，我就说了下我没蒸馏数据，就给我账号恢复了

  2026-10-25 · X[查看完整记录](https://claude403.com/cases/C001211/)
- 被封后恢复申诉成功

  > 我之前被封的帐号竟然申诉回来了

  2026-10-25 · X[查看完整记录](https://claude403.com/cases/C001182/)
- 被封申诉失败未退款

  > I appealed and was rejected.

  2026-10-29 · Reddit[查看完整记录](https://claude403.com/cases/C001338/)
- 被封申诉失败退款处理中

  > 我申诉了，已经收到回复了，说申诉无效了。

  2026-10-29 · V2EX[查看完整记录](https://claude403.com/cases/C001344/)
- 被封申诉失败

  > 申诉又改口说 Usage Policy——前后理由都不一样

  2026-10-27 · X[查看完整记录](https://claude403.com/cases/C001293/)
- 被封App Store · 已退款

  > 申请了退款，apple 退了以后

  2026-10-27 · X[查看完整记录](https://claude403.com/cases/C001278/)
- 被封App Store · 未退款

  > 刚才收到第二次的最终决定：不符合退款条件。

  2026-10-23 · X[查看完整记录](https://claude403.com/cases/C001118/)
- 被封App Store · 已退款

  > appstore申诉要回来60刀

  2026-10-16 · X[查看完整记录](https://claude403.com/cases/C000471/)
- 被封申诉失败官网 · 未退款

  > 再发第二封邮件跟AI来battle的时候，会直接给你回复邮件说如果没有新的材料这次结束了。

  2026-10-28 · X[查看完整记录](https://claude403.com/cases/C001319/)
- 被封已申诉结果未知Google Play · 已退款

  > I managed to get a refund through the Google Play Store

  2026-10-28 · Reddit[查看完整记录](https://claude403.com/cases/C001306/)
- 被封官网 · 已退款

  > 为我上个被封的号向 Anthropic 申诉退款之后，终于成功啦

  2026-10-22 · X[查看完整记录](https://claude403.com/cases/C001107/)

<a id="related-faq-heading"></a>

## 相关常见问题

- <details>
  <summary>被封后还能导出历史数据吗？</summary>

  可以试试。按官方说明，因违反使用政策被封的 Free、Pro、Max、Ultra 账号仍可以登录导出数据或删除账号，入口就在申诉表单同一个页面里。不过能导出的范围可能受限。

  [去常见问题页看这一条](../faq.md#faq-export)

  依据：官方说明[官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

  </details>
- <details>
  <summary>官方申诉入口在哪里？</summary>

  按官方申诉说明，先用被封的账号登录 claude.ai，再打开 claude.ai/restricted 填申诉表单，不登录是打不开的。如果你本人账号正常、只是所在组织被暂停了，就在受限页面对这个组织点 Request a review。

  [去常见问题页看这一条](../faq.md#faq-appeal-entry)

  依据：官方说明[官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

  </details>
- <details>
  <summary>申诉应该准备哪些内容？</summary>

  提前准备好这几样：账号邮箱和套餐、收到的完整提示原文、发生时间和时区、此前做过的操作，以及已有的工单。写的时候把确定的事实和自己的猜测分开。密码、Cookie 和证件千万不要交给本站或其他第三方，本站不收集这些材料。

  [去常见问题页看这一条](../faq.md#faq-appeal-materials)

  依据：编辑说明[官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

  </details>
- <details>
  <summary>申诉被拒、后来恢复、又被封，该怎么记录？</summary>

  自己把每次的通知邮件和日期都保留好就行。本站整理案例时，会把后续情况作为同一账号的新观察往下追加，旧状态照样保留。要是重新注册了账号，那就按另一个账号算，不算原账号恢复。

  [去常见问题页看这一条](../faq.md#faq-record)

  依据：编辑说明

  </details>
- <details>
  <summary>多久会回复？要不要反复提交？</summary>

  官方没有给固定处理时间，申诉说明还提示近期回复比平时慢，也不要反复提交。帮助中心的支持本来就是异步处理，同一个问题只保留一个会话就行。如果没收到回复，直接回复申诉结果那封邮件，或者在帮助中心原来那条对话里跟进，重复开新请求通常更慢。

  [去常见问题页看这一条](../faq.md#faq-appeal-wait)

  依据：官方说明[官方支持说明](https://support.claude.com/en/articles/9015913-how-to-get-support) [官方申诉说明](https://support.claude.com/en/articles/8241253-safeguards-warnings-and-appeals)

  </details>
- <details>
  <summary>登录不了，还能取消订阅或处理账单吗？</summary>

  可以，直接联系官方支持。要是登录不了，或者登录后只看到受限页面、进不了设置，就去帮助中心右下角打开消息窗口，选 I can’t login。那边可以协助取消订阅、检查退款资格和导出数据，但需要核实账号和付款信息。另外注意，这和申诉结果是两件事。

  [去常见问题页看这一条](../faq.md#faq-cant-login)

  依据：官方说明[官方支持说明](https://support.claude.com/en/articles/9015913-how-to-get-support)

  </details>
- <details>
  <summary>申请退款等于取消续费吗？</summary>

  不等于。官方退款说明写得很清楚，向 Apple 申请退款不会取消订阅，得另外去取消。按官方取消订阅的说明，建议在下次扣费前至少 24 小时操作。

  [去常见问题页看这一条](../faq.md#faq-refund-cancel)

  依据：官方说明[官方退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) [官方取消订阅说明](https://support.claude.com/en/articles/8325617-cancel-your-pro-or-max-subscription)

  </details>
- <details>
  <summary>被封后能退款吗？</summary>

  一般不退，具体能不能退取决于付款渠道。官方退款说明写明，除了条款规定或法律要求之外，付款不退。官网订阅可以在帮助菜单里查退款资格，要是进不了设置，就去帮助中心的消息窗口选 I can’t login。App Store 买的只能向 Apple 申请，获批后美区 PayPal 原路退回，礼品卡退回 Apple ID 余额。Google Play 买的，付款后 48 小时内可以直接在 Google Play 申请，超过 48 小时再找 Anthropic 支持核查。收到退款邮件、取消续费和钱到账，这三件事要分别确认。

  [去常见问题页看这一条](../faq.md#faq-refund-auto)

  依据：官方说明[官方退款说明](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan)

  </details>

[步骤有误或过期？去 GitHub 公开仓反馈](https://github.com/claude403-com/claude403/issues/new/choose)
