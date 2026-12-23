# GGZ14/BetterBench

⭐ 110 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/GGZ14/BetterBench) · [官网](https://discord.gg/launch80) · 个人维护

**面向 LLM 推理服务器的实测百分位基准工具**

针对 OpenAI 兼容 /v1 端点的基准测试工具，测量首 token 时间、流式解码速率与并发吞吐，覆盖代码、数学、推理、JSON、摘要、聊天等八类工作负载。提供单流、prefill 深度扫描（2K→64K）与并发扫描三个可独立运行的阶段；配对 A/B 测试输出 95% 置信区间，落在噪声带内拒绝判定胜者。结果保存为 JSON，并生成单文件离线 HTML 报告。以 Python 包形式分发，需 Python 3.10+，仅依赖 stdlib 与 numpy。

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

- 配对 A/B 测试带 95% CI，噪声带内拒绝给出胜负结论
- prefill 扫描覆盖 2K→64K 输入深度，冷前缀缓存设计
- 支持投机解码场景的 update/tok-per-update 延迟指标与 reasoning/answer 拆分（TTFA）
- 每次运行生成单文件离线 HTML 报告，含逐 pass 散点与 IQR/CV

## 适用场景

- 部署 vLLM 或 llama.cpp 后测量端点的 TTFT、解码速率与并发吞吐
- 用配对 A/B 测试验证推理服务器调参或内核改动是否带来显著差异
- 生成分享用的离线 HTML 报告展示基准结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: BetterBench measures how quickly an LLM server starts answering, how smoothly it
> L5: **OpenAI-compatible `/v1` endpoint**, including vLLM, llama.cpp, SGLang, TGI,
> L22: pip install -e .          # editable install works out of the box; needs Python 3.10+, stdlib + numpy only

## 星数曲线

```mermaid
xychart-beta
    title "GGZ14/BetterBench 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 91 --> 111
    line [92, 93, 94, 95, 96, 97, 98, 99, 102, 103, 106, 108, 109, 110, 110]
```

2026-11-24 92 → 2026-12-23 110（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ac6b8fd323e` · [字段定义](../../DATASET.md)*
