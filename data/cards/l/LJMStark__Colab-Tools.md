# LJMStark/Colab-Tools

⭐ 57 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LJMStark/Colab-Tools) · [官网](https://colab.tools/en/) · 个人维护 · 中文 README

**Windows/macOS 桌面工具，一键在 Google Colab 部署视频模型与 LLM 代理**

面向使用 Google Colab 租用 GPU 的用户，通过官方 colab-cli 在云端部署 H3 视频模型与 ComfyUI：内置部署脚本下发、Drive 权重复制与输出备份、SSH 本地隧道访问 ComfyUI、GPU 排队与空闲自动关机以节省算力。另提供 LLM 代理模式，内置 llama.cpp 代理启动器与 Qwen 系列预设，可为本地编码工具生成配置。Windows 需 WSL 2 与 Ubuntu 24.04 运行官方 CLI；提供预编译包与源码构建（Go）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键部署 H3 Original/Flash、GGUF、通用 ComfyUI、LLM Proxy 等任务预设
- 空闲自动关机并回查 Colab 服务器确认计费停止
- 本地加密 SSH 隧道访问 ComfyUI，仅监听 127.0.0.1
- 内置 llama.cpp 代理与 Claude Code/OpenCode/Codex CLI 配置写入

## 适用场景

- 在 Colab 上跑 H3 视频生成而不用手动传脚本和装 ComfyUI
- 避免闲置 GPU 空烧 Compute Units
- 用 Colab 云端 GPU 给本地 AI 编码工具当推理后端

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **One-click H3 video model deployment, polite GPU queueing, and auto-shutdown money saver for Google Colab on Window
> L42:  - **How Colab Tools helps**: Deployment scripts are built straight into the app and sent to the cloud VM automatic
> L50: Need a cloud GPU to power your local AI coding tools? Switch the recipe to **大模型代理 (LLM Proxy)** right inside the H

## 星数曲线

```mermaid
xychart-beta
    title "LJMStark/Colab-Tools 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 58
    line [3, 7, 22, 31, 34, 38, 47, 49, 51, 53, 53]
```

2026-11-26 3 → 2026-12-08 53（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f7e26bfbecfe` · [字段定义](../../DATASET.md)*
