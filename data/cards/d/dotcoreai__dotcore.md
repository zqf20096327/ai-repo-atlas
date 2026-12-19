# dotcoreai/dotcore

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dotcoreai/dotcore) · [官网](https://dotcore.ai) · 组织维护

**本地 AI 运行管理器：一条命令加载模型并暴露统一端点**

Dotcore 在自有硬件上运行 AI：加载模型并按机器适配，在 llama.cpp、vLLM、Strata、oMLX 等引擎上启动推理，所有模型经由一个 OpenAI 兼容 API 访问，部署宕机时请求转移到其他部署。支持多机协同与模型在好友间共享（无需账号或开放端口），并可在同一机器上运行 Open WebUI、ComfyUI 等应用。安装器基于 Nix 构建，提供脚本一键安装；当前处于 alpha 阶段。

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

- 通过一个 OpenAI 兼容端点调用全部模型，含故障转移
- 显示模型内存需求与各机器可容纳的最大上下文
- 多机协同与好友间模型共享（无账号、无开放端口）
- 同一机器上运行 Open WebUI/ComfyUI 等应用

## 适用场景

- 在自有 GPU 或 Apple Silicon 机器上部署本地模型
- 用统一 API 网关管理多台机器上的多个模型部署
- 在本地模型旁一并运行聊天或图像生成应用

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Dotcore runs AI on hardware you own. It loads models, fits them to your machines, and puts a single endpoint in fron
> L10: - **Pick a model, get a running endpoint.** Dotcore starts it for you, on llama.cpp, vLLM, Strata, oMLX, etc.
> L12: - **One endpoint in front of everything.** Call every model through one OpenAI-compatible API. If a deployment is d

## 星数曲线

```mermaid
xychart-beta
    title "dotcoreai/dotcore 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 5 --> 36
    line [7, 11, 23, 24, 28, 29, 30, 31, 33, 34, 34]
```

2026-11-26 7 → 2026-12-19 34（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0efd7a0417f2` · [字段定义](../../DATASET.md)*
