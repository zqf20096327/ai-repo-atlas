# xianyu-sheng/Xenon

⭐ 73 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**核验 AI 编码代理"完成"声明的审计与 MCP 工具**

Xenon 是一个可验证的 AI 编码代理外壳：对照 Git 工作区核验代理会话日志中的声明，区分"日志声称"与"工作区实测"，输出 matched/contradicted/unverified 判定；同时以 MCP 服务器形式向 Claude Code、Codex、DeepSeek Harness 等代理提供验证工具。安全机制上采用确定性策略裁决、只读默认、fail-closed 审批、append-only 账本与哈希链。面向使用编码代理的开发者。当前为研究 beta，未在 SWE-bench 上重新基准测试，声明不可用于生产。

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

- 审计外部代理会话日志：分离声明与工作区实测，输出冲突与未证实清单
- 作为 MCP 服务器暴露 xenon_verify/xenon_audit 等 5 个验证工具，只读且 fail-closed
- append-only 账本 + 哈希链，同前缀重放产生字节一致投影
- 适配 Claude Code/Codex/DeepSeek Harness/Pi/OpenHands/SWE-agent 六种日志格式

## 适用场景

- 代理声称完成任务后，核验文件改动是否真实发生
- 在 Claude Code/DeepSeek Harness 中挂载验证工具，回答前检查变更
- 审查他人代理会话中未被证实的声明与债务

## 场景标签

`模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: Use **Audit** to compare a session log with Git, or call **MCP** to check file changes before an agent answers.
> L55: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L88: Xenon exposes one way to run a task and four ways to answer "does that claim count?" for other agents:

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-22"]
    y-axis "stars" 54 --> 74
    line [55, 56, 55, 56, 57, 56, 70, 71, 73]
```

2026-11-23 55 → 2026-12-22 73（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2be4e21ab97c` · [字段定义](../../DATASET.md)*
