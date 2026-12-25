# seed0001/jarvis-fast

⭐ 5 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/seed0001/jarvis-fast) · [官网](https://seed0001.github.io/jarvis-fast/) · 个人维护

**Windows 语音优先 AI 助手：住 Discord、听通话、可代管 PC**

OpenSteward 是一款 Windows 桌面应用，内置可被用户自行命名的 AI 助手：通过 Discord 文本或语音通话交互，能执行命令、操作文件、控制鼠标键盘、读取屏幕、管理邮件日历、联网调研、生成歌曲并运行长时项目。所有操作经三级权限门控（查看直接执行、更改先询问、高风险需多次批准）并写入审计日志；记忆、密钥与日志均留在本机，无账号与遥测。需 Windows 10/11，约 650 MB 安装包，依赖用户自备 OpenRouter 与 Groq 密钥。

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

- 语音优先：约 0.25 秒内听懂通话中的语音并开始应答
- 真实执行 PC 操作：PowerShell、文件、鼠标键盘、后台任务
- 三级权限门控与 jsonl 审计日志，每步操作可追溯
- 本地留存记忆与密钥，无账号、服务器与遥测

## 适用场景

- 在 Discord 语音通话中口头指挥助手操作电脑
- 让助手拆解长项目为多步骤并由 worker agents 并行执行
- 查看 PC 温度、磁盘等传感器读数并获得解释
- 让助手管理 Discord 服务器的封禁与防刷屏

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenSteward is a Windows application. Inside it lives an AI assistant with full control of the PC it runs on. You
> L40: - **You stay in charge.** Every action goes through a permission gate and is written to an audit log. Looking runs;
> L132: |Their brain|OpenRouter|Pay as you go, from $5 of credit. A normal day of talking costs cents|Needed|

## 星数曲线

```mermaid
xychart-beta
    title "seed0001/jarvis-fast 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-19 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d702e182affc` · [字段定义](../../DATASET.md)*
