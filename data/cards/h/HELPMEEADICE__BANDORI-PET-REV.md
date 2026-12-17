# HELPMEEADICE/BANDORI-PET-REV

⭐ 547 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/HELPMEEADICE/BANDORI-PET-REV) · 个人维护 · 中文 README

**给 BanG Dream! 粉丝的 Live2D 桌面宠物，带 LLM 角色扮演对话**

基于 Live2D Cubism SDK 与 PySide6 的开源桌面宠物，支持 51+ 位 BanG Dream! 角色、305+ 套服装，另有 VRM 3D 与像素小人形态。AI 部分：LLM 角色扮演（每角色专属 System Prompt）、好感度记忆系统、屏幕感知主动搭话、TTS（Qwen3TTS）与 ASR（faster-whisper 本地后端或 OpenAI-compatible 服务）、MCP + Computer Use 工具扩展。安装需 Python 3.10+ 与 Rust 构建原生后端，模型包（约 900MB zstd 或 4GB 7z）需单独下载。代码 GPLv3，角色资源版权归原作者，禁商用。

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

- LLM 角色扮演 + 好感度/记忆系统，回复随互动变化
- TTS 语音合成（内置 63 位角色参考音频）与 faster-whisper 本地 ASR 语音输入
- MCP + Computer Use：文件系统、鼠标键盘、浏览器等工具调用
- 多 LLM 后端切换 + Bing/Google 搜索增强，支持屏幕截图感知搭话

## 适用场景

- 把 BanG Dream! 角色放在桌面上陪伴并对话
- 通过角色扮演宠物进行语音交流（合成+识别）
- 让宠物角色调用本地工具帮忙操作电脑
- 整合包式多角色同屏桌面小剧场

## 场景标签

`聊天机器人` `语音合成` `语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: BandoriPet 是一个基于 Live2D Cubism SDK 和 PySide6 的开源桌面宠物项目，支持 **51+ 位** BanG Dream! 角色、**305+ 套**服装，让你的桌面一秒变成 CiRCLE 排练
> L31: - 💬 **LLM 角色扮演 + 好感度记忆系统** — 接入大语言模型，每个角色都有专属 System Prompt，支持中日英多语言 + 动作标签。交互越多角色越了解你，好感度影响情绪和回复风格，支持人设方案保存/切换。
> L43: - 🤖 **MCP + Computer Use 支持** — 通过 MCP 协议集成文件系统操作、浏览器控制等 AI Agent 扩展能力，让角色拥有"手"和"眼睛"。

## 星数曲线

```mermaid
xychart-beta
    title "HELPMEEADICE/BANDORI-PET-REV 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 521 --> 546
    line [523, 524, 526, 527, 528, 529, 531, 534, 533, 534, 536, 537, 539, 540, 541, 542, 543, 544]
```

2026-11-18 523 → 2026-12-17 544（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b2f94fcec94` · [字段定义](../../DATASET.md)*
