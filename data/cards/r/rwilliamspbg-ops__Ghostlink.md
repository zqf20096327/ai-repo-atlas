# rwilliamspbg-ops/Ghostlink

⭐ 88 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/rwilliamspbg-ops/Ghostlink) · [官网](https://rwilliamspbg-ops.github.io/Ghostlink/) · 个人维护

**局域网异构机器组成分布式 LLM 推理集群，提供 OpenAI 兼容 API**

以 llama.cpp 的 ggml-rpc 后端为基础，将 LAN 内多台 CPU/GPU/NPU 机器组成一个推理集群：自动发现节点、按硬件能力放置模型分片、以 OpenAI 兼容的 /v1/chat/completions 提供服务，无需 YAML 配置或手动 --rpc 参数。栈内含 Go 控制面网关（CORS/限流/日志）与 React GUI，另有 SPSC 环形缓冲、AF_XDP 内核旁路等实验性传输研究组件（README 明确其基准数据不代表 token 生成速度）。支持预编译二进制、源码构建与 Docker 三种部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置发现 LAN 节点并经 ggml-rpc 拆分 GGUF 权重做分布式推理
- OpenAI 兼容 /v1/chat/completions API 服务器
- 硬件自动探测：nvidia-smi/WMI/lspci/Vulkan 等多级探测，覆盖 CUDA/ROCm/Metal/NPU
- 可选 Ollama 作为推理后端（GHOSTLINK_INFERENCE_BACKEND=ollama）

## 适用场景

- 把家里游戏 GPU、旧笔记本、Mac 等异构机器拼成一个自托管推理集群
- 在局域网内提供 OpenAI 兼容接口给本地应用调用
- 不想搭 Kubernetes 又需要跨机器推理的小团队

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L38: Discover LAN peers → Split GGUF model weights via `ggml-rpc` → Serve OpenAI-compatible `/v1/chat/completions`.
> L42: - OpenAI-compatible `/v1/chat/completions` API server.
> L52: vLLM assumes a homogeneous co-located GPU fleet, Ollama and LM Studio don't

## 星数曲线

```mermaid
xychart-beta
    title "rwilliamspbg-ops/Ghostlink 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 84 --> 90
    line [85, 86, 88, 89, 88, 88]
```

2026-11-23 85 → 2026-12-22 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `def532e693b6` · [字段定义](../../DATASET.md)*
