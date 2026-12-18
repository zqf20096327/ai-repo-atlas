# nxtg-ai/forge-orchestrator

⭐ 168 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 等多 AI 编码工具在共享仓库上提供编排与文件锁**

单个 Rust 二进制实现的 MCP 服务器与 CLI，面向在共享仓库上使用多个 AI 编码工具的开发者：提供文件锁定、跨工具知识库、任务规划、漂移检测与任务看板。以 Claude Code 为主要编排对象，Codex CLI 与 Antigravity CLI（agy）作为任务运行器；12 个 MCP 工具向任意连接的 AI 客户端暴露编排状态。状态存于 .forge/ 文件目录，无守护进程、无数据库。漂移检测需配置 openai brain；v1.7.0 处于 alpha 阶段，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 文件锁定：任务声明触碰文件，重叠即拒绝 claim
- 知识库捕获决策与模式，跨工具、跨会话可搜索
- forge plan --generate 生成依赖感知的任务图
- TUI dashboard 与 headless forge run（可用于 CI）

## 适用场景

- 多个 AI 编码工具在同一仓库上避免互相覆盖改动
- 在 CI/CD 中以 headless 模式执行任务
- 跨会话沉淀项目决策与经验供任意接入工具检索

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel
> L94: |MCP server|12 tools accessible by any connected AI tool via stdio, including `forge_create_task`|

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-12-18"]
    y-axis "stars" 165 --> 169
    line [166, 167, 168, 168]
```

2026-11-19 166 → 2026-12-18 168（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0e69f1e52415` · [字段定义](../../DATASET.md)*
