# Shikasar7/CicaTavern

⭐ 129 · JavaScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Shikasar7/CicaTavern) · [官网](https://github.com/Shikasar7/CicaTavern/releases/latest) · 个人维护 · 中文 README

**兼容酒馆角色卡的本地 AI 角色扮演客户端，用自己的 API**

面向个人玩家的 SillyTavern 角色卡运行客户端：导入已有角色卡、世界书、预设、正则、MVU 变量与状态栏后，接入用户自备的模型 API（DeepSeek、OpenRouter、Anthropic、OpenAI、Gemini、本机 Ollama）进行对话式角色扮演。机制上采用固定前缀加追加的提示词结构以获得高缓存命中；提供记忆簿式长期记忆、一键配图（OpenAI 兼容接口/Gemini/NovelAI/ComfyUI/SD WebUI）、云/浏览器/本机音色朗读、视觉小说模式与开发中的掷骰战斗游戏规则模式，以及引导式角色卡创作向导（可导出 PNG）。数据存于本地设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定前缀追加式提示词，长对话缓存命中九成以上
- 兼容 SillyTavern 角色卡、世界书、预设与酒馆助手脚本
- 支持配图（NovelAI/ComfyUI/SD WebUI 等）与分音色朗读
- 引导式角色卡创作向导，导出 PNG 兼容 SillyTavern

## 适用场景

- 用已有的 SillyTavern 角色卡和世界书在手机或电脑上跑剧情
- 接入自己的 DeepSeek/OpenRouter API 控制长对话成本
- 一步步引导创作一张带状态栏和世界书的角色卡
- 给对话配图和朗读，玩视觉小说式角色扮演

## 场景标签

`聊天机器人` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: **An agent-style player for SillyTavern character cards.** Import the character cards, world books and presets you a
> L99: **Agent 式的 SillyTavern 角色卡酒馆。** 导入酒馆的角色卡、世界书和预设，用**你自己的模型 API**（DeepSeek、OpenRouter、Anthropic、OpenAI、Gemini、本机 Olla

## 星数曲线

```mermaid
xychart-beta
    title "Shikasar7/CicaTavern 星数(近 25 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 140
    line [13, 63, 70, 77, 80, 83, 88, 89, 95, 98, 101, 102, 104, 105, 106, 107, 109, 111, 112, 116, 119, 121, 125, 128, 129]
```

2026-11-06 13 → 2026-12-06 129（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `def396512882` · [字段定义](../../DATASET.md)*
