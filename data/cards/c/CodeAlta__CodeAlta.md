# CodeAlta/CodeAlta

⭐ 411 · C# · BSD-2-Clause · 推送 2026-12-16 · [GitHub](https://github.com/CodeAlta/CodeAlta) · [官网](https://codealta.io) · 组织维护

**本地与分布式的 AI 编码代理工作区：统一管理会话与机器舰队**

开源 agentic 开发环境，把 AI 编码代理、代码、终端和 Git 集中在一个工作区，可在单机或跨机器（Fleet）运行会话。提供 Desktop 桌面应用、TUI、CLI 及常驻 Node/Server 组件，支持会话迁移、fork/回退、自动化触发、代码库健康审查、插件与本地统计。声明不发送使用遥测；首次启动需配置 Claude、ChatGPT、GitHub Copilot 订阅或 API key 才能使用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Desktop/TUI/CLI/Node/Server 多形态，跨 Windows、macOS、Linux
- Fleet 支持会话跨机迁移、按标签调度与端到端加密中继
- 通过 llama.cpp 在各机器安装本地模型服务器并按计划更新
- 多 provider 共享记忆与项目指令（AGENTS.md/CLAUDE.md 等）

## 适用场景

- 在同一界面管理多个 AI 编码代理的会话与任务
- 把会话派发到带 GPU 或特定环境的机器上执行
- 用本地模型作为 provider 运行代理
- 团队通过 Server 统一管理成员、预算与机器

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: CodeAlta is an open-source agentic development environment, local and distributed: AI coding agents, your code, term
> L43: For your fleet, CodeAlta Node runs sessions and automations on an always-on machine, a build machine or a cloud VM,

## 星数曲线

```mermaid
xychart-beta
    title "CodeAlta/CodeAlta 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 338 --> 412
    line [344, 347, 349, 351, 354, 359, 361, 362, 365, 367, 376, 379, 383, 385, 389, 391, 393, 395, 401, 402, 404, 406]
```

2026-11-18 344 → 2026-12-17 406（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `de905ea28c90` · [字段定义](../../DATASET.md)*
