# hatayama/unity-cli-loop

⭐ 610 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 LLM 工具通过 CLI/MCP 驱动 Unity 编辑器编译、测试与操作**

Unity 集成工具（uloop 命令），供 Claude Code、Cursor、Codex、GitHub Copilot 等 LLM 工具以 CLI/MCP 方式驱动已有 Unity 项目：编译并读取错误、运行 Test Runner、检索日志与对话框、编辑场景、截图校验 UI、PlayMode 中模拟键鼠与录制/回放输入，并支持不重编译的热重载与在任意源码行暂停读取变量。V3 起无需 Node.js 环境与端口管理，支持按项目选择 CLI 版本。与官方 Unity CLI 分工不同：uloop 专注打开的 Editor 内的循环，支持 Unity 2022.3+。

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

- AI 自主编译、测试、读日志并定位问题（pause-point 可不改动代码在源码行暂停读变量）
- hot-reload 无需属性标记即可在 Play Mode 中应用方法体修改
- PlayMode 自动化测试：模拟鼠标/键盘、回放录制输入、截图并标注可点击 UI 坐标
- 提供与官方 Unity CLI 的逐任务对比表（多项实测数据）

## 适用场景

- 让 AI agent 在已有 Unity 项目中自主完成编辑-编译-测试循环
- 通过对话指令搭建场景、操作对象并依据截图调整 UI
- AI 驱动 PlayMode 测试：点击按钮、拖拽元素、回放输入验证游戏行为

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L25: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 
> L36: The official Unity CLI (`unity`) and `uloop` are not competitors: they cover different parts of the work, so you ca

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 582 --> 614
    line [584, 597, 598, 600, 601, 602, 603, 605, 606, 609, 612, 610]
```

2026-11-06 584 → 2026-12-06 610（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4ee08339138d` · [字段定义](../../DATASET.md)*
