# meshapplied/goethe

⭐ 89 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/meshapplied/goethe) · [官网](https://goethe.sh) · 组织维护

**自有基础设施上三步部署模型的推理网关与运行时**

Rust 编写的自托管推理服务：把一台机器变成兼容 OpenAI、Anthropic、LiteLLM API 的模型网关，模型按名称路由，多模型可并存、大模型可跨 GPU 分片。内置密钥哈希存储、限速与过期控制、per-model/per-key 指标（TTFT、decode 速度、GPU 占用），重启后自动恢复已加载模型。提供一键安装脚本、Docker 镜像与交互式菜单；自带 CUDA 运行时，仅需 NVIDIA 驱动，优化 kernel 包不可用时回退到 SGlang 或 llama.cpp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个地址同时兼容 OpenAI/Anthropic/LiteLLM 客户端
- 密钥仅存哈希，支持限速、过期、作用域与吊销
- goethe metrics 按 model/key 统计 TTFT、decode 速度与 GPU 使用
- 支持 GGUF 模型（经 llama.cpp）与跨 GPU 模型分片

## 适用场景

- 在自有服务器或云 GPU 上托管模型并给团队共享一个 API 地址
- 让 prompts 和数据不出自控硬件的私有推理部署
- 一台机器并排跑多个模型并按名称路由请求

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L20: Goethe turns a machine into your own API, compatible with OpenAI, Anthropic and LiteLLM clients. Install it, add a 
> L44: goethe start    # quick setup: install a model, serve it and open the gateway

## 星数曲线

```mermaid
xychart-beta
    title "meshapplied/goethe 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3 --> 96
    line [10, 25, 32, 41, 42, 43, 10, 51, 52, 53, 55, 56, 57, 63, 77, 80, 81, 82, 83, 85, 88, 89, 88, 89]
```

2026-10-27 10 → 2026-11-29 89（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `cea6332041c8` · [字段定义](../../DATASET.md)*
