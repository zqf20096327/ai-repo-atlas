# youssef-jad/GYO-AGENTS

⭐ 58 · TypeScript · 推送 2026-11-26 · [GitHub](https://github.com/youssef-jad/GYO-AGENTS) · [官网](https://github.com/youssef-jad/GYO-AGENTS#readme) · 个人维护

**为 AI 编码 agent 生成 AGENTS.md 并提供共享持久记忆的 MCP server**

由 MCP server 与独立 prompt 两部分组成：standalone prompt 在任意编码 agent 中基于代码库与 git 历史生成项目专属 AGENTS.md；MCP server 提供跨会话共享记忆、GYO Guardrails 规则检查（Stop hook 自动拦截违规改动并允许一次修复）、本地任务交接（Relay：checkpoint、claim、验证证据与过期回收）以及 11 个客户端模板。面向使用编码 agent 的开发者，用于团队约定执行与 agent 间工作移交。需 Git 与 Node.js 18+ 从源码构建，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成项目专属 AGENTS.md 的可复用 prompt（含 11 个客户端模板）
- GYO Guardrails：规则一次教学，Stop hook 自动检查 agent 改动
- GYO Relay：agent 间本地任务交接，验证证据绑定 commit 与工作区状态
- 共享记忆支持项目级与全局两种作用域

## 适用场景

- 让多个编码 agent 共享同一项目的约定与决策记录
- 在一个 agent 停止处 checkpoint 未完成工作，由另一 agent 验证后续接
- 通过 PR 评审与 CI 在团队内统一执行编码规范
- 为不同代码库批量生成并保持 AGENTS.md 更新

## 场景标签

`提示工程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **AI Agent Framework for Coding** - Generate instructions for your coding agent, share project knowledge, enforce te
> L7: Use the standalone AGENTS.md prompt in any coding agent, or connect the MCP server for shared memory, Guardrails, lo

## 星数曲线

```mermaid
xychart-beta
    title "youssef-jad/GYO-AGENTS 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30"]
    y-axis "stars" 29 --> 60
    line [31, 33, 34, 35, 36, 31, 40, 42, 43, 44, 45, 46, 47, 48, 47, 49, 53, 57, 58, 58]
```

2026-10-28 31 → 2026-11-30 58（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0a46d0acc2b4` · [字段定义](../../DATASET.md)*
