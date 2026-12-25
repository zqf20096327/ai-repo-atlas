# oxmumu3/dot-memory

⭐ 8 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/oxmumu3/dot-memory) · [官网](https://www.npmjs.com/package/@oxmumu3/dot-memory) · 个人维护 · 中文 README

**为多本机 AI Agent 提供跨端共享本地记忆总线的插件**

以 DSH 插件 + stdio MCP 形式运行的本地共享记忆总线：各 Agent 的 Stop Hook 自动将工作进展写入共享 JSONL 交接流，任意客户端通过 7 个 MCP 工具检索其他工具的产出与实体档案。数据为本机 Markdown/JSONL 文件，含 4KB 活体记忆预算、Dreaming 代谢引擎、quotedIn 逐字引用核验与写入前自动备份，零向量库、零 Docker、不改动用户规则文件。提供 npx CLI 供脚本环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop Hook 自动写入（0 Token）+ stdio MCP 主动检索的双向记忆机制
- 接入 DeepSeek Harness、Antigravity、Claude Code、Codex、Cursor 等 7 类本机客户端
- quotedIn 逐字引用校验拒绝未经核验的内容；写入外部配置前自动备份
- 100% 本机 Markdown/JSONL 存储，零向量库、零 Docker 依赖

## 适用场景

- 让多个本机 AI 编码 Agent 共享彼此的工作进展与交接记录
- 为 Agent 维护随时间更新的实体档案与项目 Wiki
- 在脚本或无界面环境下用 CLI 查询 Agent 连接状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **跨 DeepSeek Harness、Antigravity、Claude Code、Codex、Hermes Agent、WorkBuddy 与 Cursor 的本地共享记忆总线：4KB 原话实证活体记忆、零向量实体 Wik
> L18: 1. **不是改各家规则 MD 催模型自觉，而是硬接入 `Stop Hook + MCP`**：
> L20:  - **主动读（按需查）**：通过标准 `stdio MCP` 暴露 7 个工具，让任意客户端随时检索其他工具刚完成的工作与实体档案。

## 星数曲线

```mermaid
xychart-beta
    title "oxmumu3/dot-memory 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-20", "2026-12-25"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-05 6 → 2026-12-25 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `006fa7e25b7a` · [字段定义](../../DATASET.md)*
