# robot-agent-exploration/rax

⭐ 484 · Apache-2.0 · 推送 2026-10-24 · [GitHub](https://github.com/robot-agent-exploration/rax) · [官网](https://robot-agent-exploration.com/) · 组织维护

**让编程 agent 驱动机器人并通过在线探索自我改进的开源框架**

RAX 是一个面向机器人 agent 的开源 harness：以冻结的通用编程 agent（Codex CLI、Claude Code、DeepSeek Harness、Kimi Code）通过感知与控制工具驱动机器人，无需人类示范，靠在线探索完成任务，并把成功的决策序列编译成可独立运行的控制器程序（README 称提速至 241×）。代码按仿真/真机设置分布在 10 个分支（RoboDojo、BEHAVIOR-1K、HumanoidArena、DexJoCo、LIBERO、Franka FR3、RB-Y1 等），支持 Docker 容器或原生两种运行方式；真机会话日志发布在 Hugging Face。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编程 agent 通过 MCP 工具接口驱动多种机器人本体（单臂、双臂、灵巧手、移动、人形）
- 探索经验编译为可脱离 agent 运行的 controller.py 程序
- 技能库（skills-lib）保存真机上学到的任务技能，附代码、前置条件与运行记录
- 支持容器与原生两种运行方式，真机采用分层安全与 e-stop 设计

## 适用场景

- 在 LIBERO、BEHAVIOR-1K 等仿真基准上评测机器人 agent 的探索与泛化能力
- 在 Franka 或 RB-Y1 真机上让 agent 通过探索学习操作任务
- 把 agent 学到的技能移植到新机器人本体
- 复用已发布的真机会话日志做研究分析

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L54: **RAX** (**R**obot **A**gent e**X**ploration) is an open-source framework for robot agents
> L56: Code, with a frozen model) drives a robot through perception and control tools, learns the
> L129: The harness (workspace generator, skills, launcher, sandbox, MCP frontend) never imports a

## 星数曲线

```mermaid
xychart-beta
    title "robot-agent-exploration/rax 星数(近 16 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 439 --> 488
    line [443, 444, 452, 454, 458, 462, 464, 465, 469, 471, 473, 474, 473, 480, 484, 484]
```

2026-12-14 443 → 2027-01-02 484（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `d6cb9b583c71` · [字段定义](../../DATASET.md)*
