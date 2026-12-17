# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI 记忆系统：零丢失存档+知识图谱+混合检索**

以 append-only 存档为核心的本地优先 AI 记忆层：对话先逐字存档且从不覆盖，记忆由存档派生，事实抽取时逐条对照原文核验、不能支持的条目排除在召回之外。提供知识图谱、ONNX 嵌入向量检索与混合检索，通过 pip 包或 MCP server 接入各类 agent 框架，支持多 agent 隔离注册。8 GB+ RAM 即可离线运行（Pi 4B、Orange Pi 5 Plus 等参考机），无云端依赖与 API key；bootstrap 脚本额外安装 Ollama 并下载嵌入与 LLM 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零丢失 append-only 存档：源文本永不覆盖或删除
- 逐条事实核验并给出不支持事实占比，排除无依据召回
- 混合检索（关键词+向量），ONNX 嵌入，支持 NPU/GPU/CPU
- 框架无关，MCP server 可选，支持多 agent 命名隔离

## 适用场景

- 为 Claude Code / Cursor 等 coding agent 接入持久长期记忆
- 离线或 air-gapped 环境下保留 agent 对话记忆
- 在树莓派、mini PC 等低配硬件上运行记忆层
- 需要可审计、可回溯源文本的记忆归档

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-17"]
    y-axis "stars" 83 --> 89
    line [85, 84, 85, 86, 87, 88, 88]
```

2026-11-18 85 → 2026-12-17 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7e625f5018d0` · [字段定义](../../DATASET.md)*
