# eladser/mtop

⭐ 14 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/eladser/mtop) · 个人维护

**本地 LLM 终端监控器：显示模型、VRAM 与实时请求吞吐**

Go 编写的 TUI 工具，聚合本地推理服务器（Ollama、llama.cpp、LM Studio、vLLM、llama-swap、Lemonade、SGLang）的状态：已加载模型、VRAM 占用、GPU 指标及流式请求的 tok/s、首 token 时间。通过本地直通代理读取流式响应中的每请求数据，并以文字给出慢速原因（CPU offload、context 满、排队）。附 `mtop agent` 对模型做 14 个编码任务评测、`mtop compare` 对比模型速度、Prometheus /metrics 与 Grafana 面板、强制卸载模型等功能。面向本地跑 LLM 的用户，安装走 brew/scoop/winget/go install。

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

- 单终端窗口聚合多家本地推理服务器的模型、VRAM 与 GPU 状态
- 本地直通代理读取流式请求的 tok/s、首 token 时间与工具调用循环
- 按模型层级与空闲 VRAM 估算还能装下的 context 长度
- mtop agent 提供沙盒化编码任务评测并输出对比表格

## 适用场景

- 排查本地模型为什么慢（CPU offload、context 满、请求排队)
- 监控 homelab 上多台 Ollama 实例与流式请求吞吐
- 评测本地模型能否在自己的 GPU 上胜任 coding agent 任务
- 通过 Prometheus/Grafana 长期记录推理指标与能耗

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: mtop - htop for your local AI
> L9: One terminal window for whatever you're running locally (Ollama, llama.cpp, LM Studio, vLLM, llama-swap, Lemonade, S
> L39: Most local servers don't expose per-request numbers anywhere. The data only exists in the response stream as it str

## 星数曲线

```mermaid
xychart-beta
    title "eladser/mtop 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cd694884216f` · [字段定义](../../DATASET.md)*
