# adamczhang/Brilliance

⭐ 112 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 个人维护

**面向 AMD RDNA4 显卡的 Windows 本地 LLM 推理服务器**

Radiance（C++/HIP 推理引擎）的 Windows 11 原生构建，面向 AMD Radeon AI PRO R9700（RDNA4/gfx1201），并扩展支持 RX 9070/9060XT；无需 WSL、Linux 或 Docker。提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages 接口，任何可设置 base URL 和模型名的客户端均可接入。内置多卡服务（每卡一进程）、内存规划建议（-Advise）、模型预设 profile、GGUF 权重转换工具 rad-convert，以及桌面端启动器；按 zip 包分发并附 SHA-256 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows 11 原生构建，无需 WSL/Linux/Docker
- 提供 OpenAI 与 Anthropic 风格的 HTTP API 端点
- 内置多卡 profile 预设与内存规划建议（-Advise）
- 附带 rad-convert 权重转换工具与 SDK/插件 ABI 机制

## 适用场景

- 在 AMD RDNA4 显卡的 Windows 机器上本地运行大模型推理
- 为支持自定义 base URL 的客户端提供本地 OpenAI/Anthropic 风格接口
- 用多卡 profile 在两张或四张 32GB 显卡上运行大权重模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A native Windows 11 build of Radiance, the C++/HIP LLM
> L9: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L10: serves OpenAI-style Chat Completions and Responses and Anthropic-style Messages, so any client that lets you

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 17 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 121
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97, 104, 112]
```

2026-12-09 22 → 2026-12-26 112（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7ae30b70fbda` · [字段定义](../../DATASET.md)*
