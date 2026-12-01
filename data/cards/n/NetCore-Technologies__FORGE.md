# NetCore-Technologies/FORGE

⭐ 3 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/NetCore-Technologies/FORGE) · [官网](https://netcore-technologies.github.io/FORGE/) · 组织维护

**面向小型团队的本地代码验证与 agent 工具策略 CLI 工作台**

FORGE 是一个本地优先的开发者工作台 CLI，面向小型团队与开源维护者，提供仓库就绪检查、lint/typecheck/test/build 脚本运行、基于 allow/deny 清单的工具策略判定、HMAC-SHA256 webhook 签名验证以及本地 JSONL 事件日志。运行时零依赖，仅需 Node.js 22.14+。guard 命令目前只是策略评估器，尚未拦截 agent 工具调用或做进程沙箱；Control Center 与 webhook 回放等均为计划中功能。npm 包尚未发布，需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- forge verify 按 lint/typecheck/test/build 顺序运行 npm/pnpm/Yarn/Bun 项目脚本
- forge guard 基于显式 allow/deny 清单做默认拒绝的工具策略判定
- forge hooks verify 验证 HMAC-SHA256 签名，限制 5 MiB 负载并恒定时间比较
- forge init 生成本地 JSONL 事件日志，不记录原始命令输出

## 适用场景

- 提交前运行项目 lint、类型检查、测试与构建脚本
- 为 agent 工具调用制定显式的允许/拒绝策略清单
- 本地验证 webhook 请求签名并留存执行证据
- 审计开源仓库的发布就绪状态（无脚本执行、无网络调用）

## 场景标签

 · 领域:开发者工具/安全与自动化

## 证据(README 行号)

> L7: A local-first developer workbench for project verification, automation guardrails, webhook signature validation and 
> L33: |`forge guard check --tool NAME`|Evaluates a tool name against explicit allow/deny lists; deny takes precedence.|Av
> L78: The guard command is a policy decision evaluator. It does not yet intercept agent tool calls, sandbox processes or 

## 星数曲线

```mermaid
xychart-beta
    title "NetCore-Technologies/FORGE 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `843583461bb1` · [字段定义](../../DATASET.md)*
