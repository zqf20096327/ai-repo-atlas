# hatayama/unity-cli-loop

⭐ 615 · C# · MIT · 推送 2026-12-11 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 AI Agent 经 CLI 编译、测试并操作 Unity 项目的工具**

Unity 集成工具，供 Claude Code、Codex、Antigravity 等 LLM 工具通过 CLI 驱动 Unity 项目：AI 可执行编译、运行测试、读取日志、编辑场景、截图验证 UI，并在 PlayMode 中模拟鼠标键盘操作与回放输入。提供 pause-point（不停机断点读变量）与 hot-reload（运行中即时应用方法体修改）。以 Unity 包加 CLI 形式分发，V3 起无需 Node.js 与端口管理，CLI 按项目自动匹配版本下载。支持 Unity 2022.3+，仅限 Editor 内运行。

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

- compile/run-tests/get-logs/clear-console 构成自托管开发循环
- pause-point 不改代码停在源码行并读取当时变量
- hot-reload 无需属性标记即可应用方法体与新成员修改
- PlayMode 输入模拟：鼠标点击/拖拽/键盘，并支持录制回放

## 适用场景

- 让 AI Agent 自主完成 Unity 项目的编译-测试-修复循环
- 通过截图与 UI 模拟操作验证界面布局和新功能
- PlayMode 自动化测试与游戏行为验证
- 编辑器内查看场景层级并执行 C# 代码操作对象

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 597 --> 616
    line [598, 600, 601, 602, 603, 605, 606, 609, 612, 610, 614, 615, 615]
```

2026-11-14 598 → 2026-12-13 615（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `4b59f8f7e992` · [字段定义](../../DATASET.md)*
