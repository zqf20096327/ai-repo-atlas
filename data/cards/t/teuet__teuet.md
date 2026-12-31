# teuet/teuet

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/teuet/teuet) · 个人维护

**多编码代理编排器：给定目标自动规划、验证、合并并全程可视**

以单个静态 Go 二进制分发的编码代理编排工具：将 Claude、Codex、Grok、Agy 等 CLI 代理组成机群，按声明的能力（tier、推理努力、节点能力）路由任务；L0 确定性内核是唯一状态写入者且不调用模型，交付经探测、跨供应商评审、审计后按精确 commit SHA 合并。所有目标、决策、证据与代码变更在 Work/Activity/Fleet/Insights 界面实时可见，审计与人工纠错可转化为 harness 规则提案，并支持一键回滚。当前版本 v0.10.0，官方声明 1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将多个厂商 CLI 编码代理编排为一个 superagent，按能力声明路由
- 确定性 L0 内核唯一写状态、不调用模型；合并绑定精确 commit SHA
- 审计与人工纠偏驱动的递归自我改进，规则提案可对比回滚
- 白盒可见性：每一步决策与证据实时展示，并提供只读公开 demo

## 适用场景

- 给一个开发目标让机群自动规划、实现、评审并合并
- 团队共享服务器上多人协作的长期自治编码任务
- 在不调用真实模型的情况下演练运行-评审-合并流程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: `teuet` turns a fleet of coding agents — Claude, Codex, Grok, Agy, or any CLI agent — into one superagent: give it a
> L11: - **Superagent:** Humans set OKRs and priorities, L3 supervisors break KRs into dossiers, stateless L2 coordinators
> L118: Real adapters launch a vendor CLI (claude, codex, grok, agy) instead of the

## 星数曲线

```mermaid
xychart-beta
    title "teuet/teuet 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bf70f5a3957d` · [字段定义](../../DATASET.md)*
