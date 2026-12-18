# turantekin/Parrot

⭐ 140 · Swift · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/turantekin/Parrot) · [官网](https://openparrot.app) · 个人维护

**Mac 会议录音器，通话中实时提供 AI 助手答案**

面向 Mac 用户的会议录音与转录应用：录制本机可听到的任何通话（Google Meet/Zoom/Teams 等），无需会议机器人加入。转录、说话人检测、文档嵌入均在设备上完成；助手的大脑可选 Claude（自有 key）、OpenAI 兼容服务或 Ollama 本地模型。核心功能包括通话中基于自有文档的建议答案、8 种内置通话画像、通话后自动报告与教练建议、跨会议记忆问答，并可通过 MCP 将会议数据接入 Claude Desktop 等 AI 应用。要求 macOS 14+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通话中实时建议答案，答案来自设备上嵌入的自有文档（BM25+Apple NaturalLanguage 嵌入）
- 设备上说话人分离与命名（FluidAudio 13MB 模型），声纹留在本机
- 通话画像（8 种内置+自定义）驱动助手关注点与报告结构
- 通过 MCP 连接 Claude Desktop/Claude Code/Cursor 使用会议数据

## 适用场景

- 销售通话中即时获得来自 FAQ/报价单的应答建议
- 通话结束后自动生成带时间戳引用的会议报告
- 用自然语言查询历史会议记录与承诺事项
- 在 Claude Desktop 中调用会议数据起草跟进邮件

## 场景标签

`AI 助手` `语音识别` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L16: **A meeting recorder for your Mac with a live AI assistant built in. It records and transcribes every call on your 
> L18: No bot joins your meeting. It works with Google Meet, Zoom, Teams, or anything else your Mac can hear. Transcriptio

## 星数曲线

```mermaid
xychart-beta
    title "turantekin/Parrot 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 129 --> 141
    line [130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140]
```

2026-11-19 130 → 2026-12-18 140（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `faec0c799b7d` · [字段定义](../../DATASET.md)*
