# RealDealCPA-VR/Iron-Jarvis

⭐ 70 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/RealDealCPA-VR/Iron-Jarvis) · [官网](https://www.realdealcpa.ai) · 组织维护

**本地优先桌面端，统一编排 AI 代理、模型、工具与机器**

一款 Windows 桌面应用，将编码代理（Claude Code、Codex、Pi、OpenCode、Grok）、本地模型、MCP 服务器与浏览器等能力整合到同一界面，提供共享的项目、记忆、权限、账号与操作记录。关键机制包括：工具白名单（未授权工具被拒绝并记录）、本地模型故障时按名拒绝而非静默切换云端 API（local_primary_policy=refuse）、代码改动只落 git 分支不自动合并、操作可撤销、上下文注入扫描。自带 Vosk 离线语音输入与内置演示模型，可完全离线使用。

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

- 以统一工作区运行 Claude Code、Codex、Pi、OpenCode、Grok，保留其原有会话与技能
- Model Team 多角色分工（lead/worker/reviewer）与 Night Shift 夜间排队任务
- 工具白名单与操作台账：每次回复注明所用模型、运行的工具与改动的文件
- Local only 模式：AI 仅在本机或自有网络运行，联网操作先询问

## 适用场景

- 在一台 PC 上集中管理多个编码代理与本地模型
- 处理涉及敏感数据的审计、财务等工作流
- 夜间批量执行编码任务并在分支上复查结果
- 通过 Telegram/Slack/邮件远程与同一记忆体系的代理对话

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Claude Code can code. Codex can code. Local models run privately on your own GPUs. MCP servers bring tools. Each on
> L16: **Iron Jarvis is the layer that makes them one system.** It gives all of them shared projects, memory, permissions,
> L91: ## 📦 Install

## 星数曲线

```mermaid
xychart-beta
    title "RealDealCPA-VR/Iron-Jarvis 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-22", "2026-11-26", "2026-11-30"]
    y-axis "stars" 63 --> 71
    line [64, 65, 64, 67, 68, 69, 70, 70]
```

2026-10-28 64 → 2026-11-30 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `23e453a6ba21` · [字段定义](../../DATASET.md)*
