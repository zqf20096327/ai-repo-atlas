# BradPerbs/acestes-agent

⭐ 86 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/BradPerbs/acestes-agent) · [官网](https://tryacestes.com) · 个人维护

**聚合本地已装编码 Agent 的多机器人桌面工作台**

基于 CloudTerm fork 的桌面工作台（fair-code 许可），把用户机器上已安装并登录的多个编码 Agent（Claude Code、Codex、Cursor、Grok、Qwen Code 等）置于统一界面与审批流程之后。提供多机器人群聊、任务看板与依赖链、后台并行工作区、计算机使用与浏览器自动化、SSH/SFTP 终端、持久向量记忆、188+ 连接器与 MCP 注册表检索、Telegram/Discord 等远程通道。需至少一个已安装运行时；Desktop 免费使用自带订阅/API key，另有托管云版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一驱动多个已装编码 Agent（多账号、用量计量、统一审批流）
- 多机器人群聊与任务依赖链（@提及、移交、create_plan）
- 本地 Docker 沙箱及 Spaceyard/Microsandbox/Judge0/Wasmer 四种沙箱集成
- 远程通道（Telegram/Discord/Slack/Matrix）与 Tailscale/LAN 多机 fleet 分发

## 适用场景

- 在同一个桌面界面里使用多个已订阅的编码 Agent 并统一审批命令
- 让多个专门化 Agent 在群聊中协作完成调查、修复与验证
- 从手机通过 Telegram/Discord 审批和查看桌面 Agent 的任务状态

## 场景标签

`编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An agentic desktop workspace for code, servers, multi-bot teamwork, computer use, and IT operations.
> L150: Acestes drives the coding agents already installed and signed in on your machine, keeping their native tools behin
> L167: |Ollama and local models &nbsp;&nbsp;**Local models**|LM Studio, Ollama, vLLM, or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "BradPerbs/acestes-agent 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 80 --> 87
    line [81, 82, 81, 83, 84, 85, 86, 85, 86, 86]
```

2026-12-12 81 → 2027-01-02 86（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9ae68b71f838` · [字段定义](../../DATASET.md)*
