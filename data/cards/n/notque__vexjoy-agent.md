# notque/vexjoy-agent

⭐ 452 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/notque/vexjoy-agent) · [官网](https://vexjoy.com) · 个人维护

**为 AI 编码 CLI 提供技能路由、验证门与安全钩子的工具包**

面向 AI 编码 CLI 的工具包：以 /do 路由器把自然语言请求分类并分发到 43 个领域技能与 26 条流水线，配合测试门、评审流程与记录机制；/d 通过 TypeSafe Jev 做意图对齐校验，防止模型擅自改写用户请求；47 个硬钩子阻止直接提交 main、未过 CI 合并等不安全操作。支持 Claude Code、Antigravity、Codex 等 7 个运行时，通过 install.sh 安装到各运行时目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /do 路由器按任务规模选择主线程或子代理执行模式
- /d 基于 TypeSafe Jev 输出意图对齐回执并拦截不匹配分发
- 硬钩子阻止直接 commit main、未过 CI 合并、危险命令与凭据写入
- 跨 Claude Code/Antigravity/Codex/Factory/Reasonix/Hermes/Cline 运行时

## 适用场景

- 用自然语言驱动 Claude Code 完成调试、评审、发 PR 的完整流程
- 为 AI 编码代理强制加入测试与评审验证门
- 防止模型擅自扩大或缩小请求范围
- 在多个 AI 编码 CLI 间同步一套技能与钩子

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding CLIs fail in three predictable ways when left on autopilot: they ignore passive skill catalogs, cut verifi
> L9: 43 skills, 26 pipelines, 47 hooks, 164 scripts. Works across Claude Code (`/do`), Antigravity CLI (`/do`), Codex (`$
> L178: |Tier|CLI|Entry point|Support level|

## 星数曲线

```mermaid
xychart-beta
    title "notque/vexjoy-agent 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-01"]
    y-axis "stars" 442 --> 453
    line [443, 444, 443, 448, 449, 450, 451, 452, 452]
```

2026-10-29 443 → 2026-12-01 452（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `88c283771719` · [字段定义](../../DATASET.md)*
