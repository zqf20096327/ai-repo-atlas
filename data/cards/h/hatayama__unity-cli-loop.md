# hatayama/unity-cli-loop

⭐ 630 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 AI Agent 通过 CLI 编译、测试并操作 Unity 项目**

面向 Unity 开发者的 CLI/MCP 集成工具：让 Claude Code、Codex 等 LLM 工具驱动 Unity 项目完成编译、运行 Test Runner、读取日志、场景编辑、截图校验 UI 与 PlayMode 自动化操作。V3 移除 Node.js 设置与端口管理，提供 hot-reload（无需标注属性的方法体热重载）、pause-point（在源码行暂停并读取变量）、录屏、元素标注截图、逐行性能分析等官方 Unity CLI 没有的命令；仅支持 Editor 内运行，不支持操作构建产物。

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

- pause-point：无需改代码即可在任意源码行暂停并读取当时变量
- hot-reload：无需 [MethodReload] 属性即可编辑方法体并即时应用到运行中的游戏
- record-video：录制 Editor/Game 视图为 MP4（Linux 为 WebM），可附到 GitHub issue
- screenshot --annotate-elements：截图并标注可点击 UI 元素坐标

## 适用场景

- 让 AI Agent 在 Unity 项目里自主完成编译、跑测试、查日志、修复问题
- AI 通过截图与输入模拟验证新功能的实际运行效果
- 录制 Agent 操作游戏的视频附到 PR 供人复核
- 在 Editor 保持打开的情况下只运行受改动影响的测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 607 --> 632
    line [609, 612, 610, 614, 615, 617, 618, 621, 624, 628, 630, 630]
```

2026-12-03 609 → 2027-01-01 630（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d61262aacf0b` · [字段定义](../../DATASET.md)*
