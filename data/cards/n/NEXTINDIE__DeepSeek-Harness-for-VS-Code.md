# NEXTINDIE/DeepSeek-Harness-for-VS-Code

⭐ 15 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/NEXTINDIE/DeepSeek-Harness-for-VS-Code) · 个人维护 · 中文 README

**在 VS Code 内使用 DeepSeek Harness 的聊天与 agent 扩展**

该扩展将 DeepSeek Harness（dsh）服务器接入 VS Code，需先在终端运行 `npx @deepseek-ai/dsh web` 启动服务器后连接。提供原生 Chat 面板的 `@dsh` 聊天参与者、侧边栏与独立聊天窗口、计划模式、目标与待办面板、子代理状态、逐轮 Git 回滚（默认关闭、需启用插件）、权限分级切换、13 种语言界面。扩展定位为客户端 UI，核心能力来自 dsh 服务器端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 `@dsh` 聊天参与者，流式回复、工具调用与审批按钮
- 逐轮 Git 回滚：以隐藏 refs 快照工作区状态，支持 /redo 与检查点
- 工作区/后台任务/自动化任务面板与跨项目会话
- 13 种语言的界面，跟随或手动切换 VS Code 显示语言

## 适用场景

- 在 VS Code 内与 dsh agent 会话并审批工具调用
- 代码改动后按回合回滚工作区到之前状态
- 定时投递 prompt 的自动化任务管理

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **Before using this extension**: start the DeepSeek Harness server from your terminal first — the extension connec
> L11: Use DeepSeek Harness (`dsh`) directly in VS Code, alongside ChatGPT / Copilot: the built-in `@dsh` chat participant

## 星数曲线

```mermaid
xychart-beta
    title "NEXTINDIE/DeepSeek-Harness-for-VS-Code 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-26", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [15, 14, 15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a8b601a3de93` · [字段定义](../../DATASET.md)*
