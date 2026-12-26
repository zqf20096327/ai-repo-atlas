# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**LLM 服务栈工具调用与量化保真的确定性评测 CLI**

面向 LLM 服务栈的确定性评测工具：通过 111 个场景（16 类）测试 OpenAI 兼容端点及 Gemini/Anthropic 原生 API 的工具调用质量，附 doctor 健康检查、KV 前缀缓存探测、SSE 缓冲检测、token 分布 KL 漂移、吞吐与投机解码基准、长上下文检索等。场景使用带噪声的确定性 mock 工具而非真实环境。结果写入 SQLite 与 Markdown 报告，提供排行榜、A/B 对比卡片与本地 web UI，支持 Python API 调用。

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

- 111 个确定性场景评测工具调用，含 42 个 Hard Mode 对抗场景
- doctor 命令检查 wire 解析、chat 模板、KV 缓存并跑 12 场景 canary
- top-K forward KL/JSD 量化漂移测量与 .kl.json.gz 离线 diff
- 支持 16 个引擎自动检测，参数矩阵 sweep 与安全封顶评分

## 适用场景

- 部署 vLLM/SGLang 服务后验证工具调用是否被正确解析
- 量化前后对比 token 分布漂移与吞吐变化
- 多模型 A/B 跑分并生成对比卡片与排行榜

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 111 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 445 --> 459
    line [446, 448, 449, 450, 452, 455, 458, 458]
```

2026-12-14 446 → 2026-12-26 458（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f7fc26a29ea6` · [字段定义](../../DATASET.md)*
