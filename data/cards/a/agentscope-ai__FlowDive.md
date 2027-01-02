# agentscope-ai/FlowDive

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agentscope-ai/FlowDive) · [官网](https://agentscope-ai.github.io/FlowDive/) · 组织维护

**macOS 语音/文本控制电脑的开源 agent，支持后台并行任务**

FlowDive 是面向 macOS 的开源 computer use agent：Swift 应用负责悬浮条、麦克风、截图与桌面输入，Python 控制器管理会话与模型调用，通过本地全双工 WebSocket 实现打断与共享控制。语音经本地识别（Silero VAD + SenseVoice）转文字后发给模型。后台 Harness 可并行处理最多 10 个委派任务，长会话在 token 达 40%/90% 阈值时自动摘要压缩。需 macOS 14+ 与 DashScope API key，默认中文界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一会话内前台桌面操作与后台 agent 任务并行执行
- 本地语音识别（Silero VAD + SenseVoice），音频不出 Mac
- 长会话自动历史压缩（40%/90% token 阈值调度）
- 支持 Responses API 的模型可切换，后台 Harness 可通过适配器扩展

## 适用场景

- 用语音或文本让 agent 代为操作 Mac 桌面应用
- 前台填表的同时后台并行完成比价等独立任务
- 需要长时间持续会话的桌面自动化流程

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L28: **FlowDive is an open-source computer use agent for macOS.** Use voice or text to control your Mac and delegate lon
> L76: |Voice input|Run `make models` once, then turn on the microphone. Silero VAD detects speech and SenseVoice transcri
> L82: The **Swift app** handles the floating bar, microphone, screenshots and desktop input. The **Python controller** on

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/FlowDive 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2027-01-01 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6cec223f4274` · [字段定义](../../DATASET.md)*
