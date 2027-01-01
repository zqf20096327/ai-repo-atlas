# anthonystaiger8-bit/memory-model

⭐ 11 · Python · 推送 2026-11-24 · [GitHub](https://github.com/anthonystaiger8-bit/memory-model) · [官网](https://anthonystaiger8-bit.github.io/memory-model-demo/) · 个人维护

**为 AI 助手设计的分层记忆架构：压缩保存要点、按时遗忘**

面向 AI 助手的记忆架构项目，提出将长期事实与会话上下文分离（MLP/MCP）、按时间窗口在用户不使用时段自动整理记忆、按人物>项目>工具>噪声的层级判定重要性，并在上下文饱和时以内部压缩语言 AEIL 与隐形 Bypass 用密集摘要延续新会话。README 附带无需 API key 的交互式演示和计算消息间隔的时钟验证脚本 src/relogio.py，完整文档在 docs/README-completo.md。以 CC BY NC 4.0 许可发布，由个人开发者维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 短期记忆 MCP 与长期记忆 MLP 分离的上下文管理
- 消息级时间戳与时间窗口整理机制
- 上下文饱和时的隐形 Bypass 密集摘要续接
- 无需 API key 的交互式演示与可运行的时钟验证脚本

## 适用场景

- 为聊天助手设计跨会话的长期记忆方案
- 控制长对话中的 token 消耗与上下文膨胀
- 让助手感知用户两次对话之间的真实时间间隔

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Uma arquitetura de memória para assistentes de IA que guarda o essencial e sabe o que esquecer.
> L21: - **Memória de Curto Prazo (MCP)** e **Memória de Longo Prazo (MLP)**: contexto da sessão separado dos fatos persis
> L25: - **Bypass invisível**: ao saturar o contexto, uma nova sessão continua a anterior com um resumo denso.

## 星数曲线

```mermaid
xychart-beta
    title "anthonystaiger8-bit/memory-model 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-24 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cb8737513103` · [字段定义](../../DATASET.md)*
