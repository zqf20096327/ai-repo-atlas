# IsuruMaduranga/one-code

⭐ 86 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/IsuruMaduranga/one-code) · 个人维护

**开源的 Claude Code 工作流实现，模型槽开放可接任意模型**

基于 pi 构建的独立开源终端编程代理，复刻 Claude Code 的工作流：子代理、Git worktree、auto mode、plan mode、权限管理与上下文管理都在 harness 层实现，可直接读取既有 CLAUDE.md、skills、commands、agents 与权限配置，无需导入步骤。核心机制是模型槽开放：主代理与各子代理可分别指定模型与提供商，会话中途切换模型；四个能力层级按模型调整提示词与工具指引；自建两阶段分类器使 auto mode 在任意提供商上可用。依赖 Node.js 22.19+，MIT 许可，托管/桌面服务相关功能不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主代理与每个子代理可各自指定模型与提供商，会话中途切换模型
- 直接读取 CLAUDE.md、.claude/ 配置、MCP 服务器与插件配置，无导入步骤
- 四个能力层级按模型调整提示词，本地小模型获得更明确的指令
- 自建两阶段分类器实现 auto mode，附 /sandbox 命令沙箱（macOS/Linux/WSL2）

## 适用场景

- 在终端里用自选模型（含本地模型）运行 Claude Code 风格的编程工作流
- 主任务用前沿模型、探索和测试委托给便宜模型的混合编排
- 沿用已有 Claude Code 配置直接迁移到开源实现
- 需要命令沙箱与权限规则控制代理执行的项目开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Claude Code with the model slot left open. The full workflow, open source, on any model or provider.**
> L18: One Code is an independent, open-source implementation built on
> L94: - **Choose models by task.** Use Anthropic, OpenAI, Gemini, OpenRouter, or a
> L103: - **Extend the harness.** One Code is a

## 星数曲线

```mermaid
xychart-beta
    title "IsuruMaduranga/one-code 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 47 --> 89
    line [50, 51, 52, 53, 66, 79, 80, 81, 84, 86, 86]
```

2026-11-08 50 → 2026-11-29 86（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b3bfa5b7e5e3` · [字段定义](../../DATASET.md)*
