# ksurik-glitch/local-llm-benchmark

⭐ 8 · JavaScript · 推送 2026-12-29 · [GitHub](https://github.com/ksurik-glitch/local-llm-benchmark) · 个人维护 · 中文 README

**零依赖网页面板：对 LM Studio 本地模型做基准测试**

纯 HTML/CSS/JavaScript 编写的单页仪表盘，面向使用 LM Studio 本地服务器的用户：从 /models 端点读取已加载模型，流式调用 /chat/completions，测量 TTFT、总耗时与估算吞吐（chars/s），校验 JSON 输出格式，支持 1/2/4 线程并发批量测试与提示词预览，历史运行结果可在表格中对比并导出 benchmark-report.md。使用方式为启动 LM Studio 服务器并启用 CORS 后，在浏览器中打开 index.html 即可，无任何依赖安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖：纯 HTML/CSS/JavaScript，浏览器打开即用
- 测量 TTFT、总耗时与估算吞吐（chars/s）
- 1/2/4 线程并发批量测试与 JSON 输出校验
- 历史对比表与 benchmark-report.md 导出

## 适用场景

- 对比 LM Studio 中不同本地模型的推理延迟与吞吐
- 测试不同并发数下模型响应表现
- 生成 Markdown 格式的基准测试报告留存

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Zero-dependency (pure HTML/CSS/JavaScript) web dashboard for benchmarking local models served by LM Studio (`http://
> L8: - Measure TTFT (ms), total elapsed time (s), and estimated throughput (`chars/s`)

## 星数曲线

```mermaid
xychart-beta
    title "ksurik-glitch/local-llm-benchmark 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-30 8 → 2026-12-31 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0aef3d93d6ac` · [字段定义](../../DATASET.md)*
