# adamczhang/Brilliance

⭐ 68 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**AMD RDNA4 GPU 的 Windows 本地 LLM 推理服务器**

Radiance（C++/HIP LLM 推理引擎）的 Windows 11 原生构建，面向 AMD Radeon AI PRO R9700（RDNA4/gfx1201）并扩展支持 RX 9070/9060 系列（gfx1200），无需 WSL、Linux 或 Docker。提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages API，任何可设置 base URL 与模型名的客户端均可接入。围绕 .rad 容器组织模型，带 Desktop 应用、Fleet 多模型加载、插件 SDK、多卡 TP/PP 配置与内存预算管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 11 原生运行，无需 WSL/Linux/Docker
- 提供 OpenAI 与 Anthropic 风格 API，兼容任意可设 base URL 的客户端
- 基于 .rad 容器加载本地模型，支持多卡 TP4/PP2×TP2 配置
- 插件 SDK（Brilliance SDK ABI 2）与桌面应用、Fleet 多模型管理

## 适用场景

- 在 R9700/RX 9070/9060 显卡上本地部署运行 DeepSeek、Qwen、ERNIE 等模型
- 为本地模型暴露 OpenAI 兼容 API 供各类客户端调用
- 多卡环境下管理多个模型的加载与显存共享

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: A native Windows 11 build of Radiance, the C++/HIP LLM
> L8: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L9: serves OpenAI-style Chat Completions and Responses and Anthropic-style Messages, so any client that lets you
> L42: **Brilliance Runtime** is the only runtime on Windows. It powers Desktop, the API server,

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 72
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68]
```

2026-12-09 22 → 2026-12-19 68（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1515ae7a5b8b` · [字段定义](../../DATASET.md)*
