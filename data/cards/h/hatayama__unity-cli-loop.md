# hatayama/unity-cli-loop

⭐ 630 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 LLM 工具经 CLI 驱动 Unity 项目编译、测试与运行**

Unity 集成工具，通过 CLI 让 LLM 工具在现有 Unity 项目中自主执行编译、运行测试、读取日志、编辑场景、截图核对 UI、热重载代码、在任意源码行暂停读取变量等操作，覆盖 Edit Mode 与 Play Mode（模拟鼠标键盘输入、录制 MP4/WebM 视频）。支持与官方 Unity CLI 并用，要求 Unity 2022.3+，仅能在 Editor 内工作，不支持操作已构建的游戏。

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

- pause-point 可不改代码停在任意源码行读取变量定位原因
- hot-reload 无需属性标记即可热重载方法体并新增字段/类
- screenshot --annotate-elements 标注可点击 UI 元素并给出坐标
- record-video 录制 Game/Editor 窗口为 MP4/WebM 可附于 PR

## 适用场景

- 让 AI agent 自主完成 Unity 项目的编译-测试-修错循环
- AI 通过截图与输入模拟在 Play Mode 验证游戏行为
- 录制 AI 操作游戏过程的视频用于代码审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 604 --> 632
    line [606, 609, 612, 610, 614, 615, 617, 618, 621, 624, 628, 630]
```

2026-12-02 606 → 2026-12-31 630（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6dddfd994259` · [字段定义](../../DATASET.md)*
