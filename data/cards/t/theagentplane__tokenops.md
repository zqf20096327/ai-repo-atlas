# theagentplane/tokenops

⭐ 85 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 组织维护

**为多智能体系统提供按 run 的 token 预算治理**

TokenOps 是 Python 包（PyPI 名 agent-tokenops），为整个 agent 工作流设置单一预算，并在每次模型调用前检查与执行预算策略，超限可抛出 Halt。内置十种策略且支持自定义，工具调用也计入消耗。单进程内传配置即可用，无需服务器；跨进程共享预算需接入 AgentPlane 控制平面（其自带配置、共享账本与网页界面，TokenOps 本身不含服务器与 UI）。面向构建多 agent 应用的开发者。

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

- 以 run（完整 agent 工作流）为单位设置单一预算，每次调用前强制执行
- 内置十种策略并可扩展自定义策略与执行器
- 工具调用同样计入预算消耗
- 提供 Claude Code 插件分析本地会话日志的用量分布

## 适用场景

- 为多步骤 agent 工作流设置预算上限并在超支前停止
- 多个 agent 进程共享一份预算账本
- 按 agent 统计每次运行的 token 花费

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L36: a single budget for the whole workflow and enforces it before every step,
> L147: TokenOps is not a gateway or a tracing dashboard. It governs the **run**, a full agent workflow, and sits alongsid

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-03", "2026-12-05"]
    y-axis "stars" 82 --> 86
    line [85, 83, 84, 85, 85]
```

2026-11-02 85 → 2026-12-05 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f1699da58df4` · [字段定义](../../DATASET.md)*
