# adamczhang/Brilliance

⭐ 118 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/adamczhang/Brilliance) · [官网](https://brilliance.azhang.me) · 组织维护

**AMD RDNA4 显卡的 Windows 本地 LLM 推理服务器**

Radiance（C++/HIP 推理引擎）的 Windows 11 原生构建，面向 AMD Radeon AI PRO R9700（RDNA4/gfx1201），不依赖 WSL、Linux 或 Docker。提供 OpenAI 风格 Chat Completions/Responses 与 Anthropic 风格 Messages API，客户端设置 base URL 与模型名即可接入。内置多卡（1/2/4 卡）模型 profile 与推荐列表，支持图片/视频输入、tool calls、草稿解码、按卡进程布局与主机内存准入控制，提供 Desktop 与 launcher，发布为 zip 压缩包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 风格 API 服务，任意可设 base URL 的客户端可接入
- 针对 R9700（RDNA4）多卡配置的模型 profile 与推荐选择
- 支持文本/图片/视频输入、tool calls、KV 缓存与草稿解码配置
- Desktop 图形界面与 launcher，含模型启动错误提示与内存规划

## 适用场景

- 在没有 WSL/Linux 的 Windows 11 机器上用 AMD RDNA4 卡跑本地 LLM
- 为支持自定义 base URL 的客户端提供本地推理后端
- 按显存/内存容量选择一到四卡的模型 profile 部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: A native Windows 11 build of Radiance, the C++/HIP LLM
> L9: inference engine, for AMD Radeon AI PRO R9700 cards (RDNA4, `gfx1201`): no WSL, no Linux, no Docker. It
> L10: serves OpenAI-style Chat Completions and Responses and Anthropic-style Messages, so any client that lets you
> L56: - **Multi-card servers** choose one process per card

## 星数曲线

```mermaid
xychart-beta
    title "adamczhang/Brilliance 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13 --> 127
    line [22, 27, 31, 34, 39, 42, 52, 55, 64, 68, 74, 82, 90, 92, 97, 104, 112, 118]
```

2026-12-09 22 → 2026-12-27 118（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7bf54f76eb13` · [字段定义](../../DATASET.md)*
