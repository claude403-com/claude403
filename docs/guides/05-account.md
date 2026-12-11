> 原文同步自 [claude403.com](https://claude403.com/guide/account/)，网页版提供交互式参数替换与在线出口检测。

<a id="main"></a>

# 账号、支付与 KYC

网络验收通过后再注册账号。邮箱和手机号一直握在自己手里，遇到证件验证用本人证件，账号只给自己用。

本篇速览

- **动手前**：先通过 [03 · 规则分流验收](./03-routing.md#check)（[04 · 时区和语言](./04-locale-privacy.md)为可选保守项，按需决定）。
- **主线只做 3 步**：[01 备邮箱](#email-recovery) → [03 在验收过的浏览器注册](#register) → [07 选渠道订阅](#payment-check)（iPhone 优先美区 App Store 内购，Android 走 Google Play，有出口国正规实体卡可直接网页付）。
- **其余遇到再看**：被要求手机号看 [02](#phone-verification)，弹验证或 KYC 看 [05](#verification-types) / [08](#persona)；隐私、新号节奏、会话核对开完号顺手扫一眼就行。
- **边界说明**：Anthropic 不公开风控规则，本篇按官方条款、支付机制与社区踩坑经验整理，目标是减少暴露与误伤，不保证 100% 不封。

<a id="email-recovery"></a>

## 01 · 准备邮箱

**必须做到：**选一个自己长期在用、找回方式握在手里的主流邮箱（Gmail、Outlook 等），**别用临时邮箱**，失效后登录和找回都会断。用 Google 账号直接登录最省事（步骤见[第 03 节](#register)），关于老号与新邮箱的对照见[邮箱一定要老 Gmail 吗](../faq.md#faq-email-recovery)。

<a id="phone-verification"></a>

## 02 · 准备手机号 按需

注册不一定要求手机号，弹出时再办也来得及。官方要求三条：来自支持地区能收短信、不接受 VoIP / Google Voice / 应用生成的虚拟号、验证后不能直接换号，必须自己长期持有。

别用公共接码平台（多人共用且很快失效）。自办号码按四点挑：

1. 支持地区的实体运营商号码，非虚拟号。
2. 确认能收短信（很多纯流量旅行 eSIM 不带号码）。
3. 月租低、保号规则清楚（隔多久停号、最低充多少）。
4. 能装进你的手机（无原生 eSIM 的国行机可用 eSIM 写卡工具转实体卡）。

干净出口搭配常用 Google 账号注册时，有时不会弹出手机号验证；如果注册页频繁弹手机或人机验证，先复查出口环境，不要用公共接码硬过。

<a id="register"></a>

## 03 · 注册

动过代理客户端、系统、设备或节点/VPS，先回[分流验收](./03-routing.md#check)完整重测；环境没动只是隔了一段时间，先让 Agent 快速复查一遍：

交给 Agent 注册前快速核对本机代理与分流状态 环境没变动时用来快速复查，尖括号由页面上方「我的配置」自动替换

<details>
<summary>查看完整指令</summary>

```
我准备注册 Claude，先帮我确认网络状态，只检查、不改配置：
1. 代理客户端的 TUN 模式已开启，系统代理已关闭。
2. 策略组 <your_group_name> 当前选中的是节点 <your_vps_name>，没有自动选择或故障转移在切换节点。
3. 用命令行查一次 Claude 实际使用的出口 IP（请求要走 Claude 规则覆盖的地址，例如 ipleak.net），告诉我它是不是节点 <your_vps_name> 的出口（接了住宅出口的，应是住宅 IP）。
任何一项不对就停下告诉我，不要自行修改。
```

</details>

1. **过一遍检测页和 IP 评分**：在准备登 Claude 的浏览器里打开[出口检测](https://claude403.com/check/)，确认出口、IPv6、WebRTC、DNS 四项通过；再把出口 IP 放进 [Net.Coffee 的 IP 评分查询](https://ip.net.coffee/ip/)（经验线 70、非官方标准，见[查询 IP 纯净度](./02-network.md#ip-score)）。任何一项不过，先修好再注册。
2. **在这个浏览器打开 claude.ai 注册**：点 **Continue with Google**（最省事，不用等登录邮件）或填邮箱点邮件里的 **Sign in**（链接约 10 分钟有效）。
3. **登录邮件在同一个浏览器里打开**：手机收到邮件的话，把链接复制粘到这台电脑的这个浏览器里打开（官方也支持在别的设备点开后填页面验证码）。
4. **按提示填完资料**：要手机号就填[第 02 节](#phone-verification)备好的号；跳到选套餐/付款页时先选免费或跳过，按[第 07 节](#payment-check)选好渠道再订。

**怎么算过：**顺利进入 Claude 网页主界面，且后续登录、付款尽量固定使用同一个出口和这个浏览器资料。

**浏览器准备（推荐照做：用普通原版浏览器的独立个人资料，不要用指纹浏览器）：**

- 这个浏览器登过别的 Claude 号，尤其是被封过的号 → 单独新建个人资料，**一个资料只登一个号，且不要重登被封账号关联的旧 Google 账号**。
- 日常浏览器装了改指纹、拦脚本、改浏览器标识的扩展，又不想对 claude.ai 逐个停用 → 同样新建干净资料。
- **不要用指纹浏览器**：伪造指纹容易在软硬件属性间暴露不一致，反欺诈服务会直接识别异常（公开依据见[必须使用指纹浏览器吗](../faq.md#faq-browser-profile)）。
- 这台浏览器还有别人共用，或想把 Claude 数据与日常隔开 → 在个人资料菜单新建即可。

都不符合就用日常原版浏览器，需要时在浏览器个人资料菜单新建即可。

<details>
<summary>说法不一登录、付款和日常使用必须一直走同一个出口</summary>

有人只换过一次 IP 登录就被封了，也有人多设备、多 IP 登录一直正常。两边都是个人经历，没法照着说换 IP 必封，也不能说随便换就没事。

> 「我在第五个号上亲自作死，仅仅是切换了一次 IP 登录手机 App，立刻喜提秒封。」
>
>
>
> — [voidJan](https://x.com/voidJan/status/2107608561316692381)（支持 · 2026-10-07）

> 「我现在是多设备多 IP 登录的！有时候会提示异常，但是重新登录一下，没啥问题！」
>
>
>
> — [Jarvis\_uni](https://x.com/Jarvis_uni/status/2108423909670535565)（反例 · 2026-10-09）

</details>

<a id="privacy"></a>

## 04 · 隐私设置 可选

注册完顺手过一遍即可。这三项管的是数据用途，不防封：

1. **帮助改进 Claude（模型改进）**：网页 设置 → 隐私，按意愿开关（官方说明关闭保留 30 天、开启保留 5 年；若触发安全违规，关闭也可能进安全审查）。改完刷新确认。
2. **位置信息（Location metadata）**：同一页，不需要按位置回复就关掉（平台仍看得到网络出口）。
3. **浏览器网站位置权限**：点 claude.ai 地址栏左侧图标 → 网站设置，把位置权限设为“阻止”。

Claude Code 的遥测与错误报告另配，见[关掉可选上报](./06-tools-usage.md#telemetry-settings)。

<a id="verification-types"></a>

## 05 · 人机验证与登录确认 遇到再看

遇到弹窗先保存完整提示，对照下表分清是哪一类再动手（别把正常登录确认和账号停用混着修）：

| 提示 | 你会看到 | 怎么处理 |
| --- | --- | --- |
| 浏览器人机验证 | 打开 claude.ai 前弹出“Verify you are human”的 Cloudflare 验证框，刷新也过不去 | 看下方[反复出现或过不去时](#verification-retry) |
| 登录二次确认 | 登录过的设备弹出“Please verify your identity”，或要求短信验证码、登录邮件、登录验证码 | 正常登录流程，看下方[登录确认](#login-confirm) |
| Claude Code 登录卡住 | 跳去浏览器授权后卡在验证，命令行进不去 | 按浏览器人机验证处理 |
| 使用中被停用 | 出现“suspicious activity detected”、Disabled 或 Suspended | 不是验证，直接看[申诉与退款](./07-appeal.md) |
| 证件与自拍验证 | 要求上传证件并实时自拍 | 看[第 08 节（KYC）](#persona) |

<a id="verification-retry"></a>

### 反复出现或过不去时

1. **停下来，别猛点也别连着切节点**，否则分不清问题出在哪个出口；确实要换网对照，记下每次用的出口。
2. **重查出口检测和 IP 评分**（见[第 03 节第 1 步](#register)）：合格出口要独享不轮换、评分建议 ≥ 70（经验线，住宅 IP 非必需）；不合格就去[换 IP](./02-network.md#ip-score)或[接住宅出口](./02-network.md#stability)，DNS / WebRTC / IPv6 红了回[分流排查](./03-routing.md#troubleshoot)。
3. **让 Agent 查验证和付款域名有没有走偏**（开源规则可能漏掉人机验证、KYC 或支付域名）：

   交给 Agent 核对验证、KYC 与付款页域名是否走同一个出口 检查分流规则有没有漏掉 Cloudflare、Persona 或支付域名

   <details>
   <summary>查看完整指令</summary>

   ```
   打开 claude.ai 时人机验证反复出现或一直过不去，帮我查网络这一侧，只检查、不改配置：
   1. 确认代理客户端当前是<全局或规则>模式，策略组 <your_group_name> 当前选中的是节点 <your_vps_name>，没有自动选择或故障转移；排查期间不要切换节点。
   2. 看代理客户端最近的连接记录：claude.ai、challenges.cloudflare.com、hcaptcha.com（人机验证）、withpersona.com（证件验证）和 Stripe 付款页的域名（stripe.com、stripe.network、stripecdn.com）各走了哪个策略组、哪个节点，有没有被拦截、被直连或中途换了出口。规则模式下看它们是否都命中指向策略组 <your_group_name> 的规则；全局模式下不看规则命中，看全局出口选的是不是节点 <your_vps_name>。
   3. 出口以连接记录里的策略组和节点为准，不要另外去访问 IP 查询网站。接了住宅出口的，连到 <your_vps_name> 上只读查看代理服务的配置和最近日志：全部出站都走住宅、没有回落到直连的规则，住宅出站最近没有连接失败。
   发现问题先告诉我原因和打算怎么改，等我确认后再动。
   ```

   </details>
4. **查浏览器**：升到最新版，确认开着 JS 和 Cookie，关掉改指纹/拦脚本扩展；清掉 claude.ai 的 Cookie 或新建干净资料对照，核对[时区](./04-locale-privacy.md#timezone)和[语言](./04-locale-privacy.md#language)。
5. **都没问题就在当前环境过掉验证**；还是失败就记下时间、错误码、页面 Ray ID 和浏览器版本联系 Claude 支持。

过了一次不代表以后不再弹，在脏环境里换新号多半照样被拦。常见诱因包括共享 VPN / 廉价机场、IP 评分低、策略组自动切线、改指纹扩展、IPv6 泄漏、虚拟号/临时邮箱、单资料混登多号、高风险卡，以及新号刚充就拉满用量（均为社区经验总结，非官方公布规则）。

<a id="login-confirm"></a>

### 登录确认

- 登录邮件按[第 03 节](#register)在电脑登录 Claude 的浏览器里打开；收不到先查垃圾箱和企业隔离区。
- 手机登录前先确认手机已[接入同一节点](./03-routing.md#mobile-access)。如果在电脑点了邮件的 Sign in，页面会给 6 位验证码，填回手机就行，**别点底部的“Sign in here instead”**（一点就变成在电脑登录）。
- **登录链接和验证码绝不交给任何人**（包括代充）。

<details>
<summary>说法不一机房 IP 不行，只有住宅 IP 才稳</summary>

有指南觉得出口不是静态住宅 IP 就等于没有防护，但也有人一直用机房网络，账号正常用了半年多。住宅 IP 可能少碰上一些验证，但保证不了不被封，机房 IP 也不是一定不能用。

> 「我的账号活了半年多，用的就是普普通通的机房网络，网页也用code也用，还挂在远程 VPS 上跑。至今稳如老狗。」
>
>
>
> — [YuzuCMZ](https://x.com/YuzuCMZ/status/2108827344131801401)（反例 · 2026-10-10）

</details>

<details>
<summary>没有明确证据检测站的评分是放行线</summary>

各家检测站的算法不同，没有证据表明 Claude 采用其中哪一家的分数或阈值。有指南把另一类欺诈评分的 40 分当成经验线，可下面这位的出口在另一家检测站欺诈评分是 33，低于 40，账号照样被封了。原文没确认具体封号原因，只能说明评分不是放行线，不同检测站的分数也不能混着比。

> 「Fraud Score 33，Medium」
>
>
>
> 「10 月 9 日下午账号被封，申诉失败，10 月 10 日 Apple 退款到账。」
>
>
>
> — [bei351009016](https://x.com/bei351009016/status/2108930806995648599)（反例 · 2026-10-10）

</details>

<a id="age"></a>

## 06 · 新号节奏 参考

官方没有“必须养号几天”的规定，按下面几条正常节奏来即可：

- **按需求直接选套餐**：注册页本来就支持直选付费，直接开 Pro、Max 或 Ultra，还是先 Pro 再升级，按预算和用量选即可（反例见下方证据框）。
- **额度留点余量**：新号初期避免一口气拉满配额，平稳用起来更好排查问题。
- **领赠额或绑第三方账号也在同环境做**：领取官方赠送额度、免费重置，或绑定 GitHub 等第三方账号前，先确认在已验收的同一桌面环境中操作，避免手机端或不同出口混入造成异常。
- **出异常记好时间线**：记下最后正常时间、首次报错时间以及中间改过的设置，排查时一次只改一项。

<details>
<summary>说法不一新号要先 Pro、再升 Max</summary>

逐级升级和直接开 Max 两边都有本人经历，也都没出问题，谁也没证明哪种更安全。

> 「后来发现额度不够，才按需升级到 Max。」
>
>
>
> — [YuzuCMZ](https://x.com/YuzuCMZ/status/2108827344131801401)（支持 · 2026-10-10）

> 「我新注册的账号 直接开通 Max 订阅也是没有问题的。」
>
>
>
> — [riba2534](https://x.com/riba2534/status/2106741640367051020)（反例 · 2026-10-04）

</details>

<a id="payment-check"></a>

## 07 · 支付与订阅

**时效分级：**

- **基本不变的原则**：付款与注册走同一验收出口、账单资料真实、优先用商店当中间层隔离卡片、不碰黑卡/代充/主动拒付。
- **随时可能变动的实务**：礼品卡购买渠道库存与风控、各区商店溢价以及官方套餐命名与定价（以下定价按 2026-12 官网口径，下单前以当前页面为准）。

**中国用户自开付费主路径排序：**

1. **① 有 iPhone：优先美区 App Store 内购**（Apple 官方自购礼品卡或美区 PayPal）。Apple 作为中间层隔离卡片信息，被封后还可向 Apple 申请退款（由 Apple 审定）。
2. **② 有 Android：走 Google Play 内购**。同样由商店当中间层隔离卡片，48 小时内可直接向 Google 申退。
3. **③ 手里有出口国/正规海外实体卡：走网页直付**。没有商店抽成溢价、价格最便宜；但按条款违规被封通常不退款，且银行 3DS / PayPal 弹窗在规则模式下需留心走线。

**当前个人套餐命名（2026-12 口径）：**官网现分为 **Pro（$20/月）**、**Max（$100/月，原 Max 5x；iOS 内购约 $125）** 与 **Ultra（$200/月，原 Max 20x；iOS 内购约 $250）**。按官方定价页，已验证的 Ultra 账号取消 5 小时限额、仅按每周总量控制，可在 `Settings → Usage` 看是否还有 `Current session` 栏。付款和注册统一走同一个验收出口与同一个浏览器，付款成功只代表交易完成。

### 付款前先核对资料

- 出口国家、发卡国、账单地址和商店地区尽量对齐同一国家；对不齐时，**优先保证卡片账单地址与银行登记完全真实一致**。
- 商店账号地区（如美区 Apple ID / 美区 PayPal / Google Payments 美国资料）和卡片账单地址是两回事；本站不提供编造地址的方法，介意冲突就选卡和地址能对上的方式。
- 用 Google Play 时，Play 国家和 Google Payments 付款资料国家要分别核对（后者需按官方流程新建资料，改一行地址不算变更），且建议手机不插国内 SIM 卡（见[手机接入同一节点](./03-routing.md#mobile-access)）。

### 方式一：手机应用内订阅（大多数人首选）

在 iPhone（App Store）或 Android（Google Play）的 Claude App 里直接升级。Apple / Google 当中间层收款、卡片不直接交给 Anthropic，被封还能向商店申请退款（是否获批由商店审定），代价是价格略高于网页。

- **App Store（美区推荐双路）**：备一个同地区 Apple ID（常用美区），余额来源优先两条：① **Apple 官方自购礼品卡**——第三方礼品卡渠道易断货涨价且黑卡风险高，相对稳妥的方式是用 **Apple Store App（蓝色购物袋图标，切美区 + Apple Pay）** 或 **`apple.com` 访客结账**自购，首次建议先用 $10–$25 小额跑通，平时按月按需充值、不囤大额余额并留存官方购买收据（渠道政策易变，不编造虚假地址）；② **绑美区 PayPal**（需美国手机号，可绑国内全币种 Visa / 万事达卡或港卡）。
- **退款流向差异**：App Store 退款获批后，**美区 PayPal 原路退回**，**礼品卡退回 Apple ID 余额**（如果不消费其他美区服务，大额余额容易滞留）。
- **Google Play**：在 Google 账号绑自己的卡（国内全币种 Visa 也有成功案例）；手机端加卡闪退就去 Google Play 网页版添加，手机会自动同步。
- **三件留心事**：直接在 App 里升、别跳回网页绑卡（订完电脑登同一账号就能用）；<a id="mobile-network"></a>付款前确认手机已[接入同一节点](./03-routing.md#mobile-access)并验收；同一个 Apple ID 不能同时挂两份 Claude 订阅，被封过的 Apple ID 能否复用说法不一（见节末证据框）。

### 方式二：出口所在国实体卡（网页订阅）

- 手里有出口国（如美国）银行发行的信用卡或借记卡，直接网页订最划算，账单地址照银行真实记录填；不必为了防封专门注册海外公司办卡。
- 护照实名开户的正规海外卡（如新加坡实体卡，按发卡国计价，以 Ultra 为例略贵于美区）也能用；发卡国和出口不同时，可按需把出口整套换成发卡国。
- **网页端 Apple Pay / Google Pay 机制**：按 Stripe 官方文档机制，网页结账选 Apple Pay 或 Google Pay 依然走 Stripe 通道并受 Stripe Radar 评估，令牌化钱包仍关联卡指纹与发卡行信息；旧被封卡绑进钱包仍存在关联风险，只有手机 App Store / Google Play 应用内购由商店作为收款方隔离卡片信息。**网页订阅被封按条款通常不退款。**

### 其他方式与明确不推荐的渠道

**官方礼品订阅**不会自动续费，首次建议少买几个月试水。

**以下渠道风险大，必须避开**（存在失控、资金纠纷、重复扣款、高风险卡段或连坐风控反馈）：

- 无门槛虚拟卡、U 卡；国内双币卡直接在网页付款；低价代充、代订阅或来路不明的礼品卡。
- 借用别人的卡或账单地址；频繁换卡/换区/反复订退；复用被封号用过的卡。
- **主动拒付（chargeback）**：有问题走正常退款，别找银行强行拒付（社区有连带封禁支付身份的反馈）。预付卡记得留足余额，扣款失败只是续费中断、不等于拒付。

<details>
<summary>展开看：付款失败怎么查（含 Stripe 归因 &amp; iOS 72 小时冷静期）&amp; 续费退款规则</summary>

### 付款失败时

1. **网页直付 Stripe 3 个防坑与拒付归因法**：

   - 结账前暂时关闭 uBlock Origin / Brave Shields 等拦截插件，避免拦掉 3DS 验证弹窗报 `Unable to authenticate`。
   - 结账页取消勾选并退出 **Stripe Link**，防止静默复用旧卡或旧资料。
   - 拒付**最多试 2 次**，防止触发频率拦截（`card_velocity_exceeded`）。**看发卡行 App 有没有扣款失败记录**即可判断归因：银行 App 完全无记录，多为 Stripe Radar 直接拦截（别原地反复硬刷）；银行 App 有拒付记录，则是发卡行侧拦截（查 3DS 验证或境外循环扣款开关）。
2. **iOS 内购「72 小时冷静期」解封 SOP**：刚充大额美区礼品卡点订阅报 `Your purchase could not be completed` 时：① **立刻停点**，连续猛点可能升级为停用 Apple ID；② 前往 [getsupport.apple.com](https://getsupport.apple.com/)（选择 Billing & Subscriptions / 账单与订阅类目，参考 [Apple 官方支持说明](https://support.apple.com/en-us/118284)）联系在线 Chat 或预约回电，如实说明合法自购礼品卡用于正常软件订阅；③ 等待 24–72 小时收到恢复提示后再试（72 小时是社区常见经验，非 Apple 官方承诺时限）。
3. **基础资料核对**：核对卡片有效期、余额、与银行一致的真实账单地址，以及发卡国是否在支持范围（官网支持信用卡和借记卡）。要求上传证件/自拍见[第 08 节](#persona)；要求验证付款方式从已登录的 Claude 页面点“Verify now”（陌生人发的代付链接绝不点）。
4. **换卡前核对扣款状态**：换卡前先确认上一笔未扣款，并记下金额、币种、时间、订单号和错误提示（找支持时遮住完整卡号和验证码）。

### 续费、取消与退款

- **取消续费和申请退款是两件事**：删 App 或账号被封都不会自动停扣，换渠道前先确认旧订阅到期日、别重复买。
- **官网订阅**：设置 → Billing 看账单；违规被封通常不退，务必确认已停续费。
- **App Store**：被封先在 Apple ID 订阅取消 Claude，再去 Apple 问题报告页如实填“账号被封无法使用”申退（获批与否由 Apple 审定，获批后美区 PayPal 原路退回、礼品卡退回 Apple ID 余额；别当常规手段，社区有申退连累 Apple ID 的反馈）。
- **Google Play**：付款 48 小时内可直接向 Google 申退，超过 48 小时引导找 Anthropic。

完整入口与无法登录时的处理见[申诉与退款](./07-appeal.md#appeal-refund)。

</details>

**怎么算过：**套餐权益在网页或客户端正常显示，记下订单号与续费日，之后固定这张卡和这个出口使用。

<details>
<summary>没有明确证据出口、发卡国、账单、时区和语言要全部一致</summary>

觉得要全对齐的多半是“对不上很容易出事”的经验判断，没有单独比较过到底是哪一项起作用。下面这位一直是中文、东八区环境，账号正常用了四个多月。当然，卡和账单资料本身要真实，这一点不受影响。

> 「小道我全程东八区、全简体中文，四个多月下来一点事没有。」
>
>
>
> — [Enzozhz](https://x.com/Enzozhz/status/2083789810058101120)（反例 · 2026-08-02）

</details>

<details>
<summary>说法不一被封账号用过的 Apple ID 再给新号订阅会被连坐</summary>

两种结果都有本人经历，既没有证据说明必然连坐，也不能说复用就一定没事。

> 「一个号被灭了，不要用以前的苹果应用商城号再去给新号订阅，同样会被灭。」
>
>
>
> — [binghe](https://x.com/binghe/status/2108769010095706252)（支持 · 2026-10-10）

> 「然后用新注册的号B登录Claude App，直接在App里订阅了Pro，走的还是同一个Apple ID付款，没有任何问题。」
>
>
>
> — [blyen46](https://x.com/blyen46/status/2108394458429722722)（反例 · 2026-10-09）

</details>

<a id="persona"></a>

## 08 · 证件与自拍验证（KYC） 遇到再看

注册后、付款时或使用中途弹出的证件与自拍验证，都是 Persona 执行的官方核验。被要求验证不等于已经违规，换网络也绕不过（Anthropic 2026 年 9 月威胁情报报告也提到，疑似在不受支持地区运行或转售的账号会被要求验证，不通过即封）。时限以页面为准，**未满 18 岁不要提交**（会直接停用）。

1. **从自己打开的 Claude 页面进**：核对跳转域名是 `withpersona.com` 或 Claude / Anthropic 官方域名，绝不点陌生人发的“代验证”链接（报告点名过钓鱼页）。走同一浏览器和策略组 `<your_group_name>`（`withpersona.com` 已在分流规则里，不确定就跑[第 05 节第 3 步](#verification-retry)）。
2. **备好本人实体证件和手机**：有效未过期的政府签发带照片实体证件（护照、驾照/州省身份证、国家身份证，以页面可选为准）；不接受复印件、截图、电子驾照、学生证、银行卡或临时纸质证件（组织验证另需法定名称、地址和登记编号）。扫码转手机前先确认手机已[接入同一节点](./03-routing.md#mobile-access)，不然直接用电脑摄像头。
3. **现场拍摄**：光线充足、证件平放四角入画无反光遮挡；自拍摘墨镜、口罩、帽子直视镜头。

**失败 / 通过 / 隐私说明：**失败按提示重拍或换另一种支持证件（检查浏览器摄像头权限，重试耗尽走官方身份验证帮助页，别把证件照发公开帖子）；通过后若反复违规、在不支持地区建号、违约或未满 18 岁仍可能停用；证件与自拍由 Persona 保存、不用于模型训练、不作无关营销用途（以当次页面隐私说明为准）。

**两条必看提醒（2026-11 后实务与防骗）：**

- **不要迷信 `kyc_status` 接口自查，严禁交出 `sessionKey`**：社区流传调用未公开的组织 `kyc_status` 接口查是否要 KYC，返回无需核验只代表**此刻**不需要，不能预测付款后会不会弹 KYC，且未公开接口随时可能变动。**严禁把 Org ID、Cookie 或 `sessionKey` 提交给任何第三方检测站**，这等同于交出账号控制权。
- **提交证件前先权衡预期**：官方明确「通过验证不保证账号不被封」。按 2026 年 11 月后的社区反馈，订阅阶段触发的 Persona 核验与风控触发的 Portal 核验情况不同，不支持地区证件即便通过核验，后续仍可能被停用。提交个人证件前请先权衡隐私成本与结果预期。

<a id="sharing"></a>

## 09 · 账号只给自己用

自己在电脑和手机上登同一个号没问题。**拼车共享、买成品号/找人代注册（含云电脑或 AI Bot）、把网页会话接进第三方客户端**都违反条款，而且对方留着邮箱或会话随时能接管，本站不提供这类方案。多人协作直接买 Team 套餐。

1. 在 Claude 设置里核对登录邮箱、组织和套餐（Apple 隐藏邮箱记下转发地址，免得换设备登错号）。
2. 把订单号、收据和注册信息存进自己的密码管理器。
3. 登录链接和验证码绝不交给任何人。

**已经交出去过怎么办：**立刻停止共享 → 按[第 10 节](#sessions)踢掉对方会话 → 改邮箱或 Google 密码并撤销第三方授权、检查恢复方式（只改密码不一定能撤旧授权）→ 核对账单和订阅。

<a id="sessions"></a>

## 10 · 检查活跃会话 按需

1. 左下角个人菜单 → 设置 → 账号 → 打开活跃会话。
2. 核对设备、浏览器、更新时间和当前会话标记（地点按 IP 估算，看到陌生城市先对照自己出口，别只凭城市名误判被盗）。
3. 不是自己或不再用的设备，直接点菜单结束会话。
4. 同步检查 Google 账号安全里的已登录设备和近期活动（邮箱登录则查邮箱登录记录），退掉陌生设备。

**怎么算过：**重开会话列表确认陌生设备已消失、对应设备再访问需要重新登录。截图发公开场合前遮住账号和网络信息。

<a id="related-faq-heading"></a>

## 相关常见问题

- <details>
  <summary>邮箱一定要老 Gmail 吗？恢复能力怎么检查？</summary>

  不一定。目前没有明确证据表明老 Gmail 更不容易被封：有人用新注册的 Gmail 正常开了订阅，也有人用了三四年的 Gmail 照样被封，Gmail 和其他邮箱之间也没有可比较的数据。关键是邮箱由你长期控制、能稳定收登录邮件，恢复邮箱、手机号和两步验证都在自己手里，不用临时邮箱，也不买成品邮箱。新注册 Gmail 时，有人说手机连节点在 Gmail App 里注册验证更少，但没有普遍证据，按 Google 页面要求完成验证就行。

  [去常见问题页看这一条](../faq.md#faq-email-recovery)

  依据：社区经验[tychozzz：手机 Gmail App 注册](https://x.com/tychozzz/status/2107085558216278199) [binghe：手机端注册 Gmail](https://x.com/binghe/status/2108769010095706252) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Google 账号安全检查](https://support.google.com/accounts/answer/46526) [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) [gkxspace：新注册 Gmail 开订阅](https://x.com/gkxspace/status/2101993381303820704) [Bobmarcio：用了几年的 Gmail 也被封](https://x.com/Bobmarcio/status/2072937314473451940)

  </details>
- <details>
  <summary>接码号、虚拟号、实体 SIM 和 eSIM 怎么选？</summary>

  建议避开接码平台和虚拟号，选支持地区实体运营商、能长期持有的号码。官方要求号码在支持地区、能收短信，不接受 VoIP、Google Voice 这类虚拟号，验证后也不能直接更换。挑卡看四点：能收短信、月租低、保号规则明确，并且能写进你的手机。实体卡和 eSIM 只是载体不同，留意部分旅行 eSIM 只有流量不能收短信。国行手机没有 eSIM 的话，可以用 eSIM 写卡工具卡。至于号码归属国要不要和 IP 一致，官方说明里没有这项要求，也没有明确证据表明一致更安全。

  [去常见问题页看这一条](../faq.md#faq-phone-type)

  依据：官方说明[Claude 手机号验证说明](https://support.claude.com/en/articles/8287232-verify-your-phone-number) [YuzuCMZ：别用公共接码](https://x.com/YuzuCMZ/status/2108827344131801401) [don\_tech1：远离接码平台](https://x.com/don_tech1/status/2108867349659177046)

  </details>
- <details>
  <summary>邮件图片和登录链接需要单独处理吗？</summary>

  这两样要分开看。外部图片可以按你的隐私习惯，在邮箱里设成加载前先询问，但别把“打开邮件就泄露真实位置”当成统一结论，Gmail 等服务本身就有图片保护机制。登录链接直接参与认证，点之前先确认是自己刚发起的登录。官方支持在别的设备上打开邮件，再输入页面显示的验证码。本站的做法是统一在电脑上登录 Claude 的那个浏览器里用，手机上收到邮件就把链接复制到这个浏览器打开，不过没有明确证据表明在手机上点会出问题。

  [去常见问题页看这一条](../faq.md#faq-mail-images)

  依据：编辑说明[Gmail 外部图片设置](https://support.google.com/mail/answer/145919) [yueluo\_jz：跨环境点击登录邮件](https://x.com/yueluo_jz/status/2106685173047886210) [suyuan1711：复制链接到登录用的浏览器](https://x.com/suyuan1711/status/2102744129235193975) [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)

  </details>
- <details>
  <summary>必须使用指纹浏览器吗？普通浏览器怎样准备？</summary>

  不用，反而更推荐平时用的普通原版浏览器配合独立个人资料（Profile）。不建议用指纹浏览器有公开依据：第一，Anthropic Trust Center 的 Subprocessors 列表包含 Sift、Arkose Labs、hCaptcha 等反欺诈与人机识别服务；第二，UC Davis 学术研究 FP-Inconsistent 表明，伪造浏览器指纹容易在软硬件属性之间暴露空间与时间不一致；第三，商业指纹识别与反欺诈厂商会直接标记指纹伪装异常。如果日常浏览器登过别的 Claude 账号、装过改指纹或拦截脚本扩展，或还有别人共用，直接新建一个原版浏览器独立个人资料即可，同时不要重登旧号关联的 Google 账号。独立个人资料只隔离账号、扩展和站点数据，不会改变公网出口。

  [去常见问题页看这一条](../faq.md#faq-browser-profile)

  依据：编辑说明[Anthropic Trust Center：Subprocessors](https://trust.anthropic.com/) [UC Davis：FP-Inconsistent 指纹一致性研究](https://arxiv.org/abs/2406.07647) [Chrome 独立个人资料](https://support.google.com/chrome/answer/2364824) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
- <details>
  <summary>独立浏览器配置和无痕模式分别隔离什么？</summary>

  长期分开用选独立个人资料，临时排查选无痕模式。独立个人资料会把账号、历史和设置长期分开存。无痕模式只适合临时测一下是不是旧站点数据影响了登录，而且打开期间照样会用临时 Cookie，也不会对网站隐藏你的网络地址。另外，关掉无痕窗口只算清了那次浏览器会话，别误以为其他客户端也都跟着退出了。

  [去常见问题页看这一条](../faq.md#faq-incognito)

  依据：技术文档[Chrome 独立个人资料](https://support.google.com/chrome/answer/2364824) [Chrome 无痕模式说明](https://support.google.com/chrome/answer/95464)

  </details>
- <details>
  <summary>定位权限、IP 定位和“位置元数据”有什么区别？</summary>

  这是三件不同的事，只有前两处能在设置里关。第一处是浏览器里的网站位置权限，把 claude.ai 设为阻止就行，也可以干脆把网站位置默认设为拒绝。第二处是 Claude 设置 → 隐私里的位置信息（Location metadata），如果不需要按位置给出的结果就直接关掉。第三处是 IP 定位，它来自你的网络出口，不受前面两处开关影响。官方帮助页写明，平台为安全和反滥用做的粗略位置判断照常进行，网络出口的位置照样看得到。

  [去常见问题页看这一条](../faq.md#faq-location)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) [Claude 位置信息说明](https://privacy.claude.com/en/articles/11186740-does-claude-use-my-location)

  </details>
- <details>
  <summary>“帮助改进 Claude”开关怎么理解？</summary>

  这个开关不防封，开不开按你自己意愿就行。它在 Claude 设置 → 隐私里，管的是你的对话能不能用来训练模型。官方说明关掉后对话保留 30 天，开着则会保留 5 年。不过被安全系统判定违规的对话，就算关了也可能进入安全审查。改完记得刷新页面，确认开关的实际状态。

  [去常见问题页看这一条](../faq.md#faq-model-training)

  依据：编辑说明[AYi 的 Claude 配置文章](https://x.com/AYi_AInotes/status/2106639522586829094) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Claude Code 数据使用](https://code.claude.com/docs/en/data-usage) [Claude 模型改进隐私设置](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)

  </details>
- <details>
  <summary>人机验证、邮箱短信验证和证件自拍验证是一回事吗？</summary>

  不是。人机挑战检查的是当前访问，邮箱和短信确认联系方式在你手里，Persona 证件和自拍才是身份核验。碰到了先保存完整提示并分清是哪一种，再去查浏览器、网络，或者准备本人有效证件。如果已经出现停用页面，那要另走账号复核流程。

  [去常见问题页看这一条](../faq.md#faq-verification-types)

  依据：编辑说明[Claude 身份验证说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude) [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) [Claude 手机号验证说明](https://support.claude.com/en/articles/8287232-verify-your-phone-number)

  </details>
- <details>
  <summary>新号要“养号”几天？老号一定更安全吗？</summary>

  不用硬“养号”，老号也不一定更安全。官方没规定新号要等几天才能订阅，也没有规定必须先用免费版、先 Pro 再升 Max 或 Ultra；有人刚注册就直接开高档套餐照样正常。网上流传的天数和顺序各不相同，当参考就行。看别人的老号案例时，要把使用方式、最近改动和观察时长一起看。

  [去常见问题页看这一条](../faq.md#faq-account-age)

  依据：社区经验[riba2534：新号直接开订阅](https://x.com/riba2534/status/2106741640367051020) [voidJan：不必硬养一周](https://x.com/voidJan/status/2107608561316692381) [xiangxiang103：别一上来用光额度](https://x.com/xiangxiang103/status/2106199734931325243) [Mileson07：养号顺序说法不一](https://x.com/Mileson07/status/2108030648070127719)

  </details>
- <details>
  <summary>官网、App Store 和 Google Play 订阅有什么区别？</summary>

  主要差在订单归谁管、能用什么支付方式，以及后面取消和退款要走哪个入口。付款前先核对商店账号和当前登录的 Claude 账号，付完把商店订单和 Claude 套餐状态都保存下来。出问题先沿原购买渠道查订单，别在另一个渠道重复购买。

  [去常见问题页看这一条](../faq.md#faq-subscription-channel)

  依据：编辑说明[Claude 退款与购买渠道](https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
- <details>
  <summary>账单地区、商店地区和网络出口是同一件事吗？</summary>

  不是。账单资料归支付服务管，应用商店地区决定商店内容和购买条件，出口 IP 只表示那次连接的公网路径。三项要分别核对，并确认满足服务支持条件，账单资料填自己真实的。注意网页改了付款资料，不代表手机商店已经跟着同步。付款时尽量让出口、发卡国、账单地址和商店地区是同一个国家，不过没有明确证据表明不一致就会封号。

  [去常见问题页看这一条](../faq.md#faq-billing-region)

  依据：编辑说明[Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996)

  </details>
- <details>
  <summary>实体卡、虚拟卡、代充和网页钱包支付，要核对什么？</summary>

  用卡前先核对五件事：卡片归属、发行方支持范围、账单资料、余额和验证能力，付完保存能对应到本人订单的凭证。别光凭虚拟卡名称或别人支付成功的经历就跳过这些核对，代充还牵扯账号和付款控制权问题。按 Stripe 官方文档机制，网页结账选 Apple Pay 或 Google Pay 依然走 Stripe 通道并受 Stripe Radar 评估，令牌化钱包仍关联卡指纹与发卡行信息；旧被封卡绑进钱包仍存在关联风险。只有手机 App Store 或 Google Play 应用内购由商店作为收款方隔离卡片信息。多账号共用支付资源的案例可以拿来对照，但不能据此推算出固定的封号数量阈值。

  [去常见问题页看这一条](../faq.md#faq-payment-method)

  依据：编辑说明[Stripe 文档：Apple Pay 与 Google Pay 支付机制](https://docs.stripe.com/payments/wallets) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [3three 的 Claude 使用自检](https://x.com/3three_AI/status/2108033973138186519)

  </details>
- <details>
  <summary>验证过身份，账号以后就安全了吗？能用接口提前查要不要 KYC 吗？</summary>

  都不是。官方说明身份验证用于确认身份与安全合规检查，通过核验并不保证账号以后不被封。按 2026 年 11 月后的社区反馈，订阅阶段触发的 Persona 核验与风控触发的 Portal 核验情况不同，不支持地区证件即便通过核验，后续仍可能停用；提交证件前请先权衡隐私成本与结果预期。至于社区流传用未公开的 kyc\_status 组织接口自查的做法，返回无需核验只表示此刻不需要，不能预测付款后是否会弹 KYC，且未公开接口随时可能变动。严禁把 Org ID、Cookie 或 sessionKey 提交给任何第三方检测站，这等同于交出账号控制权。

  [去常见问题页看这一条](../faq.md#faq-identity)

  依据：官方说明[官方身份验证说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)

  </details>
- <details>
  <summary>代注册、买号、拼车可以吗？怎样确认账号在自己手里？</summary>

  不建议，也不在本站教程范围内。官方条款不允许自动化注册和共享登录，卖家或代注册者往往仍握着邮箱、找回方式或活跃会话，随时能登录和改密码。账号要自己注册，核对好登录邮箱、当前组织和套餐，自己保存订单记录，登录链接和验证码别交给任何人。

  [去常见问题页看这一条](../faq.md#faq-account-source)

  依据：编辑说明[goan999999：停止共享、成品号不要买](https://x.com/goan999999/status/2108808846898819524) [Luca 的注册与环境排查记录](https://x.com/Luca23Max/status/2106770214809640996) [Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

  </details>
- <details>
  <summary>共享账号、一机多号和多设备登录有什么区别？</summary>

  三种情况性质不同。多设备登录是你本人在自己的电脑和手机上用同一个账号，这可以。共享账号是多人共用同一身份，拼车或交出 Cookie 都违反条款，多人协作要用 Team 成员权限；已经交出去的，先结束对方会话再改邮箱或 Google 密码。一机多号是在同一台电脑上登多个账号，换号时按第一篇「04 · 清理 Claude 本地数据」清掉 ~/.claude.json 和桌面端应用数据，避免新旧账号带着同一个设备标识（是否会因此封号没有明确证据）。个人和工作组织也可能共用同一个登录邮箱，操作前先确认当前选中的组织。

  [去常见问题页看这一条](../faq.md#faq-account-sharing)

  依据：编辑说明[Claude 官方登录说明](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account) [Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions)

  </details>
- <details>
  <summary>怎样检查陌生会话，看到陌生城市就要退出吗？</summary>

  不用光看城市名就立刻退出。去 Claude 设置的账号页翻活跃会话，把设备、浏览器和更新时间跟自己的操作对一遍。页面显示的地点只是 IP 近似定位，先结合自己的网络出口认一下。确认不是自己的会话再结束它，同时去 Google 账号或邮箱里查一遍设备和近期安全活动。

  [去常见问题页看这一条](../faq.md#faq-active-sessions)

  依据：官方说明[Claude 活跃会话管理](https://support.claude.com/en/articles/13124001-managing-your-active-sessions) [Google 账号安全检查](https://support.google.com/accounts/answer/46526)

  </details>

[更多常见问题](../faq.md)

[步骤有误或过期？去 GitHub 公开仓反馈](https://github.com/claude403-com/claude403/issues/new/choose)
