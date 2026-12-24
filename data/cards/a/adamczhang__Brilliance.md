# adamczhang/Brilliance

⭐ 104 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**给 Windows+AMD RDNA4 用户的本地 LLM 推理服务器**

Radiance（C++/HIP LLM 推理引擎）的 Windows 11 原生构建，面向 Radeon AI PRO R9700（RDNA4, gfx1201）并扩展支持 RX 9070/9060XT，明确无需 WSL、Linux 或 Docker。以 .rad 容器组织模型，提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages API，任何可设 base URL 的客户端可接入。包含 Desktop 界面、命令行、Windows 服务安装方式、多卡配置档与插件 SDK，以 win64 ZIP 二进制分发。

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

- Windows 原生运行，无需 WSL/Linux/Docker
- 同时提供 OpenAI 风格与 Anthropic 风格 API 端点
- 内置 1/2/4 卡（32 GB）多档配置档与 KTQ 插件体系
- ZIP 内同时含 gfx1201 与 gfx1200 GPU 代码

## 适用场景

- 在 R9700/9070XT 等卡上本地跑 LLM 推理服务
- 让任意 OpenAI 兼容客户端接入本地模型
- 多卡部署运行大参数模型配置档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A native Windows 11 build of Radiance, the C++/HIP LLM
> L9: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L10: serves OpenAI-style Chat Completions and Responses and Anthropic-style Messages, so any client that lets you

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 15 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15 --> 104
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97]
```

2026-12-09 22 → 2026-12-24 97（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3f2d7d54205b` · [字段定义](../../DATASET.md)*
