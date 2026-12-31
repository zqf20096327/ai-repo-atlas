# hatayama/unity-cli-loop

⭐ 630 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hatayama/unity-cli-loop) · 个人维护

**让 LLM 工具经 CLI 驱动 Unity 项目编译、测试与运行**

Unity 集成工具，通过 `uloop` CLI 让 Claude Code 等 LLM 工具在 Unity 项目内自主完成编译、运行测试、读取日志、场景编辑与 PlayMode 操作等开发循环任务，无需人工介入。核心机制包括无需改代码即可在任意源码行暂停并读取变量的 `pause-point`、不重编译即可将方法体修改热重载到运行中游戏的 `hot-reload`、带 UI 元素标注的截图与视频录制、性能分析，以及鼠标/键盘/输入回放的 PlayMode 自动化。V3 起移除 Node.js 安装与端口管理，按项目自动匹配 CLI 版本。仅支持 Editor 内运行，不支持构建后的成品游戏。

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

- `pause-point` 无需编辑代码即可在任意源码行暂停并读取当时变量
- `hot-reload` 无需属性标记即可热重载，可新增字段/属性/类/枚举
- 带可点击元素标注的截图与 MP4 录屏（可直接附到 GitHub issue/PR）
- `run-tests` 先编译再跑，支持 `--affected` 只跑受改动影响的测试

## 适用场景

- 让 AI agent 自主完成 Unity 项目的编译-测试-修复循环
- AI 操作游戏 UI 并截图/录屏验证实现效果
- PlayMode 下自动化输入测试与录制回放
- 定位慢帧对应的源码行并逐行测时

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Let an AI agent compile, test, and operate your Unity project from popular LLM tools via CLI.
> L23: Unity CLI Loop is a Unity integration tool designed so that **AI can drive your Unity project forward with minimal 
> L62: The official Unity CLI (`unity`) and `uloop` are not competitors: they cover different parts of the work, so you ca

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a0b219a45706` · [字段定义](../../DATASET.md)*
