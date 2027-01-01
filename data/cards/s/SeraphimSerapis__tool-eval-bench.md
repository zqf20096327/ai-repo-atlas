# SeraphimSerapis/tool-eval-bench

⭐ 460 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向开发者的 LLM 推理栈工具调用基准测试 CLI**

一个针对 LLM serving 栈的确定性基准测试工具：对 OpenAI 兼容端点及原生 Gemini/Anthropic Messages API 运行 117 个工具调用场景（16 类），并提供 doctor 健康检查、KV 前缀缓存探针、SSE 缓冲检测、量化 KL 漂移测量、吞吐量与投机解码基准。评分采用确定性 mock 工具，含安全门控与可复现性指纹；结果以 Markdown 报告、SQLite、排行榜与 SVG/卡片形式输出。适合需要验证推理后端工具调用保真度的部署与评测工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 117 个确定性工具调用场景，覆盖多步链、参数精度、安全与注入等 16 类
- doctor/serving 探针：线协议解析、chat 模板回放、KV 前缀缓存与 12 场景 canary
- top-K 前向 KL 与 JSD 下界的 token 分布漂移测量及离线 pack diff
- 自动检测 16 种 serving 引擎，含 A/B 对比卡与配对统计检验

## 适用场景

- 上线前验证自托管 vLLM/SGLang/llama.cpp 端点的工具调用质量
- 对比量化前后的 KL 漂移与吞吐表现
- 对多个模型运行做参数矩阵扫描与排行榜汇总
- 长上下文 needle-in-a-haystack 有效上下文测量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 117 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 445 --> 461
    line [446, 448, 449, 450, 452, 455, 458, 459, 460, 460]
```

2026-12-14 446 → 2027-01-01 460（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0e6eb56c18ed` · [字段定义](../../DATASET.md)*
