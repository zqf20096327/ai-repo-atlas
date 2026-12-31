# adamczhang/Brilliance

⭐ 135 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**AMD RDNA4 GPU 上的 Windows 本地 LLM 推理服务器**

Radiance（C++/HIP LLM 推理引擎）的 Windows 11 原生构建，面向 AMD Radeon AI PRO R9700（RDNA4/gfx1201）显卡，不依赖 WSL、Linux 或 Docker。提供 OpenAI 风格的 Chat Completions/Responses 与 Anthropic 风格 Messages 接口，任何可设置 base URL 和模型名的客户端均可接入。附带桌面端、启动器、内置模型 profile、多卡部署与 SDK 插件 ABI，通过 zip 发行包发布并需校验 SHA-256。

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

- 支持 OpenAI 与 Anthropic 两种风格的 API 接口
- 针对 R9700/RDNA4 提供内置推荐模型 profile 与多卡部署方案
- 无 WSL/Linux/Docker 的 Windows 原生 HIP 构建
- 提供 SDK 与插件 ABI，可构建外部 DLL 插件

## 适用场景

- 在 R9700 显卡的 Windows 机器上本地运行大模型推理
- 为设置自定义 base URL 的客户端提供本地推理后端
- 多卡环境下的并发文本服务部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A native Windows 11 build of Radiance, the C++/HIP LLM
> L10: serves OpenAI-style Chat Completions and Responses and Anthropic-style Messages, so any client that lets you

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 21 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 146
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97, 104, 112, 118, 120, 130, 135]
```

2026-12-09 22 → 2026-12-31 135（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5acdea2532f3` · [字段定义](../../DATASET.md)*
