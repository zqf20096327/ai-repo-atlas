# Vassity/Omarchy-AI-Sentinel

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Vassity/Omarchy-AI-Sentinel) · 个人维护

**Omarchy Linux 用户的状态栏本地 AI 服务器监控与 VRAM 释放工具**

嵌入 Omarchy 状态栏（Quickshell/QML）的本地 LLM 服务器管理插件：自动发现运行中的 llama.cpp、Ollama、vLLM 等后端进程，实时展示 GPU VRAM 与系统 RAM 三段式压力条，提供模型适配量化建议、预设启动网格、一键停止/卸载与全部 VRAM 释放。通过 /proc、ss、systemd 单元与 HTTP 健康探测异步采样；带进程保护清单、systemd 单元白名单与密钥脱敏等安全护栏。仅支持 Linux/Wayland，NVIDIA CUDA 与 AMD ROCm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置自动发现后端：GPU 查询、/proc、ss、systemd、HTTP 健康探测并行采样（约 110ms/次）
- Model Fit Advisor 根据空闲 VRAM 给出可容纳的量化规格（如 ~14B Q4）
- 一键停止/卸载模型并释放全部 VRAM，Ollama 经 keep_alive:0 免 sudo 卸载
- 内置安全护栏：受保护进程清单、systemd 单元白名单、PID 校验与密钥脱敏

## 适用场景

- 玩游戏或开视频编辑器前释放被本地 LLM 服务器占用的显存
- 在状态栏实时查看各 AI 服务器模型的 VRAM/RAM 占用与运行状态
- 用预设面板一键启动 Ollama、vLLM、llama-server 等本地推理服务
- 在显存不足前收到压力告警，避免 CUDA OOM 崩溃

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: **AI Sentinel** lives inside your **Omarchy Linux** status bar so local LLM servers never silently hog your GPU mem
> L73: ## Supported Backends
> L87: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Vassity/Omarchy-AI-Sentinel 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f3b174e889d` · [字段定义](../../DATASET.md)*
