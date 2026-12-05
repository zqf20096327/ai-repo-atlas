# hatayama/unity-cli-loop

⭐ 612 · C# · MIT · 推送 2026-12-04 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 LLM 工具通过 CLI 编译、测试并操作 Unity 项目的集成工具**

Unity CLI Loop（uloop）是一个 Unity 集成工具，使 AI agent 能在已有 Unity 项目中自主完成编译、运行 Test Runner、读取日志、编辑场景、截图核对 UI、在 Play Mode 中操作新功能等任务。核心工具包括 compile、run-tests、get-logs、pause-point（不改动代码即可在源码行暂停并读取变量）、hot-reload（不重编译即替换方法体）、execute-dynamic-code、模拟鼠标键盘输入与输入回放等。V3 起无需 Node.js 配置或端口管理，提供 CLI 自动更新与按项目选版本。支持 Unity 2022.3+，仅限 Editor 内使用。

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

- pause-point 支持不编辑代码在任意源码行暂停并读取当时变量
- hot-reload 无需属性标记即可在 Edit/Play Mode 替换方法体、新增成员与类
- PlayMode 自动化测试：模拟鼠标/键盘、拖拽、回放录制输入并核验游戏行为
- screenshot 可标注可点击 UI 元素与 3D 碰撞体的点击坐标

## 适用场景

- 让 Claude Code 等 LLM 工具在 Unity 项目中自主完成编译—测试—修错循环
- AI 通过截图核对并调整 UI 布局
- 录制并回放 Play Mode 输入做自动化游戏行为验证

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L25: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 
> L36: The official Unity CLI (`unity`) and `uloop` are not competitors: they cover different parts of the work, so you ca

## 星数曲线

```mermaid
xychart-beta
    title "hatayama/unity-cli-loop 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 582 --> 614
    line [588, 584, 597, 598, 600, 601, 602, 603, 605, 606, 609, 612, 612]
```

2026-11-02 588 → 2026-12-05 612（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `dd00486b5d4f` · [字段定义](../../DATASET.md)*
