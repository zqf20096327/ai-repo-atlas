# SeraphimSerapis/tool-eval-bench

⭐ 450 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向 LLM 服务栈的工具调用与量化保真基准 CLI**

通过单一 CLI 对 LLM serving 栈运行 109 个确定性场景（16 类），针对 OpenAI 兼容 /v1/chat/completions 端点及原生 Gemini、Anthropic Messages API，检测工具调用质量、chat 模板、KV 前缀缓存、SSE 缓冲、token 分布 KL 漂移、吞吐与长上下文检索等。自动检测服务端身份，评分基于每场景 0/1/2 分并含安全门控，结果写入 Markdown 报告与 SQLite，提供 A/B 对比、置信区间检验、Python API 与本地 web UI。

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

- 109 个确定性场景覆盖工具选择、参数精度、多步链、拒绝与错误恢复等 16 类
- doctor/probe 子命令检测端点连通性、wire 解析、chat 模板回放与 KV prefix-cache
- drift 子命令计算 top-K forward KL、JSD 下界与 top-1 一致性，支持 .kl.json.gz 离线 diff
- compare 提供 95% CI、sign test、McNemar 检验，输出 SVG/PNG 会话与 A/B 卡片

## 适用场景

- 验证自部署 vLLM/SGLang/llama.cpp 服务栈能否正确处理工具调用
- 对比量化前后模型的 KL 漂移与吞吐变化
- 跨多次运行生成可比对的成绩排行榜与 A/B 报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L123: - **Self-hosted OpenAI-compatible (12).** vLLM, SGLang, llama.cpp, LiteLLM, Strata, TabbyAPI,
> L155: |`doctor`|Check serving-stack health and run the 12-scenario readiness canary (`--quick` skips canary)|

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 445 --> 450
    line [446, 448, 449, 449]
```

2026-12-14 446 → 2026-12-18 449（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1ef6957bc2e2` · [字段定义](../../DATASET.md)*
