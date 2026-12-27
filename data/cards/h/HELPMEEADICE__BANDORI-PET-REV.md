# HELPMEEADICE/BANDORI-PET-REV

⭐ 559 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/HELPMEEADICE/BANDORI-PET-REV) · 个人维护 · 中文 README

**BanG Dream! 角色的 Live2D 桌面宠物，带 LLM 角色扮演对话**

基于 PySide6 与 Rust/wgpu 原生渲染的开源桌面宠物项目，收录 51+ 位 BanG Dream! 角色与 305+ 套服装，支持 Live2D 模型动作、表情、物理与口型，也可切换为像素小人或 VRM 3D 形态。AI 部分作为可选功能接入：LLM 角色扮演对话与好感度记忆系统、屏幕感知主动搭话、Qwen3TTS 语音合成、faster-whisper 或 OpenAI-compatible 语音识别、MCP 工具调用。模型包需另行下载（zstd 约 900MB），提供 Windows/macOS/Linux 多格式安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51+ 位角色、305+ 套服装，支持 Live2D、VRM 与像素三种形态
- LLM 角色扮演 + 好感度/记忆系统，每角色独立 System Prompt
- TTS 口型同步与 ASR 语音输入（本地 Qwen3TTS / faster-whisper 或 OpenAI-compatible 服务）
- MCP + Computer Use：文件系统操作、浏览器与键鼠控制扩展

## 适用场景

- 把 BanG Dream! 角色摆在桌面上陪伴并日常对话
- 让角色根据屏幕内容主动搭话聊天
- 通过语音与桌宠角色进行输入和播报互动

## 场景标签

 · 领域:桌面应用/虚拟角色

## 证据(README 行号)

> L22: BandoriPet 是一个使用 Neocari、wgpu、PySide6 和 Slint 的开源桌面宠物项目，支持 **51+ 位** BanG Dream! 角色、**305+ 套**服装，让你的桌面一秒变成 CiRCLE 排
> L32: - 💬 **LLM 角色扮演 + 好感度记忆系统** — 接入大语言模型，每个角色都有专属 System Prompt，支持中日英多语言 + 动作标签。交互越多角色越了解你，好感度影响情绪和回复风格，支持人设方案保存/切换。
> L44: - 🤖 **MCP + Computer Use 支持** — 通过 MCP 协议集成文件系统操作、浏览器控制等 AI Agent 扩展能力，让角色拥有"手"和"眼睛"。

## 星数曲线

```mermaid
xychart-beta
    title "HELPMEEADICE/BANDORI-PET-REV 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 531 --> 561
    line [534, 533, 534, 536, 537, 539, 540, 541, 542, 543, 544, 547, 549, 551, 553, 554, 555, 557, 559]
```

2026-11-28 534 → 2026-12-27 559（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d01ed921ea6` · [字段定义](../../DATASET.md)*
