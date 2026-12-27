# manurueda/dardo

⭐ 203 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/manurueda/dardo) · [官网](https://heydardo.com) · 个人维护

**语音操控 Mac 的开源桌面 agent，走你已有的 Claude 计划**

Rust 编写的 macOS 桌面 agent：用户以语音下指令，本机语音模型（Cohere Transcribe Nano）转文字，经用户自己的 Claude Code 调用 Claude 计划执行点击、输入、验证等屏幕操作。支持任务清单、支付确认门槛、双击 Esc 停止、14 种语言指令。要求 Apple silicon 与 macOS 14+，付费 Claude 计划，仅语音交互无文本输入。另有 agent 引导安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机语音转写，语音数据不出 Mac，密码/卡片字段截图置黑
- 任务清单与逐步验证（检查应用界面确认完成）
- 支付需显式 "yes, pay" 确认，Esc 双击 50ms 内停止
- 单二进制 44MB，MIT 许可，经 Apple 公证

## 适用场景

- 语音指挥 Mac 完成开关应用、填表、回邮件等日常操作
- 用已有 Claude 计划额度替代按 credit 计费的桌面 agent
- 让 agent 连续执行多步任务（查车次、写日程、通知他人）

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L22: Dardo is an open-source agent for your computer that you talk to. It hears you with a speech model on your own Mac,
> L124: |🧠 **Thinks**|Claude Sonnet 5.6, through your own Claude Code. It writes the whole way at once, a line for each st

## 星数曲线

```mermaid
xychart-beta
    title "manurueda/dardo 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 202
    line [32, 158, 172, 187]
```

2026-12-24 32 → 2026-12-27 187（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8a61ee523393` · [字段定义](../../DATASET.md)*
