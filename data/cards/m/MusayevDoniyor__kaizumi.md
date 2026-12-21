# MusayevDoniyor/kaizumi

⭐ 10 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MusayevDoniyor/kaizumi) · [官网](https://github.com/MusayevDoniyor/kaizumi) · 个人维护

**Windows 语音 AI 助手：语音+视觉控制电脑，高风险操作前需确认**

面向 Windows 10/11 用户的本地语音助手：通过 Gemini Live 进行双向语音对话，模型从 53 个工具中选择并执行本地操作（打开应用、文件管理、键鼠控制、屏幕/相机视觉问答、文档问答、Telegram 远程控制、Home Assistant 智能家居）。核心机制是风险分级确认系统：高风险操作（删除文件、终端命令、发消息等）需用户口头批准，且批准仅限同一渠道、120 秒内、单次有效；README 附带 104 条回复的审批检查评测。语音/推理/屏幕问题发送至 Gemini API，非完全离线；需 Gemini API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个本地工具，由 Gemini Live 模型决策调用
- 高风险操作分级审批：答复发问渠道、120 秒内、单次有效
- 多 key 配额轮换、断线重连、无麦克风时回退文本模式
- 唤醒词 openWakeWord + 本地 ONNX 模型（模型文件不含在仓库内）

## 适用场景

- 语音或文字对话方式操作 Windows 电脑（应用、文件、键鼠）
- Telegram 远程下达语音/文字指令控制家中电脑
- 通过屏幕/相机提问获得 Gemini 解答，同时本地处理视觉任务
- 接入 Home Assistant 控制智能家居

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: Kaizumi listens to your voice (or typed text) and talks back through Google's
> L24: Gemini Live model. The model decides which of Kaizumi's 53 tools to use, and the
> L42: Kaizumi is not fully offline. Speech, reasoning and screen questions go to the
> L121: You need Windows 10 or 11, Python 3.11–3.14 and a free Gemini API key from

## 星数曲线

```mermaid
xychart-beta
    title "MusayevDoniyor/kaizumi 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `7b25c9e7d99e` · [字段定义](../../DATASET.md)*
