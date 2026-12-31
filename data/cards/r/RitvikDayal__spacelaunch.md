# RitvikDayal/spacelaunch

⭐ 7 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RitvikDayal/spacelaunch) · [官网](https://ritvikdayal.github.io/spacelaunch/) · 个人维护

**语音控制电脑与 AI 会话的开源桌面代理**

用 Rust 编写的桌面 AI 代理，用户按住 orb 或 Ctrl+Space 说话即可操作：简单指令（滚动、开应用、约 50 个网站搜索）在本地直接执行不经 AI；表单填写、跨应用操作交给所选 AI。支持按应用授权、下单类按钮二次确认、Esc 双击中止；可通过'记住怎么做'把步骤存成可读改的文本文件，之后无 AI 重复执行；集中管理 Claude Code、Codex、OpenCode 会话并提供 MCP server 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 简单指令本地执行，不消耗 AI 调用
- 学到的任务步骤保存为可读改的文本文件，之后无 AI 也能重放
- 按应用授权与下单/删除类按钮二次确认的安全闸门
- 作为 MCP server 可被 Codex、Cursor、Claude Desktop 等调用

## 适用场景

- 用语音在应用里填写并保存表单
- 定时启动 Claude Code 会话跑测试并查看哪些会话需要我
- 让 AI 学会重复性操作后脱机自动执行

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: An open source AI agent for your computer, and a free alternative to OpenAI Skydive.
> L7: SpaceLaunch works in your apps, keeps track of your AI sessions and repeats what you teach it.
> L43: Use the plan you already pay for, your own key, or a local AI model with Ollama, llama.cpp or LM Studio. Connect yo

## 星数曲线

```mermaid
xychart-beta
    title "RitvikDayal/spacelaunch 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2026-12-31 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d259a4c8279e` · [字段定义](../../DATASET.md)*
