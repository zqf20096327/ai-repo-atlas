# sarvarbekabdupattoyev/dictator-win

⭐ 1,297 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sarvarbekabdupattoyev/dictator-win) · [官网](https://diktator.uz/) · 个人维护

**Windows 开源 AI agent：桌面/Chrome/文件控制与 Telegram 任务**

面向 Windows 用户的免费开源 AI agent，可操作桌面应用、文件与 Chrome，通过 Windows UI Automation 控制应用，并支持 Telegram 账号与自建 bot 下发任务。运行方式分原生模式与 Docker Desktop 内 Debian 容器隔离模式，所有模型请求经内置代理转发。可选云端或本地模型，支持 MCP 工具、技能包、Deep Memory（Hindsight + PostgreSQL 存本机）与本地 Whisper 语音输入。通过 Releases 的安装器分发，支持静默安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows UI Automation 控制 app/文件，Chrome 网页操作
- 原生或 Docker Debian 容器两种运行模式，容器可禁网络
- Telegram 账号与 bot 双通道任务下发，Allow/Ask/Never 权限规则
- 本地 Whisper 听写与 Hindsight+PostgreSQL 的 Deep Memory 图

## 适用场景

- 用自然语言让 agent 操作电脑里的应用和文件
- 出门时通过 Telegram bot 给家里的 PC 派任务
- 定时/后台执行重复任务并在活动日志里审查
- 在隔离容器里运行 agent 降低对系统的直接访问

## 场景标签

`Agent 记忆` `GUI 自动化` `语音识别` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Dictator is a free, open-source AI agent for Windows. Ask it to work with desktop apps, Chrome and files, summarize 
> L16: |**Isolated execution**|Run Hermes in a Debian container through Docker Desktop, with a separate workspace and conf
> L20: |**Models and extensions**|Use cloud or local models, add MCP tools and enable individual items from scanned skill 

## 星数曲线

```mermaid
xychart-beta
    title "sarvarbekabdupattoyev/dictator-win 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 697 --> 1351
    line [751, 758, 755, 819, 821, 826, 827, 829, 828, 829, 1297]
```

2026-12-05 751 → 2026-12-17 1,297（+546）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e6ed20f8f1f0` · [字段定义](../../DATASET.md)*
