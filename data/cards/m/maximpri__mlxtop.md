# maximpri/mlxtop

⭐ 159 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控 TUI：定位内存/分页/GPU 瓶颈**

用 Rust 编写的终端监控工具，读取 17 个本地推理引擎（如 Ollama、llama.cpp、vLLM、LM Studio、oMLX）的进程与本地 API，将内存压力、压缩、分页、GPU 读数与引擎自身的 tokens/s、prefill 进度、队列、缓存复用并列展示，并给出单行健康判定。跨 macOS（Apple Silicon）、Linux（NVIDIA/AMD）与 Windows，单二进制免 sudo，只读且不上传数据；限制包括 GPU 读数为整机粒度、一次只监控一台服务器。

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

- 自动检测并读取 17 个推理引擎的本地 API 与进程
- 内存/分页/GPU 读数与 tokens/s、队列、缓存并列展示
- 单行健康判定（如 heavy paging、heat throttling）
- JSON 流输出与 Prometheus /metrics 端点，支持脚本化

## 适用场景

- 本地模型变慢时区分是机器瓶颈还是引擎问题
- 监控 Ollama/vLLM 等服务器的吞吐与队列状态
- 通过 SSH 或脚本采集推理性能 JSON 报告

## 场景标签

 · 领域:LLM 基础设施/监控

## 证据(README 行号)

> L3: **The `top` for local LLMs, on macOS, Linux and Windows, for 17 inference engines.**
> L18: a Mac tool for MLX, hence the name, and now reads 17 inference engines, among
> L129: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 133 --> 161
    line [141, 142, 135, 147, 149, 150, 151, 152, 153, 155, 156, 157, 159, 159]
```

2026-11-01 141 → 2026-12-04 159（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `49f72d979075` · [字段定义](../../DATASET.md)*
