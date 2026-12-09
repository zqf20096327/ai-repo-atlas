# atomicstrata/atomicmemory

⭐ 445 · TypeScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/atomicstrata/atomicmemory) · [官网](https://docs.atomicstrata.ai) · 组织维护

**给 AI agent 提供可审计、可纠正的跨会话语义记忆层**

AtomicMemory 提供 agent 跨会话的持久记忆：核心引擎（Docker 部署，存储用 Postgres/pgvector）、TypeScript SDK、五个框架适配器、MCP server、CLI 与 agent host 插件。支持修正式记忆（supersede/clarify/delete 而非仅追加），抽取、嵌入、检索等环节通过 provider 边界保持模型可替换。使用方式包括托管 Hosted Cloud、本地运行开源 Core（需 Docker 与 OpenAI key），CLI 安装脚本带 SHA256 校验与可选构建来源验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI、SDK、MCP server、框架适配器、host 插件五种接入面
- 修正式记忆：支持 supersede/clarify/delete/retain 操作
- 模型无关：抽取/嵌入/重排封装在 provider 边界后
- 安装脚本含 SHA256 校验与可选 GitHub 构建来源验证

## 适用场景

- 让 agent 在多轮会话间保留并更新用户偏好与事实
- 通过 MCP 将记忆接入 cursor/claude-code/codex/opencode 等宿主
- 用 TypeScript SDK 在服务端为应用集成记忆读写
- 自托管 Core 以审计记忆的变更与检索路径

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: AtomicMemory gives agents durable context across sessions without coupling your
> L92: - **Portable** — use one memory protocol through the CLI, MCP server, SDK,
> L278: - **Core** — Docker-deployable memory backend with mutation, retrieval, and

## 星数曲线

```mermaid
xychart-beta
    title "atomicstrata/atomicmemory 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 438 --> 446
    line [440, 441, 440, 441, 440, 441, 439, 440, 439, 440, 441, 442, 444, 445, 445]
```

2026-11-10 440 → 2026-12-09 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `b240aadbe0e5` · [字段定义](../../DATASET.md)*
