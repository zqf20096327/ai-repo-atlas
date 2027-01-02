# duozokker/hermes-agent-blood

⭐ 20 · HTML · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/duozokker/hermes-agent-blood) · 个人维护

**用 Blood 语言重写的 Hermes Agent，单二进制 CLI agent**

对 Nous Research 的 Hermes Agent 的非官方社区移植，以 Blood 语言重写为单个原生二进制，替代原版的 Python 与 Node.js 安装。状态为进行中：7,874 项上游行为中 4,879 项有测试或录制的运行佐证，未移植部分在 docs/port 中明确列出。支持聊天（流式、工具审批、/rollback 等）、多种模型接入格式、IRC/Slack/Discord 等网关、内置 dashboard、A2A server 与 cron。构建需 Blood 编译器 0.0.28 与约 6 GB 空闲内存；与原版共用 ~/.hermes 目录，旧会话需手动导出导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单文件原生二进制（64.6 MB），替代 630 MB 的 Python/Node 安装
- 支持 OpenAI-compatible、Anthropic、Responses、Bedrock、Gemini 格式与多 key fallback
- IRC/Slack/Discord/Matrix/WhatsApp 等网关端到端可用
- 工具输出中的密钥在进入模型/日志/数据库前被隐藏

## 适用场景

- 想要单二进制部署 Hermes Agent 的开发者
- 通过 CLI 与工具审批流程运行 agent 任务
- 将 agent 接入 IRC/Slack/Discord 等消息渠道

## 场景标签

 · 领域:AI Agent/开发者工具

## 证据(README 行号)

> L4: Blood. One native binary instead of a Python and Node.js install.
> L24: |**Chat**|Streaming answers, tools with approval, resume, `/rollback`, `/pause`, `/personality`, skills and plugin 
> L25: |**Models**|OpenAI-compatible, Anthropic, Responses, Bedrock and Gemini formats, retries, fallbacks, several keys p

## 星数曲线

```mermaid
xychart-beta
    title "duozokker/hermes-agent-blood 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2027-01-01 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `850a128a6cc5` · [字段定义](../../DATASET.md)*
