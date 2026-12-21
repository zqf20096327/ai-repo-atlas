# felan-ai/felan

⭐ 21 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/felan-ai/felan) · 组织维护

**面向开发者的开源编码 agent，以成本可测、结果可验证方式完成软件任务**

Felan Code 是本地终端编码 agent，围绕“优化只有在任务仍成功时才算数”的规则设计：通过模型路由（Prewalk 规划-实现交接）、渐进式上下文、压缩工具输出、显式任务状态等扩展降低成本，并以 /savings 报告估算节省。支持 TUI、text、json、ACP、headless 等运行模式，经 npm 分发，需 Node.js 22.19+。README 声明其非沙箱，以当前用户权限运行。与 felan.ai 云平台共享可移植核心但宿主边界不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型路由：Prewalk 同会话内从规划模型切换到实现模型
- 渐进式嵌套 AGENTS.md/CLAUDE.md 上下文发现与作用域子 agent
- 工具输出压缩与 RTK 命令重写，保留失败与完整 JSON
- /savings 与 felan savings 报告估算的 API 等价成本节省

## 适用场景

- 在终端里委托 agent 检查项目、解释测试运行方式并执行软件任务
- 用异步子 agent 与任务图并行处理带依赖关系的开发工作
- 在受控基准中比较不同扩展配置的成本与正确性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  An open-source, model-portable coding agent built for cost-efficient,
> L99: Felan Code treats correctness as the constraint and cost as the optimization target.
> L121: `@felan-ai/felan` is the package for Felan Code, the account-free local terminal

## 星数曲线

```mermaid
xychart-beta
    title "felan-ai/felan 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `daf1cb72a2b4` · [字段定义](../../DATASET.md)*
