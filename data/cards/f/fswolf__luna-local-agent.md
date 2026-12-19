# fswolf/luna-local-agent

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/fswolf/luna-local-agent) · [官网](https://github.com/fswolf/luna-local-agent/wiki) · 个人维护

**全本地多模型协作的语音 AI 伴侣/管家 agent**

由多个本地模型协作构成的常驻 agent：聊天模型生成回复并选择工具，小模型分别处理图像、语音转文本、语音合成、语义搜索与相关性排序，运行在 LM Studio 或 llama.cpp 之上。harness 在会话间维护事实存储、对话笔记、错误教训、心情值与家庭成员识别；工具覆盖文件、命令、邮件、网页研究、Home Assistant 智能家居、定时任务与 MCP 服务器，敏感操作需逐项批准。每轮保留推理过程与逐 token 概率的实时检视界面。默认猫娘人设可切换为助手/伴侣/主播等预设。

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

- 多本地模型分工协作：STT/TTS/视觉/记忆/排序各有专职模型
- 逐 token 概率、推理草稿与异常标记的实时检视视图
- Home Assistant、MCP 服务器、邮件、日历等工具集成，敏感操作需批准
- 心情值系统与说话人识别，按成员分隔记忆

## 适用场景

- 作为全屋语音管家控制灯光、传感器与恒温器
- 离线环境下运行带记忆和语音交互的个人 AI 助手
- 通过 Live2D/VRM 形象或全息风扇展示虚拟主播
- 本地检视模型推理过程与 token 置信度

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: **A persistent-state agent manager, with heavy tooling, research and
> L54: - LM Studio or llama.cpp: the local model. Any model with tool calling should work; the installer picks one for you
> L91: Everything runs locally. No cloud APIs required.

## 星数曲线

```mermaid
xychart-beta
    title "fswolf/luna-local-agent 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-19"]
    y-axis "stars" 11 --> 32
    line [12, 17, 18, 21, 23, 27, 30, 31, 31]
```

2026-11-20 12 → 2026-12-19 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `450b8d4c05b6` · [字段定义](../../DATASET.md)*
