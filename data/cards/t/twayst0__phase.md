# twayst0/phase

⭐ 3 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/twayst0/phase) · 个人维护 · 中文 README

**让 Windows/Linux/macOS 用户用语音指挥 AI 操作电脑**

一个本地运行的语音控制与 computer-use 客户端：用户说话即可打开应用、搜索、播放、输入等。一部分内置命令无需语言模型直接执行（土耳其语短语最多，英语次之）；其余任务交给用户已有订阅的 agent（Antigravity CLI、Claude Code、Codex、Gemini CLI），phase 提供屏幕读取（UI Automation + OCR）与 observe/act/screenshot 等工具。也可作为 stdio MCP server 被任意 MCP 客户端调用。无服务器、无遥测、无 API key；Rust 编写，提供安装包，敏感操作前弹出确认卡片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两种接入方式：phase 启动 agent，或作为 stdio MCP server 被客户端连接
- 内置命令不需语言模型即可执行，带唤醒词与 40+ 语言语音识别
- Skill 为 Markdown 文件，可自定义触发词与步骤
- 风险操作确认卡片、撤销、密码管理器与加密钱包中不运行

## 适用场景

- 用语音让 AI 代为操作桌面上的应用和网页
- 让已有 Claude/ChatGPT/Google 订阅直接控制电脑，不另购 API
- 编写 Markdown skill 让重复任务按步骤自动完成

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Say what you want done on your computer. phase does it on the screen, and you watch.
> L105: **phase starts the agent.** Choose it in the bar. phase runs the command-line tool of your plan in the background 
> L114: **Your agent starts phase.** phase is an MCP server over stdio, so any MCP client can use your PC through it:

## 星数曲线

```mermaid
xychart-beta
    title "twayst0/phase 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d1853f1ff219` · [字段定义](../../DATASET.md)*
