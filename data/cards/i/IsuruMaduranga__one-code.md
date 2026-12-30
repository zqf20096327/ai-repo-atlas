# IsuruMaduranga/one-code

⭐ 86 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/IsuruMaduranga/one-code) · 个人维护

**面向开发者的开源编码代理 CLI，可自由替换模型与提供商**

基于 pi 构建的独立开源实现，将 Claude Code 的工作流（子代理、Git worktree、auto mode、plan mode、权限管理、上下文管理）置于工具层，使其适配用户自选的任意模型与提供商。直接读取现有 CLAUDE.md 与 .claude/ 配置（skills、commands、agents、权限规则、MCP），无需导入步骤；同一会话中主代理与各子代理可分别指定模型和提供商；以四个能力层级按模型调整提示与工具指引。MIT 许可，依赖 Node.js 22.19+，托管与桌面服务相关的功能不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子代理、worktree、auto/plan mode、权限管理内置于工具层，随所换模型保留
- 主代理与子代理可分别指定模型和提供商，无需路由网关
- 四个能力层级按模型调整提示与工具指引
- 直接读取 CLAUDE.md 与 .claude/ 配置，另提供独立模式读 AGENTS.md

## 适用场景

- 已有 Claude Code 配置想换用其他模型或本地模型
- 主任务用前沿模型、探索与测试用低价模型的会话内混搭
- 在 open harness 中自建扩展、主题与设置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: One Code is an independent, open-source implementation built on
> L98: - **Choose models by task.** Use Anthropic, OpenAI, Gemini, OpenRouter, or a
> L104:  Model Context Protocol (MCP) server configuration. There is no import step.

## 星数曲线

```mermaid
xychart-beta
    title "IsuruMaduranga/one-code 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-18", "2026-12-27", "2026-12-30"]
    y-axis "stars" 85 --> 89
    line [86, 87, 88, 87, 86, 86]
```

2026-12-01 86 → 2026-12-30 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e9da96920b28` · [字段定义](../../DATASET.md)*
