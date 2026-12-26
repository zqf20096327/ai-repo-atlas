# manurueda/dardo

⭐ 187 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**语音操控 Mac 的开源桌面 agent，可复用已有 Claude/ChatGPT 订阅**

Rust 编写的 macOS 语音控制 agent：本地语音模型（Cohere Transcribe Nano）把语音转为文字，屏幕截图与操作交给用户已有的 Claude Code（需付费 Claude 计划）执行点击、打字、验证等任务；本地模型无需云端也可执行打开应用等简单指令。要求 Apple silicon、macOS 14+。限制：只支持语音输入、需付费 Claude 计划、任务会计入订阅额度、操作可能出错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别，语音数据不离开 Mac
- 通过用户自己的 Claude Code/ChatGPT 计划驱动，无额外积分计费
- 支付等敏感操作需用户显式确认，Esc 两次可 50ms 内停止
- 任务完成需应用界面验证（文本已填入、标签页已关闭）

## 适用场景

- 语音让 Mac 打开应用、滚动、点击按钮
- 说一句话让 agent 逐步完成多步任务（订票+写日程+发消息）
- 需要语音数据留在本地的隐私敏感用户
- 不想按用量付费、想复用已有订阅的 Mac 用户

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L21: Dardo is an open-source agent for your computer that you talk to. It hears you with a speech model on your own Mac,
> L123: |🧠 **Thinks**|Claude Sonnet 5.6, through your own Claude Code. It writes the whole way at once, a line for each st
> L177: You need a Mac with Apple silicon, macOS 14 or later, and a paid Claude plan: Pro or more.

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 186
    line [32, 158, 172]
```

2026-12-24 32 → 2026-12-26 172（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e2a7ed94f569` · [字段定义](../../DATASET.md)*
