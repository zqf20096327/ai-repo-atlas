# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向 LLM 服务栈的工具调用与量化保真度基准 CLI**

通过 OpenAI 兼容 /v1/chat/completions 端点及 Gemini、Anthropic 原生 API 运行 109 个确定性场景（16 类，含 40 个 Hard Mode 对抗场景），评测工具调用质量、参数精度、多步链路与错误恢复；提供 doctor 服务栈体检、KV 前缀缓存探测、SSE 缓冲检测、token 分布 KL 漂移、吞吐与投机解码测量、长上下文检索等命令。结果写入 SQLite 并生成 Markdown 报告、排行榜与 A/B 对比卡片，支持 Docker、pip 与开发检出三种运行方式。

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

- 109 个确定性场景 + 40 个 Hard Mode 对抗场景，评分含安全违规封顶机制
- doctor 命令一次完成 wire 解析、chat 模板回放、KV 缓存与 12 场景 canary 检查
- drift 命令输出 top-K forward KL/JSD 下界与可离线 diff 的 .kl.json.gz 包
- 支持 16 种服务引擎自动检测与 .env 多后端 A/B 配置

## 适用场景

- 部署 vLLM/SGLang/llama.cpp 后验证工具调用链路是否可用
- 对比不同量化版本在工具调用上的 KL 漂移
- 对推理服务做吞吐、缓存命中与长上下文回归测试

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L122: Supported serving stacks (16 engines):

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5434fb261fd6` · [字段定义](../../DATASET.md)*
