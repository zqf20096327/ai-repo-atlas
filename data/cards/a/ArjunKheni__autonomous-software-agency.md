# ArjunKheni/autonomous-software-agency

⭐ 57 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ArjunKheni/autonomous-software-agency) · [官网](https://arjunkheni.github.io/autonomous-software-agency/) · 个人维护

**给开发者的可问责自主 AI 软件代理机构，每日发布一个项目**

以组织结构运行的多代理系统：749 个专家代理分属 174 个团队，带 scorecard 问责机制——连续 2 次失败进入 probation，3 次或一次严重失败即被 fire 并由继任者接替，教训来自固定表而非模型文本。含 132 条安全规则的门控流水线、2,071 个带自测的技能、免费额度与本地 Ollama 间的故障转移。支持通过 CLI 将团队预设安装进 Claude Code 等 15 个 AI 编码工具，另提供 macOS/Windows/Linux 桌面应用与 GitHub Pages 仪表盘。README 自列局限：代理实为单流水线驱动的角色提示词，免费模型较弱时当日可能不发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三振出局问责机制：scorecard、probation、fire 与 hire，继任者继承失败教训
- 8 个提供商路由与自动故障转移，免费档与本地 Ollama 均为一等公民
- 2,071 个技能各带自测并由 CI 运行
- 团队预设可经 CLI 或桌面应用安装进 15 个 AI 编码工具

## 适用场景

- 在本地或 GitHub Actions 上以零/低成本密钥运行每日自动软件流水线
- 把现成的代理团队（web-app、mobile-app 等 7 种预设）装进自己的项目
- 通过桌面应用浏览代理层级、管理提供商并运行技能

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L49: Most "AI agent" repos are a pile of prompts. This one is a **working organisation with guard rails**:
> L120: |**Provider router**|Claude, Gemini, OpenRouter, Groq, Mistral, Cerebras, GitHub Models, Ollama with automatic fai
> L125: |**Installers**|One CLI for Claude Code, Copilot, Antigravity, Gemini CLI, OpenCode, Cursor, Aider, Windsurf, Open

## 星数曲线

```mermaid
xychart-beta
    title "ArjunKheni/autonomous-software-agency 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 59
    line [28, 39, 43, 46, 51, 52, 53, 54, 55, 57, 57]
```

2026-12-04 28 → 2026-12-24 57（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7d5b7eaeec97` · [字段定义](../../DATASET.md)*
