# LJMStark/Colab-Tools

⭐ 62 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LJMStark/Colab-Tools) · [官网](https://colab.tools/en/) · 个人维护 · 中文 README

**Google Colab 桌面管理工具：跑 ComfyUI、省 CU、LLM 代理**

基于 google-colab-cli 的 Windows/macOS Go 桌面应用，面向在 Google Colab 上跑视频模型与 LLM 的用户。内置部署脚本一键在 ComfyUI 运行 MiniMax H3/H3 Flash 工作流，按优先级排队 GPU 并自动回退，检测空闲 10 分钟后关停运行时以节省 Compute Units，成品片段写入 Google Drive，并通过 SSH 隧道在浏览器打开 ComfyUI。LLM 代理模式可将 Colab 上的模型接入本地编码工具。依赖官方 Colab CLI 与 Google 账号。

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

- 一键部署 MiniMax H3/H3 Flash 到 ComfyUI，含 GPU 队列与自动回退
- 空闲检测后自动关停运行时以节省 Compute Units
- H3 权重经 rsync 复制到 VM 本地 NVMe，成品片段直接写入 Drive
- LLM 代理模式内置 llama.cpp 代理启动器与多种编码工具配置写入

## 适用场景

- 在 Colab 上批量渲染 H3 视频并自动备份到 Drive
- 夜间空闲运行时自动关停以省 Compute Units
- 把 Colab 云端 GPU 上的模型接入 Claude Code 等本地编码工具

## 场景标签

`视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Colab Tools is a free, MIT-licensed Google Colab desktop app for Windows 11 x64 (WSL 2 with Ubuntu 24.04) and macO
> L41:  - **How Colab Tools helps**. It uses deployment status, the ComfyUI queue, and available GPU and CPU load signals 
> L62: Need a cloud GPU to power your local AI coding tools? Switch the recipe to **大模型代理 (LLM Proxy)** right inside the H

## 星数曲线

```mermaid
xychart-beta
    title "LJMStark/Colab-Tools 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 0 --> 67
    line [3, 7, 22, 31, 34, 38, 47, 49, 51, 53, 57, 59, 60, 62, 62]
```

2026-11-26 3 → 2026-12-20 62（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5815238b4bd5` · [字段定义](../../DATASET.md)*
