# algoprog/hydor

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/algoprog/hydor) · [官网](https://hydor.app) · 组织维护

**给 AI agent 用户的统一工作区：多 agent 协作与共享记忆**

开源 AI 工作区，把 Claude Code、Codex、Gemini CLI 等多个 agent 程序与任意模型接入同一桌面应用，提供跨 agent 的统一记忆、带检查的目标循环、定时任务、46 个内置应用与用户自建应用，回答以图表、表格等 UI 呈现。支持 Mac/Windows/Linux 安装包与 Docker 运行，无遥测，可导入 ChatGPT/Claude 的既有记忆与会话。依赖用户已有的各家订阅计划或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个官方 agent 程序（Claude Code、Codex 等）在已有订阅计划内运行
- 所有 agent 共享的统一记忆，可读、编辑、撤销并可导入 ChatGPT/Claude 记忆
- 本地模型经 Ollama/vLLM/llama.cpp 运行，Confidential 会话仅用本机模型
- 多账号登录与用量限额自动切换，定时任务与手机端通知审批

## 适用场景

- 让不同 agent 在同一项目里协作并共享文件与决策记录
- 用量限额耗尽时自动切换到另一账号继续会话
- 设定可通过/失败标准，让 agent 反复迭代直到检查通过
- 在手机上审批 agent 的命令与接收定时任务结果

## 场景标签

`Agent 记忆` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The open-source AI workspace
> L11:  Works with: Claude Code · Codex · Gemini CLI · Antigravity CLI · Kimi CLI · Grok Build · OpenRouter · Ollama · vLL
> L27:  232 answer UIs · 46 ready-made apps · 70+ skills · 8 languages · zero telemetry

## 星数曲线

```mermaid
xychart-beta
    title "algoprog/hydor 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 21
    line [3, 10, 14, 15, 17, 18, 20, 20]
```

2026-12-09 3 → 2026-12-26 20（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `933c4ed082da` · [字段定义](../../DATASET.md)*
