# SeraphimSerapis/tool-eval-bench

⭐ 460 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**LLM 服务栈与工具调用能力的确定性评测 CLI**

面向 LLM serving 栈的确定性基准工具：117 个场景覆盖 16 类，测试 OpenAI 兼容端点及 Gemini、Anthropic 原生 API 的工具调用质量、参数精度、多步链与拒绝恢复；附带 doctor 健康检查、KV 前缀缓存探测、SSE 缓冲检测、token 分布 KL 漂移测量、吞吐与投机解码基准、长上下文检索与 GSM8K/MMLU-Pro 等插件评测。评分含安全封顶机制，结果写入 Markdown 与 SQLite，支持 A/B 对比、断点续跑与本地 Web UI。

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

- 117 个确定性场景覆盖工具选择、参数精度、多步链与提示注入等 16 类
- doctor/probe 探测线协议解析、聊天模板、KV 前缀缓存与 SSE 缓冲
- drift 命令测量 top-K 前向 KL/JSD 下界并支持离线 .kl.json.gz 包对比
- 支持 16 个引擎后端与参数矩阵扫描、配对 95% CI 的运行对比

## 适用场景

- 上线前验证自托管推理服务是否正确处理工具调用
- 量化模型微调前后 token 分布漂移与吞吐变化
- 多引擎 vLLM/SGLang/llama.cpp 之间的 A/B 对比与排行榜沉淀
- 多语言场景下检查模型在中/日/德/西语工具调用的语言漂移

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 117 scenarios in total across 16 categories:
> L122: Supported serving stacks (16 engines):
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 445 --> 461
    line [446, 448, 449, 450, 452, 455, 458, 459, 460, 460]
```

2026-12-14 446 → 2027-01-02 460（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cc974d6ace79` · [字段定义](../../DATASET.md)*
