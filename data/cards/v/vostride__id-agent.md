# vostride/id-agent

⭐ 85 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/vostride/id-agent) · [官网](https://vostride.com/) · 组织维护 · 中文 README

**为 AI agent 生成省 token、可读的词组 ID（UUID 替代）**

id-agent 提供 JavaScript/TypeScript 与 Python 两套实现，生成基于 4096 词表的连字符词组 ID，替代 UUID 在 prompt、工具调用、日志与内存中的使用。每个词在 o200k_base 分词器上是单一 BPE token，默认 8 词约 14 token，熵可通过词数从 12 到 192 比特配置；随机 ID 使用加密安全随机数，确定性 ID 基于 HMAC-SHA256。附带解析、校验、双向别名映射与重复检测功能，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词组 ID 每个词为 o200k_base 上单 BPE token，默认 8 词约 14 token
- 熵可配置（1-16 词，12-192 比特），基于 4096 词表
- HMAC-SHA256 确定性 ID 与加密安全随机 ID
- 提供解析、校验、别名映射与重复检测工具

## 适用场景

- 给 agent 的会话、任务、工具结果生成可读 ID
- 在 LLM 上下文中用别名映射压缩长 ID 的 token 开销
- 需要同输入生成相同 ID 的确定性标识场景

## 场景标签

 · 领域:AI agent 开发工具

## 证据(README 行号)

> L13: AI agents pass IDs through prompts, tool calls, logs, traces, and memory. UUIDs are great for databases, but they a
> L127: id-agent is implemented as first-class packages for:
> L136: id-agent uses a curated wordlist of 4096 English words, each verified as a single BPE token on the o200k_base toke

## 星数曲线

```mermaid
xychart-beta
    title "vostride/id-agent 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-23", "2026-12-02", "2026-12-03"]
    y-axis "stars" 80 --> 86
    line [81, 83, 84, 85, 85]
```

2026-10-31 81 → 2026-12-03 85（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1ce99db709f1` · [字段定义](../../DATASET.md)*
