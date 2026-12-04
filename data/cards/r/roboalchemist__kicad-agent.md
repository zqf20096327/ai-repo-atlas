# roboalchemist/kicad-agent

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/roboalchemist/kicad-agent) · 个人维护

**让 Pydantic AI agent 在 KiCad 中自动设计 PCB 并支持人工审阅回滚**

一个 AI 驱动 PCB 设计的研究型工具集：Pydantic AI agent 通过 CAD 工具（布局、布线、外框、覆铜、丝印）编辑真实 KiCad 10 板卡，每次编辑提交为设计仓库中的 git 版本；Web UI 实时串流板卡、agent 推理与版本，支持点击焊盘/走线/过孔留评论供 agent 下一轮读取，目标循环依据 DRC 数量、板卡尺寸等机器可校验标准持续运行。要求 macOS、KiCad 10、Python 3.12、uv 与 Node 22+，UI 可选，支持 CLI 无头运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 的每次编辑都是 git commit，UI、agent 与用户共享同一版本语义
- 评论 pin 锚定到焊盘/走线/过孔，开放评论可作为机器可校验的目标条件
- 内含 25 条规则与技能的 PCB 知识库，作为 agent 上下文加载
- 支持 CLI 无头运行、--supervised 破坏性操作前确认与对话线程续接

## 适用场景

- 用自然语言描述目标，让 agent 自动完成布局布线直到 DRC 通过
- 在板卡上点击留评论，让 agent 按审阅意见迭代修改
- 用 CLI 无头模式跑目标循环，直到达标或预算耗尽
- 参考 demo 流程了解从元件搜索到 DRC 干净板卡的纯 Python 布局库用法

## 场景标签

 · 领域:EDA/硬件设计工具

## 证据(README 行号)

> L3: **An agent that designs PCBs in KiCad while you watch, comment, and roll back.**
> L5: kicad-agent is a research harness for AI-driven board design. A Pydantic AI agent edits a
> L16: - **Headless agent core** (`harness/`) — Pydantic AI agent with KiCad tools, a git-versioned

## 星数曲线

```mermaid
xychart-beta
    title "roboalchemist/kicad-agent 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `664c61ca97a0` · [字段定义](../../DATASET.md)*
