# Nero-Dark/basalt-hub

⭐ 3 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Nero-Dark/basalt-hub) · 个人维护 · 中文 README

**本地 LLM 引擎 Basalt 的桌面管理器：安装引擎、下模型、本地聊天**

Basalt 本地推理引擎的桌面伴侣应用：一键安装引擎（含 uv 与 Python 环境准备）、从 Hugging Face 列出并断点续传下载模型、按本机 VRAM/RAM 给出适配判定、控制 basalt serve 服务、提供流式 Markdown 聊天与自动上下文压缩，并为 Cline、Continue、Cursor、Open WebUI 等 OpenAI 兼容客户端生成即用配置。面向非技术用户。限制：引擎仅支持 NVIDIA Blackwell GPU（RTX 50 系列），无 macOS 版本；安装器未做代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键引擎安装并内置就绪检查（GPU、驱动 R580+、cuBLAS 13、uv、Python 环境）
- 模型目录按本机 VRAM/RAM 计算适配判定，下载支持断点续传
- 流式聊天带 token 统计、系统提示预设与自动上下文压缩
- 为 Cline/Continue/Cursor/SillyTavern/Open WebUI 生成即拷贝配置，支持 LAN 共享

## 适用场景

- 在 RTX 50 系列 GPU 上一站式完成本地模型安装与对话
- 把本地模型接入 Cursor、Cline 等编码助手
- 通过局域网让手机或其他电脑调用本地引擎
- 非技术用户按内置引导完成从安装到聊天的全流程

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: **From install to chat in one app.** Basalt Hub is the desktop companion for Basalt, the local LLM engine for NVIDI
> L79: - **Full server control** — start/stop `basalt serve`, state indicator (starting → loading model → ready), live ser
> L138: 1. `engine:install` fetches `basalt-vX.Y.Z-<platform>` from the Basalt GitHub releases, unpacks it into the engine

## 星数曲线

```mermaid
xychart-beta
    title "Nero-Dark/basalt-hub 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `66c4d63ea784` · [字段定义](../../DATASET.md)*
