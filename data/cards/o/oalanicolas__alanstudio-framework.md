# oalanicolas/alanstudio-framework

⭐ 57 · Python · MIT · 推送 2026-10-31 · [GitHub](https://github.com/oalanicolas/alanstudio-framework) · [官网](https://games.alanicolas.com/framework) · 个人维护

**面向 AI 协作游戏开发的轻量 harness：管理流程与证据**

自称非游戏引擎的 thin harness，用于在 AI 参与下创建、演进和产出游戏：共享流程概念、上下文选取、生产里程碑与证据记录，各游戏仍使用自己的 engine、规则与资产。核心是一个 Python CLI（scripts/game.py），提供 doctor、discover、start、guide、play/open、serve、note 等子命令，用于检查实验室目录、新建游戏、启动本地服务器并衔接 agent 的 game-dev skill 对话流程。macOS/Linux 运行，Python 3.10+，仅用标准库无额外依赖；harness 测试在涉及 package.json 时另需 Node/npm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- python3 scripts/game.py 一套 CLI：doctor/discover/start/guide/play/serve
- 可配合 agent 的 game-dev skill 通过对话创建与迭代游戏
- 仅依赖 Python 3.10+ 标准库，无安装依赖
- serve 子命令后台启动项目声明的服务器并记录 PID/端口/commit

## 适用场景

- 用自然语言向 agent 描述并迭代一个游戏创意
- 在一个包含多个游戏的实验室目录中检查各游戏状态与缺失步骤
- 启动并管理本地游戏开发服务器，获取可访问 URL

## 场景标签

 · 领域:游戏开发/开发工具

## 证据(README 行号)

> L3: Harness thin para criar, evoluir e produzir games com IA. Compartilha conceitos,
> L13: Não é um motor. Não publica sozinho. Não mede diversão. Não promove marcos.
> L15: Executor para macOS/Linux, Python 3.10+; biblioteca padrão, sem instalação de

## 星数曲线

```mermaid
xychart-beta
    title "oalanicolas/alanstudio-framework 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-19", "2026-12-02", "2026-12-05"]
    y-axis "stars" 51 --> 58
    line [53, 52, 54, 55, 56, 57, 57]
```

2026-11-02 53 → 2026-12-05 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 low · 依据 README sha `6068565196ab` · [字段定义](../../DATASET.md)*
