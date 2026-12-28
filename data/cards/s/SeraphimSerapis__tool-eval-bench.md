# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向自托管/托管 LLM 服务栈的工具调用与量化评测 CLI**

以 CLI 与 Python 库形式提供的 LLM 服务评测基准：共 115 个场景（69 个标准确定性场景 + 46 个 Hard Mode 场景），面向 OpenAI 兼容 /v1/chat/completions 端点及原生 Gemini、Anthropic Messages API。使用确定性 mock 工具观察工具选择、参数精度、多步链与恢复能力；附带 doctor 服务栈诊断、KV 前缀缓存探测、top-K 前向 KL/JSD 漂移测量、吞吐与长上下文检索插件、参数矩阵扫描，结果写入 SQLite 并支持 A/B 对比与排行榜导出。评分安全违规设上限。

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

- 115 个确定性工具调用场景 + 46 个 Hard Mode 对抗场景
- doctor 命令检查线协议解析、chat template、KV 缓存并跑 12 场景 canary
- token 分布 KL 漂移测量与可移植 .kl.json.gz 包离线 diff
- 支持 16 个服务引擎的自动识别与 A/B 对比报告（配对 95% CI、McNemar 检验）

## 适用场景

- 部署 vLLM/SGLang/llama.cpp 前验证服务栈的工具调用行为
- 量化模型上线前测量 KL 漂移与吞吐
- 对不同后端或温度参数做可复现的 A/B 对比
- 排查 unparsed tool call、重复循环等基础设施故障

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 115 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28"]
    y-axis "stars" 445 --> 459
    line [446, 448, 449, 450, 452, 455, 458, 458]
```

2026-12-14 446 → 2026-12-28 458（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8d0b674045a7` · [字段定义](../../DATASET.md)*
