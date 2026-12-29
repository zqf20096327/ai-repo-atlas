# GuyAzria/home-organizer

⭐ 51 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/GuyAzria/home-organizer) · 个人维护

**Home Assistant 侧边栏的家庭库存管理与语音助手面板**

Home Organizer 是面向 Home Assistant 的全屏面板应用，提供嵌套文件夹的家庭库存、库存实时跟踪、票据扫描（含价格与保质期跟踪）以及云端/本地 AI 处理（Gemini、OpenAI、Claude、Ollama、LM Studio）。通过将其设为 Home Assistant 会话代理，可在任意带 Assist 的设备上以自然语言管理库存、购物清单、提醒、日历与设备控制。安装走 HACS 官方默认商店，全程 UI 操作无需 YAML；另有可选的 Android 伴侣应用提供免唤醒语音输入与摄像头扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌套文件夹库存、实时库存跟踪、票据扫描与价格/保质期跟踪
- 支持云端（Gemini/OpenAI/Claude）与本地（Ollama/LM Studio）AI 处理模式，含 Hybrid 混合模式
- 配置为 Home Assistant Conversation Agent 后可自然语言管理库存、购物清单、提醒与日历
- 可选 Android 伴侣应用支持免唤醒语音、条码与票据扫描

## 适用场景

- 在 Home Assistant 中管理家庭物品库存与存储位置
- 用语音添加物品、管理购物清单和设置提醒
- 扫描票据自动记录价格与保质期
- 在 Android 设备上免唤醒语音控制家庭助手

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  The complete AI-powered home inventory & smart voice assistant system for Home Assistant
> L17: Home Organizer is a dedicated full-screen application for your Home Assistant sidebar. It manages your home invento
> L49:  * **AI Processing Mode** - *Local*: your own Ollama · *Cloud*: Gemini, OpenAI or Claude · *Hybrid*: local for chat

## 星数曲线

```mermaid
xychart-beta
    title "GuyAzria/home-organizer 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-24", "2026-12-29"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-11-30 49 → 2026-12-29 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f20e6a5fdac4` · [字段定义](../../DATASET.md)*
