# himanshu231204/bitbot

⭐ 3 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/himanshu231204/bitbot) · [官网](https://bityodha.in/bitbot) · 个人维护

**Windows 语音优先桌面助手：语音提问并在屏幕上标注、画图、点击**

面向 Windows 的开源桌面助手：通过 Gemini Live 读取屏幕、语音回答，并支持在桌面绘制图表与标注。架构上 Electron 主进程持有授权并校验模型提出的每个操作，Python worker 经 NDJSON 与主进程通信，提供 FakeLiveSession（默认、无需 API key）与 Gemini Live 会话（opt-in）。当前为 v0.4.0 开发者预览，需从源码运行、无安装包；语音、桌面点击等多数能力处于预览状态，部分尚未在真实 Windows 硬件上端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Electron 主进程校验模型提案的安全机制（34 种控制消息类型的 JSON Schema 契约）
- 默认 Fake 会话无需 API key 即可运行测试
- Windows 桌面点击穿透叠加窗口绘制图表与标记
- 可选本地 SQLite 记忆（FTS5 + sqlite-vec，默认关闭）

## 适用场景

- 语音驱动的方式在 Windows 桌面上获取解答与图表绘制
- 以对话方式让助手读取并操作窗口控件（预览功能）
- 参与 good first issue 类任务进行贡献开发

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: BitBot is an open-source, voice-first assistant for Windows. You talk while you work, it sees your screen through G
> L12: > **v0.4.0 developer preview.** It runs from source with Node.js and Python; there is no installer or signed build 

## 星数曲线

```mermaid
xychart-beta
    title "himanshu231204/bitbot 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ba2327af74e1` · [字段定义](../../DATASET.md)*
