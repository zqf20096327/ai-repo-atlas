# meshapplied/goethe

⭐ 89 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/meshapplied/goethe) · [官网](https://goethe.sh) · 个人维护

**自托管推理网关：在自己机器上三步提供 OpenAI 兼容 API**

Rust 编写的模型服务网关，把一台机器变成兼容 OpenAI/Anthropic/LiteLLM 的 API 端点：安装后添加模型，应用、团队或其它机器指向同一地址即可调用。通过优化内核包加速受支持的 GPU 模型，无内核包时回退到 SGlang 或 llama.cpp 运行时；GGUF 模型经 llama.cpp 提供。提供 API key 哈希存储与限速/过期/撤销管理、按模型和 key 的指标统计、跨多 GPU 拆分大模型与重启自动恢复。依赖 NVIDIA 驱动，自带 CUDA 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单地址同时兼容 OpenAI、Anthropic、LiteLLM 三种 API 的自托管网关
- 优化内核包加速，不可用时依次回退 SGlang/llama.cpp
- API key 仅存哈希，支持限速/过期/作用域/续期/撤销
- 自带 CUDA 13 运行时与编译器，机器无需另装 CUDA toolkit

## 适用场景

- 在自有工作站或服务器上托管模型并对外提供 API
- 团队或多台机器共享同一模型服务地址
- 数据不出本地的私有化 LLM 部署

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Run and share your models on your own infra in 3 steps, and run them fast.
> L20: Goethe turns a machine into your own API, compatible with OpenAI, Anthropic and LiteLLM clients. Install it, add a 
> L99: - Optimised kernel packs need `goethe login` on the node. If optimised kernels are not available for a given model,

## 星数曲线

```mermaid
xychart-beta
    title "meshapplied/goethe 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3 --> 96
    line [25, 32, 41, 42, 43, 10, 51, 52, 53, 55, 56, 57, 63, 77, 80, 81, 82, 83, 85, 88, 89, 88, 89, 89]
```

2026-10-28 25 → 2026-11-30 89（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `932560ddb7ed` · [字段定义](../../DATASET.md)*
