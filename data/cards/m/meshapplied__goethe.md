# meshapplied/goethe

⭐ 94 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/meshapplied/goethe) · [官网](https://goethe.sh) · 组织维护

**自托管模型推理网关：三步把自有机器变成 API 服务**

用 Rust 编写的自托管推理服务：安装后将本机或自有基础设施变为兼容 OpenAI、Anthropic 与 LiteLLM API 的模型服务地址，多个模型在同一 URL 下按名称路由。内置内核包机制按模型与 GPU 预校验优化内核，其余模型通过 SGLang 或 llama.cpp 引擎运行；提供密钥哈希存储与限速/过期/撤销管理、本机指标统计、重启后模型自动恢复。要求 NVIDIA GPU（580+ 驱动，数据中心卡 535+），自带 CUDA 13 运行时，仅支持 Linux、Apple Silicon macOS 及 Windows WSL2。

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

- 同一地址服务多模型，兼容 OpenAI/Anthropic/LiteLLM API 客户端
- 内核包按模型与 GPU 预校验，引擎可选 SGLang 或 llama.cpp
- 密钥仅存哈希，支持限速、过期、作用域与撤销
- goethe metrics 输出每模型/密钥的请求、token 与 GPU 使用指标

## 适用场景

- 在自有工作站或服务器上托管模型供团队应用调用
- 云 GPU 虚拟机或 RunPod/Vast.ai 容器中部署推理服务
- 为 Claude Code、Codex 等编码 agent 设置本地 API 地址
- 需要数据不出本机的私有模型服务

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L20: Goethe turns a machine into your own API, compatible with OpenAI, Anthropic and LiteLLM clients. Install it, add a 
> L54: - **Engines.** Goethe runs SGLang and llama.cpp and names the engine on every load; goethe-engine is the thin, gene

## 星数曲线

```mermaid
xychart-beta
    title "meshapplied/goethe 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 79 --> 95
    line [80, 81, 82, 83, 85, 88, 89, 88, 89, 90, 92, 93, 94, 94]
```

2026-11-19 80 → 2026-12-18 94（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `56a5ecae85f0` · [字段定义](../../DATASET.md)*
