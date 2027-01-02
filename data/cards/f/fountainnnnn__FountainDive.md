# fountainnnnn/FountainDive

⭐ 4 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/fountainnnnn/FountainDive) · 个人维护

**macOS 开源语音+屏幕 AI 代理，替代 OpenAI Skydive 操作应用**

面向 macOS 用户的桌面 computer-use 代理应用：通过本地 whisper large-v3-turbo 语音识别接收指令，截图感知屏幕，在 Finder、Notes、Keynote、CapCut 等真实应用中移动光标、点击、输入并自检结果，支持任务中途口头修正与人工接管暂停。基于 OpenRouter 接入任意视觉模型（默认模型经 29 个模型实测筛选），Rust 原生单进程实现，MIT 许可。需 macOS 14+，未公证签名，模型调用按量付费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别（whisper large-v3-turbo），语音数据不出本机
- 支持 18 分钟、433 动作的长任务执行与中途修正
- 通过 MCP 为 claude-code/codex/cursor 等编码代理提供桌面控制
- 内置基准测试结果：12 项桌面任务、8 项未见任务

## 适用场景

- 语音口述让代理自动完成跨应用的多步桌面任务
- 构建电子表格、整理文件、制作 Keynote 图表等长流程工作
- 为编码代理接入桌面操作能力

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Say what you want. FountainDive sees your screen, moves its own cursor, types and clicks across your apps, and chec
> L27: It runs on macOS 14 or later, listens on your Mac with local speech recognition, and works with any model on OpenRo
> L57: - **Hands-free voice.** Say "Hey Dive" and speak normally. Speech is transcribed on your Mac by whisper large-v3-tu

## 星数曲线

```mermaid
xychart-beta
    title "fountainnnnn/FountainDive 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9c05f1eb9a3c` · [字段定义](../../DATASET.md)*
