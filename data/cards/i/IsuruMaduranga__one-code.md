# IsuruMaduranga/one-code

⭐ 87 · TypeScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/IsuruMaduranga/one-code) · 个人维护

**开源终端编码代理：复现 Claude Code 工作流且模型槽开放**

基于 pi 构建的独立开源终端编码代理，将 Claude Code 的工作流（子代理、Git worktree、auto/plan 模式、权限管理、上下文管理）实现在 harness 中，模型可自选。支持会话中切换模型、主代理与各子代理分别指定模型与提供商、读取既有 CLAUDE.md 与 .claude/ 配置而无需导入、按四档能力层级调整提示词。依赖 Claude Code 托管或桌面服务的功能不在范围内。MIT 许可，模型使用费用由提供商收取。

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

- 主代理与子代理可分别指定模型和提供商，会话中可用 /model 切换
- 直接读取 CLAUDE.md、.claude/ 配置与 MCP 服务器配置，无导入步骤
- 四档能力层级按模型调整提示与工具指引
- 自带两阶段分类器使 auto mode 在任意提供商上可用，并提供 /sandbox 命令沙箱

## 适用场景

- 在终端用非 Anthropic 模型运行 Claude Code 式的编码工作流
- 同一会话中让前沿模型做主任务、低价模型做探索与测试
- 复用已有 CLAUDE.md、skills、agents、权限规则配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: One Code rebuilds the Claude Code workflow around the model you choose.
> L18: One Code is an independent, open-source implementation built on
> L94: - **Choose models by task.** Use Anthropic, OpenAI, Gemini, OpenRouter, or a

## 星数曲线

```mermaid
xychart-beta
    title "IsuruMaduranga/one-code 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 47 --> 90
    line [50, 51, 52, 53, 66, 79, 80, 81, 84, 86, 87, 87]
```

2026-11-08 50 → 2026-12-06 87（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `270effd7b728` · [字段定义](../../DATASET.md)*
