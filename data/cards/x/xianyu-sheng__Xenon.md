# xianyu-sheng/Xenon

⭐ 71 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**给 AI 编码代理装上可验证底座：核验其声称是否属实**

Xenon 是一个面向 AI 编码代理的可验证执行框架（harness）：将代理会话日志的声明与 Git 工作区实际改动对照，输出 matched/contradicted/unverifiable 判定；同时以单循环内核（LoopRuntime + ToolGateway + Finalizer）运行任务，交付前做预检审计、账本记录与哈希链取证，不可验证项标记为 abstain。提供 Audit CLI 与只读 fail-closed 的 MCP 服务器（5 个工具），可注册到 Claude Code 等代理。审计与 MCP 默认检查不调用模型。README 声明为研究 beta，v1.2.0 后未在 SWE-bench 重测，勿用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将代理日志声明与工作区实测改动对照，输出冲突清单与结构化 JSON 报告
- 单一 LoopRuntime 内核：账本为唯一事实源，七条不变式，回放字节一致
- fail-closed 安全策略：写范围契约、一次性授权、git push 需显式人工批准
- 以 MCP 服务器暴露 xenon_verify/xenon_audit 等 5 个工具，可接入多种代理

## 适用场景

- 审计 Claude Code/Codex/OpenHands 等代理会话日志与实际改动是否一致
- 作为 MCP 服务器在其他代理回答前核验文件改动
- 需要可回放、可取证的任务交付与崩溃恢复流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Your agent says it's done. Xenon checks.
> L14: Use **Audit** to compare a session log with Git, or call **MCP** to check file changes before an agent answers.
> L48: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 54 --> 72
    line [56, 55, 56, 55, 56, 57, 56, 70, 71, 71]
```

2026-11-18 56 → 2026-12-17 71（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `45ab76201c30` · [字段定义](../../DATASET.md)*
