# fathom-lab/styxx

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fathom-lab/styxx) · 组织维护

**核验 AI agent 自述与实际提交差异的工具集**

styxx 将 agent 对自身工作的总结视为声明、将代码 diff 视为证据，提供 diff gate 逐条标记声明为 ok/CONTRADICTED/?；另含 OATH 文档数字核对、preflight 语气审计、sworn 收据复核、deletelog 工作区变更记录、MCP 服务器等组件。README 逐项公开精度测量结果与失败项（如 EXTERNAL-1 精度 0.23，路径类指控已从发布代码中撤下），并给出预注册标准、收据链接与外部复现脚本。面向开发 AI agent 并需审计其行为的团队。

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

- diff gate 对 agent 总结与 diff 逐条比对并给出理由
- 公开预注册精度下限与失败结果（EXTERNAL-1 精度 0.23）
- 每条测量附收据（receipt），含 erratum 与外部复现账本
- 提供 GitHub Action、commit-msg hook 与 MCP 服务器（14 工具）

## 适用场景

- 核查 agent 提交的 PR 总结是否与实际 diff 一致
- 核对文档中的数字是否与已提交的结果文件匹配
- 记录 agent 会话中 diff 之外的文件增删与隐藏编辑

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L12: **An AI agent's summary of its own work is a claim. The diff is the evidence. styxx reads one against the other, an
> L80: "Runs" means the command runs and does what it says. It does not mean the result is accurate: each item says whethe

## 星数曲线

```mermaid
xychart-beta
    title "fathom-lab/styxx 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `36124c6b4098` · [字段定义](../../DATASET.md)*
