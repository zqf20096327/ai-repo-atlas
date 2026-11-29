# georgevibing/conch-agent

⭐ 66 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/georgevibing/conch-agent) · [官网](https://conchagent.com) · 个人维护

**自托管个人 AI 助手：在一个应用接入你已有的各模型订阅**

运行在用户自己电脑上的助手应用（Electron 桌面端 + Node 网关 + React 前端），通过已有订阅登录或 API key 接入 Claude Code、Codex、GitHub Copilot、Gemini CLI、OpenRouter、Ollama 等多种模型来源。提供聊天卡片、技能、多 agent 协作、定时例程、浏览器操作、文件读写与四种权限模式；数据存于本地 ~/.conch，无账号与遥测。支持 macOS/Windows/Linux，可经一行脚本安装或从源码运行。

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

- 单一选择器接入多种模型来源，对话中可切换且断点自动续接
- 多 agent 在同一聊天中轮流协作，后台并行执行任务
- 自修复机制：监测缺失程序、遗留进程与过期登录并自动处理
- 四种权限模式与沙箱/容器/SSH 等执行位置选择

## 适用场景

- 把已有订阅的多个模型助手收进一个自托管入口
- 通过 Telegram/WhatsApp 等聊天软件随时调用个人助手
- 让助手按例程定时执行任务并管理日历邮件

## 场景标签

`AI 助手` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L110:  sign-in: Claude Code, Codex, GitHub Copilot, Gemini CLI, Grok. Keys from OpenRouter,
> L217: A small Node gateway on your machine drives every provider you connected and streams
> L29: Download it, open it, sign in with a plan you already pay for or paste a key. That is

## 星数曲线

```mermaid
xychart-beta
    title "georgevibing/conch-agent 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-22", "2026-11-29"]
    y-axis "stars" 61 --> 114
    line [109, 110, 108, 76, 69, 65, 66, 66]
```

2026-10-27 109 → 2026-11-29 66（-43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f926d3abd004` · [字段定义](../../DATASET.md)*
