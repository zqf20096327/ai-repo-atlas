# oalanicolas/alanstudio-framework

⭐ 59 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/oalanicolas/alanstudio-framework) · [官网](https://games.alanicolas.com/framework) · 个人维护

**用 AI agent 创建与迭代游戏的过程框架（非引擎）**

葡萄牙语的轻量 harness，用于创建、演进和生产与 AI 协作的游戏。不包含引擎：每个游戏继续使用自己的引擎、规则、素材与验证器；框架共享概念、生产流程、上下文选择、里程碑与证据。提供 CLI（doctor/discover/start/play/serve/note/next 等）管理多工作区游戏实验室，并通过 `game-dev` skill 在对话中驱动 agent 实现可玩循环。macOS/Linux 运行，Python 3.10+，仅标准库、无安装依赖。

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

- 通过 `game-dev` skill 以自然语言对话驱动 agent 创建与改进游戏
- CLI 工具链：doctor/discover/start/init/play/open/serve/note/next
- 多工作区实验室结构：规则与证据本地，recipes/templates/测试共享
- 仅 Python 标准库，无第三方依赖；serve 后台管理含 PID 与端口记录

## 适用场景

- 用 AI 对话方式从想法生成可玩的游戏循环并持续迭代
- 在已有游戏实验室中盘点每个项目的状态与缺口
- 统一管理多个游戏项目的 serve 进程与端口

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Harness thin para criar, evoluir e produzir games com IA. Compartilha conceitos,
> L13: Não é um motor. Não publica sozinho. Não mede diversão. Não promove marcos.
> L23: Com a skill `game-dev` disponível, descreva o que quer criar ou melhorar:

## 星数曲线

```mermaid
xychart-beta
    title "oalanicolas/alanstudio-framework 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-12-04 57 → 2027-01-02 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a09150b522f8` · [字段定义](../../DATASET.md)*
