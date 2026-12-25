# dotcoreai/dotcore

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dotcoreai/dotcore) · [官网](https://dotcore.ai) · 组织维护

**给本地硬件管理 AI 模型并统一为单端点的运行平台**

Dotcore 在自有硬件上运行 AI 模型：从经过实测的模型目录中选择模型（预先测出内存占用与各机器可容纳的最大上下文），按用户需求推荐适配本机的模型与应用，并自动启动部署；所有模型通过单一 OpenAI 兼容 API 暴露，部署故障时请求迁移到其他部署。底层运行时包括 llama.cpp、vLLM 等，支持多机组网与好友间模型共享，可在同机运行 Open WebUI、ComfyUI 等应用。当前为 alpha 阶段，存在破坏性变更。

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

- 模型目录经真实硬件实测，部署前给出内存与上下文容量
- 通过单一 OpenAI 兼容 API 调用所有模型，故障时自动迁移请求
- 支持 llama.cpp、vLLM、Strata、oMLX 等运行时
- 多机协同与好友间模型共享，经隧道连接无需配置

## 适用场景

- 在自己或公司的机器上部署本地大模型推理端点
- 根据现有硬件条件获得适配的模型推荐并一键部署
- 将多台机器组成统一推理资源池

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Dotcore runs AI on hardware you own. Its models come from a vetted catalog, measured on real hardware, so Dotcore kn
> L12: - **Pick a model, get a running endpoint.** Dotcore starts it for you, on llama.cpp, vLLM, Strata, oMLX, etc.
> L13: - **One endpoint in front of everything.** Call every model through one OpenAI-compatible API. If a deployment is d

## 星数曲线

```mermaid
xychart-beta
    title "dotcoreai/dotcore 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-25"]
    y-axis "stars" 5 --> 36
    line [7, 11, 23, 24, 28, 29, 30, 31, 33, 34, 34]
```

2026-11-26 7 → 2026-12-25 34（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ff5e18026c00` · [字段定义](../../DATASET.md)*
