# ghost-in-the-droid/android-agent

⭐ 450 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ghost-in-the-droid/android-agent) · [官网](https://ghostinthedroid.com) · 组织维护

**给 AI agent 一个真实手机的设备控制框架（Android/iOS）**

开源 Python 框架，通过 ADB 控制 Android、通过 Appium + WebDriverAgent 控制 iOS，为任意 LLM agent 提供读屏、点按、滑动、输入等 66 个 MCP 工具。平台、大脑（LLM）、驱动方式三者均可替换：支持 Claude Code 订阅登录、Anthropic/OpenRouter API、Ollama/llama.cpp 本地推理及手机端侧模型。已知工作流编译为 YAML+Python 技能以便零 LLM 调用回放，内置 Skill Hub 社区技能注册表、多设备手机农场与任务队列。面向开发者与自动化用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 66 个 MCP 工具，任意 MCP 客户端可接入控制真实设备
- 平台/大脑/驱动三列可组合替换，含 Docker+KVM 模拟器池
- 技能机制：已知流程编译为 YAML+Python 回放，零 LLM 调用
- Skill Hub 提供 113 个应用的 117 个社区技能，CLI 一键安装

## 适用场景

- 让 Claude Code/Cursor 等 agent 直接操作真实手机完成 App 任务
- 用旧手机搭自动化农场，批量排队执行应用操作
- 在手机端侧运行模型，飞行模式下完成设备内闭环自动化
- 录制回放常见 App 操作，把已知流程从 LLM 依赖中剥离

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L32: **Ghost is the body.** It gives any LLM agent a real Android phone or iPhone: it reads the screen, taps, swipes, an
> L77: Open-source Python framework for controlling Android and iOS devices from one agent harness. Android runs through A
> L224: Ghost ships an MCP server with **66 tools** for real-device control. Any MCP-compatible client can use them. Andro

## 星数曲线

```mermaid
xychart-beta
    title "ghost-in-the-droid/android-agent 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 436 --> 451
    line [438, 439, 438, 437, 439, 441, 444, 445, 446, 445, 446, 447, 449, 450, 450]
```

2026-12-03 438 → 2027-01-01 450（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `ab0e2552d2a8` · [字段定义](../../DATASET.md)*
