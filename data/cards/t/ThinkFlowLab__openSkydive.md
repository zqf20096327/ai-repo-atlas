# ThinkFlowLab/openSkydive

⭐ 214 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护

**开源桌面智能体：语音/文本/MCP 控制电脑操作，支持任意模型**

面向 macOS、Windows 和 Linux 的免费桌面 agent：用户说或输入任务，agent 通过读取应用的无障碍树和截图，代替用户点击和输入完成操作。Agent 基于 openJiuwen 的 DeepAgent 与原生驱动构建，可在一次模型调用中执行多个步骤；支持 OpenRouter、Ollama、LM Studio 等任意模型。提供 MCP server，可被 Claude Code、Codex、Cursor 等客户端驱动。危险操作前会询问确认，支持鼠标触碰暂停。安装器未签名，Linux 仅支持 X11 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/文本输入任务，agent 读取无障碍树与截图完成点击输入
- 支持任意模型：OpenRouter、Anthropic、Ollama、LM Studio 或 OpenAI 兼容服务
- 提供 MCP server，可被 Claude Code、Codex、Cursor 等客户端驱动
- 危险操作（支付/删除/发送）前询问确认，鼠标移动即暂停

## 适用场景

- 用自然语言让 agent 代填表单、归档邮件、下载文件
- 本地模型运行，任务数据不出本机
- 通过 MCP 让 Claude Code 等客户端驱动桌面操作
- 填写报销单、同步审批数据等跨应用长流程任务

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L59: and screenshots, then clicks and types through those drivers. You pick the model.
> L141:  - **A model key.** The default model, `openrouter/anthropic/claude-haiku-5.5`, needs an OpenRouter key. Paste

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 234
    line [12, 91, 126, 142, 166, 214]
```

2026-12-17 12 → 2026-12-22 214（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f364931a68b1` · [字段定义](../../DATASET.md)*
