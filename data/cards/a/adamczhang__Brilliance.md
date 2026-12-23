# adamczhang/Brilliance

⭐ 92 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**AMD RDNA4 GPU 的 Windows 原生本地 LLM 推理服务器**

Radiance（C++/HIP 推理引擎）的 Windows 11 原生构建，面向 Radeon AI PRO R9700（RDNA4）及 RX 9070/9060XT 等显卡，不依赖 WSL、Linux 或 Docker。以 ZIP 包分发，含 Desktop 桌面应用、API 服务器与命令行，提供基于 .rad 容器的模型配置档，单卡到四卡 32GB 显存的分工配置。服务 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages 接口，任何可设 base URL 与模型名的客户端均可接入。支持内置模型下载、KTQ 量化档、分 GGUF 检查点与插件 SDK（ABI 2）。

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

- 提供 OpenAI 风格与 Anthropic 风格的本地 API 服务，客户端仅需设置 base URL 与模型名
- 支持单卡至四卡 32GB RDNA4 显卡的 process-per-card 分工配置
- 读取本地 .rad 容器并自动匹配兼容补丁与内核插件
- 提供带聊天/Agent 模式切换的 Windows Desktop 应用与固定版本内置下载

## 适用场景

- 在没有 WSL/Docker 的 Windows 11 机器上用 AMD R9700 卡跑本地大模型推理
- 给支持自定义 base URL 的客户端提供一个本地 OpenAI 兼容接口
- 在多张 32GB 显卡上部署 DeepSeek 等大参数模型的量化配置档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A native Windows 11 build of Radiance, the C++/HIP LLM
> L9: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L132: **Brilliance Runtime** is the only runtime on Windows. It powers Desktop, the API server,

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 14 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 99
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92]
```

2026-12-09 22 → 2026-12-23 92（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `abe876693447` · [字段定义](../../DATASET.md)*
