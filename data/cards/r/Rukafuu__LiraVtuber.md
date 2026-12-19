# Rukafuu/LiraVtuber

⭐ 30 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/Rukafuu/LiraVtuber) · 个人维护

**Windows 桌面端开源 AI VTuber 助手：语音对话、记忆与工具控制**

面向 Windows 桌面的 VTuber 助手，以 Python 运行：终端模式做语音实时对话（Whisper STT + TTS 回退链），GUI 控制中心支持附件、markdown 与媒体预览。核心机制包括三层混合记忆（SQLite 时间线、向量 RAG、知识图谱）、XML 静默标签驱动本地工具（打开应用/文件/音量控制）、ReAct 自主工具循环与主动提醒、VTube Studio 集成（表情/lipsync）、MCP 本地网关（Tavily/GitHub/Filesystem/Puppeteer，owner-only 权限）。敏感工具与记忆写入仅限 owner，Discord 公众用户的网页搜索消耗 gem。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端语音模式 + GUI 完整聊天双运行时
- 三层记忆：SQLite 时间线、向量 RAG、知识图谱
- XML 静默标签控制桌面工具与图像/音乐生成
- VTube Studio 集成与 Discord/WhatsApp 桥接

## 适用场景

- 在桌面上搭一个能语音对话的 Live2D 虚拟角色
- 让 AI 助手代为操作本地文件、应用和系统设置
- 把 VTuber 助手接入 Discord/WhatsApp 做社区互动

## 场景标签

`AI 助手` `语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L18: **Lira AM Amarinth** is a VTuber assistant designed to run on the Windows desktop, converse via voice, remember con
> L57: |Voice|STT via Whisper, TTS via F5-TTS / XTTS v2 (Colab), ElevenLabs, Google, Azure, OpenAI and Edge, global stop v
> L62: |Memory|Chronological SQLite, Vector RAG and Knowledge Graph|

## 星数曲线

```mermaid
xychart-beta
    title "Rukafuu/LiraVtuber 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-10", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-20 28 → 2026-12-19 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d459f2880b40` · [字段定义](../../DATASET.md)*
