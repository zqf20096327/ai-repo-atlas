# tonyb760/Igris

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/tonyb760/Igris) · [官网](https://github.com/tonyb760/Igris/releases/latest) · 个人维护

**Windows 本地优先语音 AI 助手：唤醒词控制桌面与自动化**

面向 Windows 10/11 的开源语音助手：本地唤醒词与 Whisper 转写，Aurora 悬浮球显示状态，可选本地 Ollama 或十余家云模型。功能覆盖任务管理、本地文档检索（Second Brain）、定时简报（Autopilot）、教学式例程回放、带引用的深度研究、本地转写会议字幕、多子代理并行、MCP/连接器、屏幕视觉描述与 Talon 桌面控制，语音编码通过 Git worktree diff 审阅应用或丢弃改动。每工具 Allow/Ask/Deny 权限策略，Apache 2.0，提供未签名的 Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地唤醒词、Whisper 转写与文档索引均在 PC 上运行
- 本地 Ollama 与多云提供商可切换，支持 OpenAI 兼容自定义端点
- Talon 通过 Windows UI Automation 移动指针操作控件，Esc 两次或喊 Stop 停止
- 语音编码在独立 Git worktree 中运行测试，Apply/Discard 审阅补丁

## 适用场景

- 不切换窗口，语音让 AI 完成任务、开应用、控制媒体
- 在本地笔记和 PDF 中检索并带引用回答
- 会议或课堂本地转写并生成动作项
- 语音下指令修代码、跑测试、审阅后再应用

## 场景标签

`语音 Agent` `AI 助手` `语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Igris · Your open-source AI assistant for Windows
> L46: The **Aurora orb** shows when Igris is listening, thinking or speaking. The desktop app recognizes the wake word an
> L125: Choose **Local Ollama** during setup to run a model on your PC without a cloud key. For a hosted model, add your k

## 星数曲线

```mermaid
xychart-beta
    title "tonyb760/Igris 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `600603671054` · [字段定义](../../DATASET.md)*
