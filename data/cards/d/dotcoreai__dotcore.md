# dotcoreai/dotcore

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dotcoreai/dotcore) · [官网](https://dotcore.ai) · 组织维护

**本地 AI 运行管理器：免配置起模型并统一端点**

Dotcore 在自有硬件上运行 AI 模型：内置经实测的模型目录，显示各机器可容纳的内存与最大上下文；按需求（聊天、编程、图像）推荐匹配的模型与应用，选定后自动在 llama.cpp、vLLM 等引擎上启动，并通过单个 OpenAI 兼容 API 端点暴露全部模型，部署故障时请求自动转移。支持多机组网、模型共享（tailcat 隧道）与同机运行 Open WebUI/ComfyUI 等应用。当前处于 alpha 阶段，声明可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型目录含实测内存需求与各机器最大可容纳上下文
- 单端点 OpenAI 兼容 API，部署故障时请求自动转移
- 同一机器可运行 Open WebUI、ComfyUI 等应用
- 提供 dotc CLI 供 agent 调用

## 适用场景

- 在自有 GPU 或 Apple Silicon 机器上免手动配置地启动本地模型
- 用一个 OpenAI 兼容端点统一调用多台机器上的所有模型
- 和朋友互相共享本地模型而不需额外配置网络

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Dotcore runs AI on hardware you own. Its models come from a vetted catalog, measured on real hardware, so Dotcore kn
> L13: - **One endpoint in front of everything.** Call every model through one OpenAI-compatible API. If a deployment is d
> L12: - **Pick a model, get a running endpoint.** Dotcore starts it for you, on llama.cpp, vLLM, Strata, oMLX, etc.

## 星数曲线

```mermaid
xychart-beta
    title "dotcoreai/dotcore 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 37
    line [28, 29, 30, 31, 33, 34, 35, 36, 36]
```

2026-12-04 28 → 2027-01-02 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5380fedc2a6c` · [字段定义](../../DATASET.md)*
