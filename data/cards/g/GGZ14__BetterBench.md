# GGZ14/BetterBench

⭐ 103 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/GGZ14/BetterBench) · [官网](https://discord.gg/launch80) · 个人维护

**面向 LLM 推理服务器的真实场景百分位基准测试工具**

针对 OpenAI 兼容 /v1 端点的基准测试工具：测量服务器首 token 延迟、token 流式速率与并发处理能力，覆盖代码、数学、推理、JSON、摘要、聊天等 8 类工作负载。提供单流/预填充/并发三阶段测量、配对 A/B 对比（95% 置信区间，噪声区间内拒绝判定赢家），结果写入 JSON 并生成单文件离线 HTML 报告。安装仅需 Python 3.10+、stdlib 与 numpy；被测端点支持 vLLM、llama.cpp、SGLang、TGI、Ollama、LM Studio。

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

- 配对 A/B 测试输出 95% CI，并在噪声区间内拒绝给出赢家判定
- 8 类工作负载与 prefill 2K→64K 深度扫描、并发级别扫描
- 对 thinking 模型输出推理/回答拆分与 TTFA 指标
- 每个 run 生成单文件离线 HTML 报告，支持暗色/亮色主题

## 适用场景

- 对比两个推理服务器/配置的解码吞吐差异是否显著
- 评估长上下文/RAG 场景下 prompt 处理吞吐的扩展性
- 定位并发加压下的吞吐/延迟拐点
- 本地离线浏览历史 run 的图表报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: BetterBench measures how quickly an LLM server starts answering, how smoothly it
> L4: streams tokens, and how many requests it can handle at once. It works with any

## 星数曲线

```mermaid
xychart-beta
    title "GGZ14/BetterBench 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 89 --> 104
    line [90, 92, 93, 94, 95, 96, 97, 98, 99, 102, 103]
```

2026-11-19 90 → 2026-12-18 103（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `575382d783ed` · [字段定义](../../DATASET.md)*
