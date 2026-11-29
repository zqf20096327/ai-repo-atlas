# xiaoxiao150/vram-switcher

⭐ 75 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/xiaoxiao150/vram-switcher) · [官网](https://github.com/xiaoxiao150/vram-switcher#readme) · 个人维护 · 中文 README

**为 AstrBot/DSH 本地 AI 陪伴接入的 GPU 显存调度器**

面向本地 AI 陪伴场景的进程级显存协调器：在宿主事件边界上停/起用户明确列出的 LLM、IndexTTS、ComfyUI 进程，实现同一张 12 GB 显卡上的轮流独占。通过 tts_busy/tts_ready 文件协议等待合成边界，轮询 ComfyUI /queue 等待出图完成，用 coordinator.lock 实现跨进程串行。不读 nvidia-smi、不加代理、不做 provider 切换。一套核心提供 AstrBot Python 插件、DSH 原生 Cordis 插件与 MCP 服务三种接入方式，所有机器参数集中在一个 JSON profile。Windows 优先，Linux 有基本支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 事件边界停/起服务进程，12 GB 单卡上轮流独占显存
- TTS busy/ready 文件协议按合成边界切换，ComfyUI 队列跑空后才恢复
- AstrBot 插件、DSH 原生 Cordis 插件与 MCP stdio 三种接入
- configure.py 自动探测运行中的 llama-server/TTS/ComfyUI 生成 profile

## 适用场景

- 在 12 GB 显卡上同时跑本地 LLM 聊天、IndexTTS 语音和 ComfyUI 自拍
- AstrBot/DSH 陪伴机器人一个回合内文字、语音、生图安全切换
- 不换端口不加代理地协调多个本地 AI 服务的显存占用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **为本地 AI 情感陪伴（AstrBot / DeepSeek Harness）原生接入的 GPU 调度器 —— 让人设对话、IndexTTS 语音和自拍/改图在同一张 12 GB 卡上轮流用卡。**
> L45: - **一套核心，两个宿主**：AstrBot（Python 插件）与 DeepSeek Harness（原生 Cordis 插件 + 小 Python daemon）。另带 MCP stdio 服务，可给 Claude Desk
> L79: 不跑 AstrBot / DSH 也可以：核心包 `vram_switcher` 不依赖宿主，`VramService` 提供 `start / acquire / release / status`，可以直接在你的 AI 陪伴服

## 星数曲线

```mermaid
xychart-beta
    title "xiaoxiao150/vram-switcher 星数(近 18 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29"]
    y-axis "stars" 5 --> 82
    line [11, 27, 38, 48, 55, 60, 64, 67, 68, 69, 70, 71, 72, 73, 74, 76, 75, 75]
```

2026-10-26 11 → 2026-11-29 75（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7824702d9d1b` · [字段定义](../../DATASET.md)*
