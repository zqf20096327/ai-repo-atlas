# shellhaki/hstack

⭐ 17 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/shellhaki/hstack) · [官网](https://hstack.shellhaki.dev) · 个人维护

**为编码 agent 提供高级工程师流程习惯的技能集**

hstack 是一组面向 Claude Code、Muse Code、Codex、Hermes Agent 的 agent skills，把固定工作循环（理解、探索、计划、测试先行、构建、验证）、按任务路由的领域指南（UI/安全/数据/语言）和生产事故陷阱表编码为模型可加载的技能。提供 solo 模式（当前模型直接加载指南）与可选 team 模式（前沿模型定向更便宜的 worker，含 brief、计划审批、评审与至多一轮修正），另附 swarm 并行变体与隐藏测试评测集。通过 shell 脚本或 go install 安装 CLI 后链接到各宿主的技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 固定工作循环与按触发条件路由的领域指南
- trap 表：以单行规则编码生产级常见错误
- 可选 /hstack-team 编排：前沿模型定向廉价 worker
- 带隐藏测试的评测集，失败项转化为指南规则

## 适用场景

- 让小参数模型按工程流程完成编码任务
- 用前沿模型定向廉价 worker 降低 token 开销
- 为模型加载 Go/TypeScript/Python 领域指南
- 从代码库编译可复用的工具技能（hstack-learn）

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: hstack is a collection of agent skills for **Claude Code**, **Muse Code**, **Codex** and **Hermes Agent** that give 
> L17: Models fail at real engineering tasks less from missing knowledge than from missing process: coding before explorin

## 星数曲线

```mermaid
xychart-beta
    title "shellhaki/hstack 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6 --> 18
    line [7, 8, 9, 16, 17, 17]
```

2026-12-01 7 → 2026-12-30 17（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `11b72242b90f` · [字段定义](../../DATASET.md)*
