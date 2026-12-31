# polka-codes/polka-codes

⭐ 16 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/polka-codes/polka-codes) · [官网](https://polka.codes) · 组织维护

**给开发者的命令行 AI 编码助手框架：规划、生成、审查、修复代码**

基于 TypeScript 的 AI 编码助手，以 CLI 为主要形态：通过 plan/code/fix/review/commit/pr 等命令覆盖任务规划、代码生成、自动修复失败测试、PR 与本地变更审查、提交信息与 PR 生成等环节；采用多 Agent 协作架构（Architect、Coder 等），支持自定义 TypeScript 脚本与 YAML 工作流、MCP 工具消费与对外暴露、GitHub Actions 集成（含 OIDC 认证的 runner 服务）。项目处于活跃开发期，声明尽量保持向后兼容；开发需 Bun 1.5.0+，打包后的 CLI 需 Node.js 24.15+/26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- plan/code/fix/review/commit/pr 等命令覆盖开发工作流
- 多 Agent 系统（Architect、Coder 等）协作处理复杂任务
- 支持消费外部 MCP 服务器工具，并可将自身工作流以 MCP server 暴露给 Claude Code
- 支持 Anthropic、Google Vertex、DeepSeek、OpenAI、OpenRouter、Ollama 等多个 AI 提供方

## 适用场景

- 在终端用自然语言描述任务，生成实现计划并落地代码
- 对 PR 或本地变更做 AI 审查并自动应用修复
- 在 GitHub Actions 中通过 mention 触发 PR/issue 处理
- 通过 MCP 将自有工具接入 agent 工作流

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Polka Codes is a powerful TypeScript-based AI coding assistant framework that helps developers with task planning, 
> L30: - 🤖 **Multiple AI Providers**: Anthropic Claude, Google Vertex, DeepSeek, OpenAI, OpenRouter, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "polka-codes/polka-codes 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3eb6b8d26719` · [字段定义](../../DATASET.md)*
