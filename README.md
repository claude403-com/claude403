# Claude403（claude403.com）

整理 Claude 网络配置、账号准备与异常排查教程，附可直接装进 Codex、Claude Code 等本地 Agent 的「焚决」Skill。全部内容单向同步自 [claude403.com](https://claude403.com)。

## 一键安装焚决 Skill

```bash
npx skills add claude403-com/claude403
```

支持 Codex、Claude Code、Cursor 等兼容 Agent Skills 的本地工具。装完后重启工具，说「帮我按焚决配好」或调用 `claude403-fenjue`。也可以到 [焚决 Skill 页](https://claude403.com/skill/) 下载 ZIP。

## 远程只读 MCP 接口（免登录）

提供免登录、只读的 Streamable HTTP（JSON-RPC 2.0）端点：`https://claude403.com/api/mcp`（无需注册账号或申请密钥）。连进 Claude Code、Codex、Cursor 等客户端后，可实时查询本站教程、FAQ、封号提示、近期动态与公开脱敏案例。

**Claude Code**

```bash
claude mcp add --transport http claude403 https://claude403.com/api/mcp
```

**Codex**

```bash
codex mcp add claude403 --url https://claude403.com/api/mcp
```

**Cursor / 通用客户端（JSON 配置）**

```json
{
  "mcpServers": {
    "claude403": {
      "url": "https://claude403.com/api/mcp"
    }
  }
}
```

提供 5 个只读工具：

- `search_faq`：按关键词或分组检索常见问题短答及文档链接
- `read_guide_section`：读取 7 篇教程与提示说明的目录或单节正文
- `lookup_notice`：按错误码或提示关键词查询含义、排查步骤与官方链接
- `latest_signals`：查询近期动态脉搏与官方时间线最新公告
- `search_cases`：按公开筛选维度查询脱敏案例样本与站内链接

完整接入说明见 [远程只读 MCP 接口说明](https://claude403.com/skill/#remote-mcp)。

## 网站在线工具

- [出口检测](https://claude403.com/check/)（IP、DNS、WebRTC、IPv6、时区和语言自检）
- [公开案例库](https://claude403.com/cases/)（按环境与处理结果筛选真实公开记录）
- [在线版焚决教程](https://claude403.com/guide/)（替换参数后可一键复制）
- [AI 完整摘要 (/llms-full.txt)](https://claude403.com/llms-full.txt)（与 [入口索引 (/llms.txt)](https://claude403.com/llms.txt) 配合，单文件汇总教程要点、FAQ 与时间线，供 AI 工具直接读取）

## 仓库目录

| 路径 | 内容 |
| --- | --- |
| [skills/claude403-fenjue/](skills/claude403-fenjue/) | 焚决 Agent Skill，包含 `SKILL.md`、`agents/openai.yaml` 和 7 篇 `references/` |
| [docs/guides/](docs/guides/) | 焚决 7 篇完整配置教程和《看懂封号提示》，从[总览](docs/guides/README.md)开始 |
| [docs/faq.md](docs/faq.md) | 常见问题，分 10 组，附依据和出处 |
| [docs/timeline.md](docs/timeline.md) | 官方政策与账号事件时间线，附社区佐证和口径边界 |

## 社区协作

通过 [GitHub Issue 模板](https://github.com/claude403-com/claude403/issues/new/choose)上报集中异常、投稿个人案例或申诉结果、纠正教程或数据说明、反馈 Skill 执行问题。投稿前请读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 口径与免责

教程和常见问题会标明依据是官方说明、技术文档还是公开经验。未经证实的说法不写成确定因果。案例和比例只反映主动分享的样本，不代表封号概率。本站不提供账号代办、造假或绕过身份验证的方法。

## 开源协议

`docs/` 下的教程、FAQ 和时间线采用 [CC BY-SA 4.0](LICENSE)。转载和二次整理需署名 `claude403.com`，并按相同协议共享。`skills/` 下的 Agent Skill 采用 [MIT](skills/LICENSE)。
