# Osmantic/ODS

⭐ 7,937 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Osmantic/ODS) · [官网](https://discord.gg/qGVygYada3) · 组织维护

**把 PC/Mac/Linux 变成私有 AI 服务器的一键部署栈**

ODS 通过安装脚本把本地 AI 运行所需的多个服务组合装好：本地模型推理、Open WebUI 聊天界面、控制仪表盘、语音/agent/工作流（n8n）、RAG 与搜索、图像生成（ComfyUI）及隐私运维工具。默认本地推理、不收集遥测，云端/混合 API 模式可选。Linux/macOS 用 curl 脚本安装（需 Docker），Windows 走 PowerShell 引导的 Ubuntu/WSL2 流程，磁盘需求 40 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装器组合 Ollama/llama.cpp、Open WebUI、n8n、ComfyUI 等服务
- 控制仪表盘管理模型、服务、GPU 状态与扩展
- 支持本地推理与可选云端 API 模式（--cloud）
- 数据与推理留在本机，不收集遥测

## 适用场景

- 在家用/实验室/工作站搭建私有 AI 服务器
- 不联网使用本地模型聊天、语音和工作流自动化
- 本地文档 RAG 检索与本地图像生成
- 统一管理本地 AI 服务的端口、密钥与可观测性

## 场景标签

`工作流自动化` `RAG` `图像生成` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L21: ODS installs and wires together everything you need to run AI locally, so you do not have to assemble Ollama, Open 
> L135: |**What is it?**|A local AI server stack for your own hardware, with a one-command Linux/macOS installer and a Pow
> L143: |**Ollama / llama.cpp**|The surrounding server stack: chat, dashboard, voice, RAG, workflows, agents, privacy, and

## 星数曲线

```mermaid
xychart-beta
    title "Osmantic/ODS 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 7645 --> 7963
    line [7700, 7710, 7715, 7723, 7727, 7731, 7671, 7794, 7809, 7813, 7818, 7825, 7830, 7832, 7837, 7843, 7852, 7855, 7860, 7890, 7903, 7911, 7919, 7918, 7920, 7930, 7937]
```

2026-10-28 7,700 → 2026-11-30 7,937（+237）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f8c4a8e32874` · [字段定义](../../DATASET.md)*
