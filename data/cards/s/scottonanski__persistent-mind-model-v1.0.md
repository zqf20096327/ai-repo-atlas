# scottonanski/persistent-mind-model-v1.0

⭐ 47 · Python · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/scottonanski/persistent-mind-model-v1.0) · 个人维护

**为 AI 系统提供可重建的身份、记忆与承诺的事件溯源运行时**

Persistent Mind Model 是一个事件溯源运行时：将模型与用户的交互记录为带哈希链接的规范事件（SQLite 存储），据此确定性重建 Mirror、MemeGraph、ConceptGraph 投影，并在后续回合中选择有界上下文，实现可追溯的身份、记忆、反思与承诺结构。提供交互式客户端、一次性 JSON 命令与 MCP STDIO 服务器三种入口，可通过 Ollama 或 OpenAI 模型驱动。README 同时声明其局限：不证明系统具有意识，引用策略不完全统一、关系角色仅部分强制。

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

- 哈希链接事件账本与确定性可重建投影（Mirror/MemeGraph/ConceptGraph）
- 检索溯源：显示事件为何进入模型可见上下文
- 结构化承诺的开启/关闭/重开与 episode 历史
- 交互式、一次性 JSON 与 MCP 三种入口

## 适用场景

- 为 agent 搭建可审计的长期记忆与身份连续性结构
- 通过 MCP 让 Codex CLI 读取事件历史或执行记录回合
- 导出会话与遥测数据做事后审查

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: The current implementation is an event-sourced runtime beneath that aspiration.
> L22: It records canonical events in SQLite, rebuilds deterministic projections, and
> L55: - Interactive, one-shot JSON, and MCP entry points.

## 星数曲线

```mermaid
xychart-beta
    title "scottonanski/persistent-mind-model-v1.0 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-25", "2026-12-01"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-10-29 46 → 2026-12-01 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e6d4f9af6760` · [字段定义](../../DATASET.md)*
