# xianyu-sheng/Xenon

⭐ 74 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**核验 AI 编码代理**

AI 编码代理的验证与审计工具：对照 Git 工作区检查代理会话日志中的声明，区分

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

- 审计外部代理会话日志，分离声明与工作区实测（matched/contradicted/out_of_scope）
- 以 MCP server 形式提供 5 个工具（run_task/verify/evidence/blocking_reason/audit），默认只读且 fail-closed
- append-only 证据账本与 hash 链，七条内核不变量，回放产生字节一致投影
- 适配 Claude Code、Codex、DeepSeek Harness、Pi、OpenHands、SWE-agent 六种会话格式

## 适用场景

- 代理声称完成任务后，核验文件改动是否真实发生
- 在 Claude Code/DeepSeek Harness 中注册 MCP 工具，代理回答前先做证据检查
- 审计他人代理会话日志中的矛盾与不可验证声明
- 复现并断言审计结论（离线、无需 API key）

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: Use **Audit** to compare a session log with Git, or call **MCP** to check file changes before an agent answers.
> L55: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L88: Xenon exposes one way to run a task and four ways to answer "does that claim count?" for other agents:

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 75
    line [55, 56, 57, 56, 70, 71, 73, 69, 71, 72, 73, 74, 74]
```

2026-12-03 55 → 2027-01-01 74（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `212bd3af651c` · [字段定义](../../DATASET.md)*
