# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI agent 记忆系统：零丢失存档+知识图谱+混合检索**

面向本地/边缘设备的 agent 长期记忆层：所有对话先写入 append-only 存档（不覆盖不删除），记忆由存档派生；每条抽取事实经校验器对照原文，无法支撑的事实被排除在召回外。提供知识图谱、ONNX 嵌入与混合检索， nightly cron 做归档压缩与目录更新。可在 8GB+ RAM 的 Pi 4B、mini PC、笔记本上离线运行，零云依赖、零 API key；通过 MCP server 或 Python API 接入多种 agent 框架，安装脚本自动按检测到的硬件下载模型（RK3588 用 NPU 模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零丢失 append-only 存档，源文本逐字节保留
- 逐事实校验并报告不可支撑比例，排除不可支撑召回
- LongMemEval-S Recall@5 97.0%，在 Orange Pi 5 Plus 16GB 参考机型上测得
- 框架无关接入：MCP server、agent 规则块、Python API（Archive/KnowledgeGraph/VectorMemory）

## 适用场景

- 让本地运行的 coding agent 拥有可审计的长期记忆
- 离线/隔离环境下为 agent 存储对话与事实
- 在树莓派等低配设备上运行记忆系统而不依赖云端 API

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L53: **Memory modes and tool names.** `taosmd.agent_rules(mode=...)` takes `mode` in `None` (the block above), `"taosmd"
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-22"]
    y-axis "stars" 83 --> 89
    line [84, 85, 86, 87, 88, 88]
```

2026-11-23 84 → 2026-12-22 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `66c56a78c154` · [字段定义](../../DATASET.md)*
