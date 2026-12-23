# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向推理服务运维者的 LLM 工具调用与量化保真度基准 CLI**

针对 OpenAI 兼容 `/v1/chat/completions` 端点及原生 Gemini、Anthropic API 的确定性基准 CLI，共 109 个场景（69 个标准场景加 40 个 Hard Mode）。测量内容覆盖工具调用质量、KV 前缀缓存、SSE 缓冲、token 分布 KL 漂移、吞吐、长上下文检索与投机解码等；提供 doctor/probe 诊断、参数矩阵扫描、SQLite 结果存储、A/B 对比卡片与本地 Web UI。以 PyPI 包分发，也支持 Docker 与 uvx 免安装运行。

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

- 109 个确定性工具调用场景，含 40 个对抗性 Hard Mode 场景
- doctor/probe 命令检查端点、chat 模板、KV 前缀缓存与线格式解析
- token 分布 KL/JSD 漂移测量与离线 `.kl.json.gz` 对比
- 自动检测 15 种推理引擎，支持 Markdown/JSON 报告与 A/B 卡片

## 适用场景

- 部署前验证推理服务栈是否正确处理工具调用
- 对比量化前后模型的 KL 漂移与吞吐表现
- 跨模型/跨引擎跑排行榜并生成 A/B 对比报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep
> L122: Supported serving stacks (15 engines):

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 445 --> 459
    line [446, 448, 449, 450, 452, 455, 458, 458]
```

2026-12-14 446 → 2026-12-23 458（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dc836849cb3d` · [字段定义](../../DATASET.md)*
