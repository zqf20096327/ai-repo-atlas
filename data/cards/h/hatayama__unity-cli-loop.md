# hatayama/unity-cli-loop

⭐ 624 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 AI Agent 通过 CLI 自动编译、测试与操作 Unity 项目**

Unity 集成工具，供 Claude Code、Codex 等 LLM 工具通过 `uloop` CLI 驱动 Unity 项目：AI 可自主编译并读取错误、运行 Test Runner（支持失败用例重跑）、检索/过滤控制台日志、编辑场景、截图标注可点击 UI 元素，并在不修改代码的情况下于任意源码行暂停读取变量（pause-point），或热重载方法体修改到运行中的游戏。支持 Unity 2022.3+，V3 起无需 Node.js 与端口管理，每个项目自动下载匹配版本的 CLI runner。仅工作于 Editor 侧（含无窗口 batch 模式），不控制运行中的 Player 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pause-point 无需改代码即可在源码行暂停并读取变量
- hot-reload 在 Play Mode 中即时应用方法体与新字段修改
- screenshot 标注可点击 UI 元素与 3D collider 坐标
- PlayMode 自动化测试：模拟鼠标/键盘、录制与回放输入

## 适用场景

- 让 AI Agent 自主完成 Unity 项目的编译-测试-修错循环
- 用自然语言指令让 AI 搭建场景、操作对象并截图核对 UI
- 通过模拟输入在 Play Mode 中自动化验证游戏行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 
> L34: The official Unity CLI (`unity`) and `uloop` are not competitors: they cover different parts of the work, so you ca

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 600 --> 626
    line [602, 603, 605, 606, 609, 612, 610, 614, 615, 617, 618, 621, 624]
```

2026-11-24 602 → 2026-12-23 624（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3409cf5c197f` · [字段定义](../../DATASET.md)*
