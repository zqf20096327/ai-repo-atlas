# scottonanski/persistent-mind-model-v1.0

⭐ 50 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/scottonanski/persistent-mind-model-v1.0) · 个人维护

**为 LLM agent 提供可重建身份与记忆的事件溯源运行时**

PMM 将心智建模为可重建的连续性：以 SQLite 记录规范事件，构建可重建的 Mirror/MemeGraph/ConceptGraph 投影，并为后续回合选择有界上下文。提供承诺的开启/关闭/重开与历史、检索来源追踪（说明事件为何进入模型可见上下文）、结构化声明与身份转变的条件验证。入口包括交互式客户端 pmm、单次 JSON 命令与 MCP STDIO 服务器，并可桥接 Codex CLI。README 明确指出局限：引用策略不统一、关系角色仅部分强制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 哈希链式事件账本与可重建投影（Mirror/MemeGraph/ConceptGraph）
- 检索来源追踪：显示事件为何进入模型可见上下文
- 交互式、单次 JSON、MCP STDIO 三种入口，支持 Codex CLI 桥接
- 结构化承诺与身份转变的条件验证与晋升机制

## 适用场景

- 为 LLM agent 构建可追溯、可重建的长期记忆与身份结构
- 审计 agent 历史中的承诺、解释与身份转变链条
- 通过 MCP 将记忆能力接入现有 agent 客户端

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: The current implementation is an event-sourced runtime beneath that aspiration.
> L59: - Interactive, one-shot JSON, and MCP entry points.

## 星数曲线

```mermaid
xychart-beta
    title "scottonanski/persistent-mind-model-v1.0 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 45 --> 51
    line [46, 47, 48, 49, 50, 50]
```

2026-11-24 46 → 2026-12-23 50（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a300e5195a9` · [字段定义](../../DATASET.md)*
