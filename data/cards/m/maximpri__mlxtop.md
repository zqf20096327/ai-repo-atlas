# maximpri/mlxtop

⭐ 169 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：诊断慢在内存/GPU/分页**

面向本地推理引擎的终端监控程序，读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个引擎的本地 API，将内存、分页、GPU 负载与引擎自身的 tokens/s 并排展示，并给出一条判断慢因的结论。提供 Advisor 视图按量化/上下文/KV cache 组合给出适配建议；对不输出实时指标的引擎提供本机代理模式转发请求并计数。单二进制、无需 sudo，支持 macOS/Linux/Windows，Homebrew、安装脚本、dmg 或 Rust 源码编译获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 17 个本地推理引擎的本地 API 并按引擎列出可读指标
- Advisor 视图给出量化×上下文×KV cache 的适配表与实时调参
- 代理模式为静默引擎补齐 tokens/s、队列与缓存复用计数
- 单二进制，无需 sudo，提示词留在本机

## 适用场景

- 诊断本地模型生成慢是内存不足、系统换页还是 GPU 达限
- 在加载模型前评估哪种量化与上下文组合能放进显存/内存
- 通过代理模式观察 agent 多请求共享模型时的各自速度
- 确认 KV cache 前缀复用是否生效

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L183: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 155 --> 170
    line [156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-27 156 → 2026-12-26 169（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b867af9f8af0` · [字段定义](../../DATASET.md)*
