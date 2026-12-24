# okyssta/opendive

⭐ 8 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/okyssta/opendive) · [官网](https://github.com/okyssta/opendive#readme) · 个人维护

**开源桌面自动化 agent：说话或打字即可驱动电脑实时操作**

受 OpenAI Skydive 启发的 computer-use agent：不采用截图-动作-截图循环，而是持续流式读取屏幕帧、批量执行动作、可随时被用户打断。通过命令栏或语音输入目标，模型生成点击/键入等操作；风险动作有同步审批门，破坏性操作默认拒绝。核心仅用标准库加 Pillow，MIT 许可，无遥测。支持 40+ 内置 provider 与本地模型一键安装，可作 CLI、桌面应用窗口、浮动会话条或 MCP 服务器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式屏幕帧 + 批量动作执行，用户输入可立即打断当前批次
- 安全门设计：风险动作同步审批、fail-closed、永久屏蔽下载执行管道
- 本地优先语音输入链（faster-whisper→whisper.cpp→vosk 等），音频不存储
- 内置 40+ provider 目录与一键安装本地小视觉模型（如 qwen2.5vl:3b）

## 适用场景

- 用自然语言让 agent 打开应用、填写表单等日常桌面操作
- 通过语音连续指令控制电脑（如 hey dive open mail）
- 接入 Claude Code/Cursor 等 MCP agent 驱动桌面动作
- 离线/本地环境下用 Ollama 等小模型驱动 GUI 自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: OpenDive — the open-source computer-use agent
> L7: OpenDive is a provider-agnostic computer-use agent inspired by OpenAI's
> L9: screenshot → act → screenshot loop, the model sees a **continuous stream

## 星数曲线

```mermaid
xychart-beta
    title "okyssta/opendive 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 9
    line [3, 6, 7, 8, 8]
```

2026-12-16 3 → 2026-12-24 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `be9f3e49b439` · [字段定义](../../DATASET.md)*
