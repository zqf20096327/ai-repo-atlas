# BurdenOff/fluidAct

⭐ 3 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/BurdenOff/fluidAct) · [官网](https://burdenoff.github.io/fluidAct/) · 组织维护

**macOS 开源语音助手，用应用/日历/终端并转交编码任务**

macOS 14+ 上的语音助手，可命名并用唤醒词调用，通过辅助功能读屏、模拟点击输入，在沙盒中运行终端命令，并直接操作日历、提醒、通讯录和备忘录；编码任务转交 Claude Code 或 Codex。AI 后端可选 ChatGPT 账号、Claude 或 Gemini API key。安全机制包括沙盒命令、危险操作需点击确认、YOLO 模式、审计日志与内存笔记。目前无预编译下载，需 Xcode 在本机构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 macOS 辅助功能读屏与操作应用，命令沙盒运行且高危操作需确认
- 日历/提醒/通讯录/备忘录直接读写，简单指令免 AI 即时执行
- 编码任务转交 Claude Code 或 Codex，语音在设备端本地识别
- 所有操作记录于 audit.jsonl，密钥存于登录钥匙串

## 适用场景

- 语音询问日程、添加提醒、查找邮件附件
- 让助手打开应用、计算、执行终端命令
- 把修 bug 等编码任务转交 Claude Code 处理

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An open-source alternative to OpenAI Skydive for macOS. A voice assistant that uses your apps, runs terminal comman
> L19: It reads the screen through macOS Accessibility, clicks and types like you would, runs commands in a sandbox, and a

## 星数曲线

```mermaid
xychart-beta
    title "BurdenOff/fluidAct 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d39709532f81` · [字段定义](../../DATASET.md)*
