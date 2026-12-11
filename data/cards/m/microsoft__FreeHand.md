# microsoft/FreeHand

⭐ 9,395 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**给前沿模型极简外壳的命令行编码 Agent 框架**

Microsoft Research AgentOpt 系列中的 agent harness：只给模型约 200 词的描述性运行时提示、一个 bash 工具、由模型自行管理上下文，并附上下文/成本/用时仪表；对比传统 harness 的长提示与预设计工具，把策略、超时与记忆决策交给模型。支持终端、浏览器与桌面应用三种界面，可经 ACP 暴露给编辑器。限制：面向前沿模型，弱模型下效果不及传统 harness；无沙箱与审批提示，命令以用户权限直接执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅一个 bash 工具与约 200 词提示，模型自管上下文与超时
- 终端/浏览器/桌面三界面，支持流式 Markdown、会话恢复、按轮撤销与 HTML 导出
- freehand acp 以 ACP v1 暴露给编辑器等本地客户端
- 五个基准、三个模型家族的评测结果与论文开源

## 适用场景

- 在前沿模型上跑终端编码与自动化任务
- 想减少 harness 预设规则对模型的干预
- 在容器/VM 中托管不可信代码的 agent 执行环境

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L115: For weaker models these presets are a crutch; for frontier models they become a cage. Freehand follows one rule:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 106 --> 10239
    line [950, 1701, 2458, 3388, 6184, 9395, 9395]
```

2026-12-04 950 → 2026-12-11 9,395（+8,445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5d5ca1a0f066` · [字段定义](../../DATASET.md)*
