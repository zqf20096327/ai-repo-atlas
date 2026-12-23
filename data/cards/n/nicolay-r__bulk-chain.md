# nicolay-r/bulk-chain

⭐ 23 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/nicolay-r/bulk-chain) · [官网](https://x.com/nicolayr_/status/1847969224636961033) · 个人维护

**LLM 批量推理框架：按 CoT schema 处理大规模文本**

Python 编写的框架，用于将 Chain-of-Thought 风格的 prompt schema 应用于大规模文本集合：schema 以 JSON 声明多步 prompt 与输出变量，通过迭代器处理无限量输入上下文，输出为增强后的 JSONL 条目。LLM 访问依赖第三方 provider 托管服务，不内置模型依赖，支持自定义 venv。提供同步/异步、单条与批量 API（ask/ask_batch/stream 变体），并给出在线 demo。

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

- JSON 格式声明多步 Chain-of-Thought prompt schema
- 迭代器方式处理无限量输入上下文
- 提供 sync/async、单条与批量共 6 个 API 方法
- 无内置 LLM 依赖，可灵活自定义 venv

## 适用场景

- 对大规模文本集合按 schema 做多步抽取与标注
- 批量情感分析等结构化文本推理任务
- 构建将 LLM 推理接入第三方应用的流水线

## 场景标签

 · 领域:LLM 基础设施/推理框架

## 证据(README 行号)

> L10: A no-strings-attached **framework** for your LLM that allows applying Chain-of-Thought-alike prompt `schema` toward
> L33: To declare Chain-of-Though (CoT) schema we use `JSON` format.

## 星数曲线

```mermaid
xychart-beta
    title "nicolay-r/bulk-chain 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ee1326da1c0` · [字段定义](../../DATASET.md)*
