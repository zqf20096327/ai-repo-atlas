# ClaudioDrews/memory-os

⭐ 1,447 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ClaudioDrews/memory-os) · 个人维护

**为 Hermes Agent 提供七层持久记忆的本地记忆系统**

围绕 Hermes Agent 构建的记忆基础设施：以 Qdrant 存储向量索引，每 10 分钟索引会话历史，维护带信任评分的结构化事实、Fabric 记忆条目、自动整理的 wiki 与创作状态块，并在会话首轮注入相关上下文；各来源设置相关性门槛，Qdrant 或嵌入端点不可用时回退到词法检索。通过 setup.sh 安装，worker 以 cron 运行，嵌入模型可本地（qwen3-embedding:0.6b）或付费 API。README 记录了自动事实提取在一次性会话中不生效、近主题阈值余量薄等已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七层记忆：事实/Fabric/wiki/会话语义检索/创作状态等
- 每 10 分钟索引会话历史并对已知格式的密钥脱敏
- 各记忆来源设置相关性门槛与词法回退
- 提供离线测试套件（333 个 unittest 用例）与回归测试记录

## 适用场景

- 让 Hermes Agent 在后续会话中回忆此前对话内容
- 本地自托管运行 agent 记忆基础设施，避免订阅与锁定
- 对注入上下文做密钥脱敏与无关内容过滤

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L10: Memory OS turns Hermes Agent into a real long-term collaborator — one that remembers your projects, your decisions,
> L12: **Memory infrastructure runs entirely on your machine. Works with any LLM provider — OpenRouter, OpenAI, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "ClaudioDrews/memory-os 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1394 --> 1451
    line [1398, 1400, 1398, 1399, 1431, 1432, 1434, 1435, 1437, 1440, 1442, 1443, 1446, 1447, 1447]
```

2026-11-24 1,398 → 2026-12-23 1,447（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `89c2a25408a4` · [字段定义](../../DATASET.md)*
