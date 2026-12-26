# porokka/jarvis-os

⭐ 26 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/porokka/jarvis-os) · 个人维护

**全本地多模型 AI 助手系统，带技能模块与家庭自动化**

以 Ollama/llama.cpp 为本地后端的语音/消息/HUD 交互 AI 助手，包含 4 路记忆路由、带人工审批的多步计划执行系统、35+ 可插拔 Python 技能模块，以及 Redis 工作记忆与 MemPalace/Obsidian 向量长期记忆。同时集成 Denon、Hue、LG TV 等家庭设备控制与 n8n 工作流。要求 NVIDIA GPU（RTX 3090 24GB 测试）、Windows 11+WSL2 或 Ubuntu 22.04+，提供 Windows PowerShell 与 Linux 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-Pass Memory Router 单次 Gemma 路由完成歧义/记忆/工具选择/分类
- Agentic 计划系统：8-10 步结构化计划+人工审批+自愈执行器
- 35+ 可插拔技能模块，配置启停，含家庭自动化与 Unreal Engine MCP 集成
- 后端回退链：llama.cpp → Ollama → Claude API 代理，零代码切换云端

## 适用场景

- 在本地 GPU 上搭建语音交互的个人 AI 助手
- 用自然语言执行多步编码项目并人工审批
- 通过 Telegram/HUD/语音控制家庭影院与 Hue 灯光
- 让助手驱动 Unreal Engine MetaHuman 表情与动画

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Just A Rather Very Intelligent System** — A fully local AI assistant with modular skill architecture, agentic plan
> L20: - **Modular Skills** — 35+ plug-and-play skill modules, enable/disable via config, drop a file in and restart
> L25: - **Home Automation** — Denon AVR, NVIDIA Shield, LG TV, Panasonic Blu-ray, Philips Hue, internet radio

## 星数曲线

```mermaid
xychart-beta
    title "porokka/jarvis-os 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-23", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [26, 25, 26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f4e929cb807d` · [字段定义](../../DATASET.md)*
