# meshapplied/goethe

⭐ 96 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/meshapplied/goethe) · [官网](https://goethe.sh) · 组织维护

**自托管模型推理网关：三步把自己机器变成 API 服务**

Rust 编写的自托管推理服务工具，将一台机器变成兼容 OpenAI、Anthropic、LiteLLM API 的网关：安装后添加模型，客户端设置 base URL 与 key 即可访问，数据与权重留在本机。多模型共用同一地址按名称路由，底层运行 SGLang 与 llama.cpp，并对部分 GPU 提供 kernel pack 优化。带密钥管理（哈希存储、限速、过期、撤销）、metrics 统计与重启后自动恢复。支持 Linux、macOS（Apple Silicon）与 Windows WSL2。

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

- 兼容 OpenAI/Anthropic/LiteLLM API 的统一网关，多模型按名称路由
- 运行 SGLang 与 llama.cpp 引擎，RTX 50 系提供预检 kernel pack
- 密钥仅以哈希存储，支持限速、过期、作用域与撤销
- goethe metrics 记录请求数、token、首 token 时间与 GPU 使用

## 适用场景

- 在自己的工作站或服务器上托管模型并给团队共享 API
- 让 Claude Code、LangChain 等客户端通过统一地址访问本地模型
- 在 RunPod、Vast.ai 等 GPU 容器中部署推理服务
- 多 GPU 环境下并排运行多个模型或切分大模型

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Run and share your models on your own infra in 3 steps.
> L20: Goethe turns a machine into your own API, compatible with OpenAI, Anthropic and LiteLLM clients. Install it, add a 
> L54: - **Engines.** Goethe runs SGLang and llama.cpp and names the engine on every load; goethe-engine is the thin, gene

## 星数曲线

```mermaid
xychart-beta
    title "meshapplied/goethe 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 88 --> 97
    line [89, 90, 92, 93, 94, 95, 96]
```

2026-12-03 89 → 2027-01-01 96（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5c764584658c` · [字段定义](../../DATASET.md)*
