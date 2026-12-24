# fswolf/luna-local-agent

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/fswolf/luna-local-agent) · [官网](https://github.com/fswolf/luna-local-agent/wiki) · 个人维护

**全本地多模型协作的语音 AI 伴侣/家庭助手**

由多个本地模型协同构成的家庭常驻 agent：聊天模型生成回复并选择工具，小模型分别负责语音识别、合成、图像理解、语义检索与相关性排序，全部运行在本机（LM Studio 或 llama.cpp）。harness 在会话间维护状态：事实存储、对话笔记、从错误中提炼的经验、情绪值、家庭成员身份。工具带审批机制（文件、命令、邮件、家庭自动化、MCP 服务器）。每轮保留推理过程与逐 token 概率的可视化。默认猫娘人设可切换为助手/伴侣/主播预设。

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

- 多本地模型分工：聊天、语音识别（Faster-Whisper）、TTS（Kokoro）、视觉、语义检索
- 逐 token 概率、推理草稿与异常回合标记的实时检视
- 工具调用需逐项批准，默认关闭 shell/邮件等高危工具
- 情绪值系统影响回复语气与 Live2D/VRM 形象表情，且不改变工具执行

## 适用场景

- 在全屋部署一个本地语音助手，识别不同家庭成员并隔离各自记忆
- 通过 Home Assistant 控制灯光、插座、温控器等智能家居
- 让 agent 管理日历、邮件、提醒与本地知识库检索
- 直播/陪伴场景：Live2D 形象、TTS 读弹幕、下棋玩游戏

## 场景标签

`语音 Agent` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Luna isn't one model. A chat model generates the replies and picks the
> L91: Everything runs locally. No cloud APIs required.

## 星数曲线

```mermaid
xychart-beta
    title "fswolf/luna-local-agent 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-24"]
    y-axis "stars" 22 --> 32
    line [23, 27, 30, 31, 31]
```

2026-11-25 23 → 2026-12-24 31（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9ffb3adb9f5c` · [字段定义](../../DATASET.md)*
