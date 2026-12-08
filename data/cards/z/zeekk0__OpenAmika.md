# zeekk0/OpenAmika

⭐ 835 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/zeekk0/OpenAmika) · [官网](https://www.mekahime.com/openamika) · 个人维护

**给想要本地 AI 伴聊用户的开源 Live2D 桌面伴侣，支持语音与长期记忆**

OpenAmika 是 MekaHime 的开源 AI 伴侣 Amika：Live2D 形象，通过语音与文本实时对话，具备长期记忆与基于用户城市的环境设定。语音识别、TTS、记忆与眼睛在本地 PC 运行；语言模型走 OpenRouter（推荐，预付费 key）或全本地 Ollama（要求 27B 及以上模型）。安装以 Windows 为主，7 步 PowerShell 流程，需 NVIDIA RTX 20 系及以上显卡（约 5.5–10 GB VRAM）与约 40 GB 磁盘；另有浏览器托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live2D 形象实时语音/文本对话，含长期记忆（memory_f 与 brain/memories）
- 语言模型双路径：OpenRouter 付费 API 或全本地 Ollama（27B+ 模型）
- 提供 7 步 Windows 安装脚本、更新脚本与记忆备份机制
- 可选摄像头眼睛功能，额外增加约 4.3 GB 显存占用

## 适用场景

- 在我的 Windows PC 上搭一个有形象、有声音、记得住我的桌面 AI 伴侣
- 用 Ollama 在本地/第二台 PC 上全离线运行她的语言模型
- 不想装本地环境时直接在浏览器里试用托管版

## 场景标签

`语音 Agent` `AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L196: Amika is a Live2D anime girl who talks with you by voice and text in real time, remembers you, and lives with you
> L227: - **Semi-Local (recommended)**: through OpenRouter on your own key. In almost all cases
> L230: - **Fully Local**: on your PC with Ollama. Use a model of **27B parameters or more**; **70B or

## 星数曲线

```mermaid
xychart-beta
    title "zeekk0/OpenAmika 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 509 --> 854
    line [537, 592, 603, 617, 624, 637, 648, 666, 671, 677, 679, 682, 683, 684, 698, 700, 701, 710, 766, 789, 798, 807, 819, 826, 826]
```

2026-11-08 537 → 2026-12-08 826（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5444af312a72` · [字段定义](../../DATASET.md)*
