# graphsignal/graphsignal

⭐ 279 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/graphsignal/graphsignal) · [官网](https://graphsignal.com) · 组织维护

**面向 AI agents 的 GPU 推理性能分析器，本地输出指标供 agent 读取优化**

以旁路进程观测推理引擎或任意 GPU 应用：通过 CUPTI/ROCm 注入采集 kernel、CUDA graph、memcpy/同步的累计耗时，经 NVML/AMD SMI 读取 GPU 利用率、显存、功耗、温度与 XID/ECC 错误，并从 Prometheus 端点导入 vLLM、SGLang、TensorRT-LLM、Ollama、llama.cpp 的引擎指标。所有数据经本地 /signals（JSON）与 /metrics（Prometheus 格式）端点暴露，供 AI agent 轮询读取并循环修改参数或代码再测量；附带 top 风格终端视图 graphsignal-top 与可内嵌的 C++ 探针头文件。分析器完全本地运行，监听 127.0.0.1，不外发数据除非主动接入生产反馈回路。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 CUPTI/ROCm 注入采集每 kernel/CUDA graph/memcpy 耗时与传输字节计数
- 本地 /signals JSON 与 /metrics Prometheus 端点，供 agent 与 Prometheus/Grafana 消费
- graphsignal-run 包装任意启动命令，graphsignal-top 提供终端实时视图
- 可 vendor 的 C++ 探针头文件（Apache-2.0、无依赖），支持从 CUDA/HIP kernel 内记录

## 适用场景

- 让 AI agent 对 vLLM/SGLang 服务执行基准-剖析-调参的优化循环
- 排查推理服务中 kernel、传输或同步的耗时热点与 GPU 节流
- 将 GPU 与引擎指标接入现有 Prometheus/Grafana 监控栈
- 在 C++/CUDA 代码中手动埋点记录操作耗时

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Graphsignal is a GPU profiler for AI agents to autonomously optimize inference performance across models, engines, a
> L9: * Inference engine metrics imported from Prometheus endpoints (vLLM, SGLang, TensorRT-LLM, Ollama, llama.cpp).
> L11: * Local `/signals` HTTP endpoint serving metric statistics, recent errors, and resources as JSON, and `/metrics` se

## 星数曲线

```mermaid
xychart-beta
    title "graphsignal/graphsignal 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-12", "2026-12-23"]
    y-axis "stars" 276 --> 280
    line [277, 278, 279, 279]
```

2026-11-24 277 → 2026-12-23 279（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f3ab1f2b7079` · [字段定义](../../DATASET.md)*
