# upstash/box

⭐ 47 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/upstash/box) · [官网](https://upstash.com/docs/box) · 组织维护

**面向开发者的 Upstash Box 沙箱 AI 编码代理 SDK 与 CLI**

为 Upstash Box 沙箱化 AI 编码代理服务提供 TypeScript SDK、Python SDK 和 REPL 优先的 CLI 三种接入方式，支持流式输出、结构化输出、文件 I/O、git 操作与快照。仓库为 pnpm workspace 结构，TS 与 Python SDK 独立版本发布（npm 与 PyPI），通过 Changesets 与 OIDC Trusted Publishing 自动化发布流程；测试分为单元与集成两套，集成测试需设置 API 环境变量。要求 Node.js >= 18 与 Python >= 3.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript SDK、Python SDK（sync+async）、CLI 三种接入方式
- 支持流式输出、结构化输出、文件 I/O、git 与快照
- npm 与 PyPI 独立版本发布，基于 OIDC 的自动化发布工作流
- 单元/集成测试分离，集成测试以 API key 为门控

## 适用场景

- 在自己的应用中以编程方式调用沙箱化 AI 编码代理
- 通过 CLI 以终端交互（REPL）方式使用 Box 代理
- 为代理任务管理沙箱内的文件、git 与快照

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: TypeScript SDK, Python SDK, and CLI for Upstash Box — sandboxed AI coding agents with streaming, structured output, 
> L9: |`@upstash/box`|TypeScript SDK — programmatic access to the Box API|
> L11: |`@upstash/box-cli`|CLI — REPL-first terminal interface wrapping the SDK|

## 星数曲线

```mermaid
xychart-beta
    title "upstash/box 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-20", "2027-01-01"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-12-03 46 → 2027-01-01 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `092167710603` · [字段定义](../../DATASET.md)*
