# hatayama/unity-cli-loop

⭐ 618 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 AI Agent 通过 CLI 驱动 Unity 编辑器完成编译测试与运行**

一个 Unity 集成工具，通过 CLI 和 MCP 让 LLM 工具（Claude Code、Codex 等）在 Unity 项目内自主执行编译、运行 Test Runner、读取日志、编辑场景、截图验证 UI 布局、PlayMode 输入模拟等任务。核心机制包括 hot-reload（免重编译应用方法修改）、pause-point（不修改代码在源行暂停并读取变量）、execute-dynamic-code（在编辑器内运行 C# 语句）。要求 Unity 2022.3+，V3 起按项目自动下载匹配版本的 CLI runner，无需 Node.js 设置或端口管理。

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

- AI 自主开发循环：compile/run-tests/get-logs/pause-point/hot-reload
- 编辑器操作：场景构建、对象操作、基于截图的 UI 修改（execute-dynamic-code、screenshot）
- PlayMode 自动化测试：模拟鼠标键盘、输入回放、行为验证
- 与官方 Unity CLI（unity）覆盖不同分工，可同时使用

## 适用场景

- 让 AI Agent 自主完成 Unity 项目的编译-测试-修错循环
- 通过自然语言工具驱动编辑器搭建场景和调整 UI
- 对刚实现的功能用 AI 模拟输入做 PlayMode 验证

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 600 --> 619
    line [601, 602, 603, 605, 606, 609, 612, 610, 614, 615, 617, 618, 618]
```

2026-11-21 601 → 2026-12-20 618（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `580edbdd751c` · [字段定义](../../DATASET.md)*
