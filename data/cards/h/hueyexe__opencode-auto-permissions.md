# hueyexe/opencode-auto-permissions

⭐ 50 · TypeScript · MIT · 推送 2026-11-15 · [GitHub](https://github.com/hueyexe/opencode-auto-permissions) · 个人维护

**OpenCode 插件：模型自动审查 agent 权限请求**

面向 OpenCode 编码 agent 的权限审查插件，对接 stable 与 V2 两套权限协议，仅处理配置为 ask 的请求。机制上结合确定性安全规则与隔离的单步审查模型：明确禁止项与灾难性删除直接拒绝，sudo、强推、部署、凭证访问等上下文风险交由模型判断；审查会话无工具执行权，失败时回退会话模型一次，仍失败则拒绝请求并告知 agent 改用更安全方案。支持会话级审批、shadow 观察模式与 JSONL 诊断记录。通过 OpenCode 内置插件安装器安装，需重启生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则 + 单步审查模型的权限决策，审查会话无工具执行权
- 审查失败自动回退会话模型一次，最终失败则拒绝并给出理由
- 会话级 allow_session 审批，宽泛/危险操作自动降级为一次性批准
- shadow 模式与隐私最小化的 JSONL 诊断记录

## 适用场景

- 无人值守运行编码 agent 时自动处理权限请求
- 对部署、发布、凭证访问等操作做上下文审查
- 用 shadow 模式先观察再启用自动审批

## 场景标签

 · 领域:开发者工具/Agent 权限管理

## 证据(README 行号)

> L10: Automatic, context-aware permission review for OpenCode. Let routine work run normally, send riskier actions to a r
> L19: opencode plugin add opencode-auto-permissions

## 星数曲线

```mermaid
xychart-beta
    title "hueyexe/opencode-auto-permissions 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 34 --> 51
    line [35, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-06 35 → 2026-12-06 50（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `995733cbce1d` · [字段定义](../../DATASET.md)*
