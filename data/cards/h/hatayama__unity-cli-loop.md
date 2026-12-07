# hatayama/unity-cli-loop

⭐ 610 · C# · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 AI agent 通过 CLI 驱动 Unity 编译、测试与编辑器操作的工具**

面向 Unity 2022.3+ 项目的 AI 集成工具，通过 `uloop` CLI 从 Claude Code、Codex 等 LLM 工具驱动编辑器：编译、运行测试、读取日志、暂停在任意源码行读取变量、方法体热重载、场景编辑、截图核对 UI、模拟键鼠输入验证 PlayMode 行为。V3 版本移除了 Node.js 安装与端口管理需求，提供自动 CLI 更新与按项目版本选择。仅支持 Editor 内运行，不含 Player 构建；与官方 Unity CLI 覆盖不同分工。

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

- AI 自主编译-测试-查日志-修复的开发循环，支持 pause-point 源码行暂停读变量与 hot-reload 方法体热重载
- 截图标注可点击 UI 元素与 3D collider 坐标，供 AI 从截图精修界面
- PlayMode 自动化测试：模拟键鼠、拖拽、输入录制回放，无需窗口聚焦
- 与官方 Unity CLI 分工互补，典型搭配为 uloop 编辑器内循环 + unity CLI 做 CI

## 适用场景

- 让 AI agent 在 Unity 项目里自主编译、跑测试并根据日志修错
- 用自然语言驱动编辑器搭场景、操作对象并从截图核对 UI
- AI 操作新实现的功能验证其行为（按钮点击、拖拽、按键回放）

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 
> L34: The official Unity CLI (`unity`) and `uloop` are not competitors: they cover different parts of the work, so you ca

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 582 --> 614
    line [584, 597, 598, 600, 601, 602, 603, 605, 606, 609, 612, 610, 610]
```

2026-11-07 584 → 2026-12-07 610（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `05f096139ad3` · [字段定义](../../DATASET.md)*
