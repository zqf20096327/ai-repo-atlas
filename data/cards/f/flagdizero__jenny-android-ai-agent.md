# flagdizero/jenny-android-ai-agent

⭐ 135 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/flagdizero/jenny-android-ai-agent) · [官网](https://jenny.flagdizero.com) · 个人维护

**Android 本地优先个人 AI agent：持久记忆、定时自主任务、自写 mini-app**

带嵌入式 Python 运行时的 Android 应用，注册为 HOME activity 可充当桌面启动器，前台服务支撑屏幕关闭时的定时与主动消息。功能包括设备端永久记忆（Markdown 存储、14 天可撤销）、wiki 编译、自写 Android mini-app、操控其他应用、Telegram 桥（默认关闭）。AGPL-3.0，仅侧载安装，作者单人维护、自述非消费级成品，安全限制（python_exec 非沙箱、密钥明文）在 README 中逐条列出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40+ 模型提供商 BYOK，或指向 Ollama/LM Studio 实现全离线
- 设备端永久记忆与自动整理，14 天可撤销
- 自写 Android mini-app，密钥存于模型不可读的独立 keyring
- Web UI 默认仅 loopback，8 类出站连接逐条披露

## 适用场景

- 在手机上离线运行个人 AI agent，数据不出设备
- 用自然语言让 agent 代写小工具并定时执行
- 把对话界面当作 Android 桌面使用

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: Jenny — a local-first personal AI agent that lives on your Android phone
> L25: ## An AI agent that runs on your phone, not in someone's cloud
> L83: **🛠️ It writes its own Android mini-apps.** Describe one in chat — "something to track my

## 星数曲线

```mermaid
xychart-beta
    title "flagdizero/jenny-android-ai-agent 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-17"]
    y-axis "stars" 126 --> 135
    line [129, 128, 127, 128, 129, 130, 131, 133, 134, 134]
```

2026-11-18 129 → 2026-12-17 134（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7898101dce87` · [字段定义](../../DATASET.md)*
