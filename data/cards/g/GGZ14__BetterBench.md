# GGZ14/BetterBench

⭐ 117 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/GGZ14/BetterBench) · [官网](https://discord.gg/launch80) · 个人维护

**LLM 推理服务器的百分位性能基准工具，输出离线 HTML 报告**

面向 LLM 推理服务器的基准测试 CLI 工具：通过任意 OpenAI 兼容 /v1 端点测量首 token 时间、流式解码速率、并发吞吐等指标，覆盖代码、数学、推理、JSON、摘要等八类工作负载。核心机制包括配对 A/B 测试（95% 置信区间、噪声带内拒绝判定胜负）、prefill 深度扫描（2K→64K）、并发扫描，以及每次运行生成的单文件离线 HTML 报告。仅需 Python 3.10+ 与 numpy，以 pip 可编辑安装方式提供。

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

- 配对 A/B 测试输出 95% CI 并在噪声带内拒绝判定胜负
- 八类工作负载与 prefill（2K→64K）、并发（1→8+）扫描
- 每次运行生成单文件离线 HTML 报告与 results.json
- 支持 reasoning/answer 分离检测 TTFA 与推理占比

## 适用场景

- 部署 vLLM 或 llama.cpp 后评估其响应速度与并发承载
- 对两个推理服务器做 A/B 对比并判断差异是否超出噪声
- 测试长上下文/RAG 场景下的 prompt 处理吞吐扩展性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: BetterBench measures how quickly an LLM server starts answering, how smoothly it
> L5: **OpenAI-compatible `/v1` endpoint**, including vLLM, llama.cpp, SGLang, TGI,
> L8: Run eight workloads spanning code, file edits, math, reasoning, JSON, prose,

## 星数曲线

```mermaid
xychart-beta
    title "GGZ14/BetterBench 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 93 --> 119
    line [95, 96, 97, 98, 99, 102, 103, 106, 108, 109, 110, 111, 112, 115, 116, 117, 117]
```

2026-12-04 95 → 2027-01-02 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ca4464bc141d` · [字段定义](../../DATASET.md)*
