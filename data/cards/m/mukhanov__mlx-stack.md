# mukhanov/mlx-stack

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mukhanov/mlx-stack) · [官网](https://mukhanov.github.io/mlx-stack/) · 个人维护

**macOS 菜单栏应用：向编码 agent 提供本地 MLX/llama.cpp 模型服务**

将 Apple Silicon Mac 变成本地 AI 服务器：通过 MLX、llama.cpp 或 Phollama（GGUF）运行语言模型，通过 MFLUX 运行图像模型，经 localhost 以 OpenAI 与 Anthropic API 端点接入编码 agent。提供模型管理器（按本机空闲 RAM 评估硬件适配分、按需下载）、实时监控（解码速率、上下文、内存）、图像生成 Studio 与为常用 agent CLI 自动生成配置文件。所有服务仅绑定 127.0.0.1；首次启动在应用内创建 Python 环境，无需单独安装 Python 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 端点及模型别名，自动生成 pi/omp/opencode/Claude Code/dsh 等配置
- 模型目录按本机 RAM 给出硬件适配分与估算速度，超大模型不出现
- Monitor 实时显示解码速率、上下文占用、CPU/RAM/swap
- MFLUX Studio 支持文生图、图生图与最多 10 张参考图编辑

## 适用场景

- 在 Mac 上为 Claude Code、opencode 等编码 agent 提供本地模型后端
- 按内存预算选择并下载能跑得动的 MLX/GGUF 模型
- 本地运行 FLUX/Qwen-Image 等图像模型做生成与编辑

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Turn an Apple Silicon Mac into a local AI server for text and images. MLX Stack is a native macOS menu-bar app that 
> L9: Why this instead of a plain server: per-model launches sized against your free RAM with a live memory forecast share
> L42: Requirements: macOS 14 or later on Apple Silicon, and a Homebrew version with the `brew trust` command.

## 星数曲线

```mermaid
xychart-beta
    title "mukhanov/mlx-stack 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 16
    line [9, 14, 15, 15]
```

2026-12-03 9 → 2027-01-01 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f13bb9385ded` · [字段定义](../../DATASET.md)*
