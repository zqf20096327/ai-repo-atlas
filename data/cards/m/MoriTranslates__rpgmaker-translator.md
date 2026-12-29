# MoriTranslates/rpgmaker-translator

⭐ 15 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/MoriTranslates/rpgmaker-translator) · [官网](https://github.com/MoriTranslates/rpgmaker-translator/releases/latest) · 个人维护

**用本地或云端 LLM 翻译 RPG Maker 等日文游戏的 GUI 工具**

PyQt6 桌面应用：打开游戏文件夹即自动检测 11 种引擎（RPG Maker 全系、Wolf RPG、Ren'Py、TyranoScript、SRPG Studio、Kirikiri、Crowd），批量将日文文本翻译为可玩的本地化版本。支持本地 LLM（Ollama 运行 Sugoi/Qwen）或实验性云端 API；核心机制包括事件分组翻译与上下文历史、双层术语表、代词性别系统、翻译记忆去重、每 25 条自动存档与断点续翻，并可一键生成可在 RPG Maker 编辑器中 QA 的工作区。Windows 提供免 Python 的 zip 包；Linux/macOS 仅可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种游戏引擎自动检测，事件分组翻译并按发言者维护代词一致
- 双层术语表：DB 译文自动入表，术语全篇保持一致
- 本地 Ollama 运行 Sugoi/Qwen，数据不出本机；云端 API 实时统计 token 与美元成本
- 按 GPU 显存（8/12/16GB+）给出模型拉取建议

## 适用场景

- 把日文 RPG Maker 游戏翻译成中文/英文并获得可玩版本
- 在无 GPU 的机器上用云端 API 批量翻译游戏文本
- 在 RPG Maker 可视化编辑器中对译文进行 QA 与试玩
- 术语表方式保持道具/技能名全篇译名统一

## 场景标签

 · 领域:游戏/本地化工具

## 证据(README 行号)

> L5: Translate RPG Maker MV/MZ/VX Ace/2000/2003, Ren'Py, TyranoScript, SRPG Studio, Kirikiri, Wolf RPG, and Crowd engine 
> L6:  Local LLM (Ollama + Sugoi or Qwen 3.5 — free, private, no content filters) or Cloud API (OpenAI, Gemini, DeepSeek, 
> L32: Open a game folder. Hit Batch Translate. Get a playable translation. Supports 11 engines — auto-detected on open.

## 星数曲线

```mermaid
xychart-beta
    title "MoriTranslates/rpgmaker-translator 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `259be63765d3` · [字段定义](../../DATASET.md)*
