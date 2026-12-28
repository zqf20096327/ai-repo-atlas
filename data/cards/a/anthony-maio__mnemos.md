# anthony-maio/mnemos

⭐ 33 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anthony-maio/mnemos) · [官网](https://mnemos.making-minds.ai) · 个人维护

**给编码 agent 提供本地分作用域持久记忆的 MCP 服务**

Mnemos 是面向编码 agent 的本地优先记忆层：按项目/工作区/全局分作用域隔离存储，基于单写者 SQLite WAL 服务，重启后事实可持久保留，通过 CLI 与 MCP 接口读写与检索，附带 UI 控制平面（预设、健康检查、记忆查看器、反馈记录）。五个仿生记忆模块（surprisal、mutable_rag、affective、sleep、spreading）默认关闭，声明为实验性 opt-in，作者明确表示尚无评测证明其质量优势。需要 Python 3.10+，嵌入用 FastEmbed 本地运行，认知部分可配置本地 Ollama 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 SQLite 持久存储，分作用域隔离且跨重启可复现召回
- MCP 兼容 Claude Code、Cursor、Codex 等 host，UI 引导配置
- mnemos inspect 提供召回来源与相关性解释
- 五个仿生模块默认关闭并标注为实验性

## 适用场景

- 让编码 agent 在会话间保留项目约定与环境约束
- 排查 agent 记忆为何被召回、来源是否可靠
- 在本地私有环境下运行 agent 记忆而不依赖托管服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Mnemos is a local-first memory layer for coding agents. The v1 target is straightforward:
> L25: - MCP compatibility for Claude Code, Claude Desktop, generic MCP hosts, and documented Codex setup

## 星数曲线

```mermaid
xychart-beta
    title "anthony-maio/mnemos 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-28"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 32, 33, 33]
```

2026-11-29 28 → 2026-12-28 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ede6edcd1cab` · [字段定义](../../DATASET.md)*
