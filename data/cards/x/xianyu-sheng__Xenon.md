# xianyu-sheng/Xenon

⭐ 71 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**核验 AI 编码代理声明是否属实的审计与 MCP 工具**

Xenon 是一个可验证性工具层：当编码代理宣称完成任务后，它将代理的会话日志声明与 Git 工作区实际变更逐条比对，区分『已证实』『矛盾』『无法核验』。核心机制是 append-only 账本与哈希链、单一 LoopRuntime 内核、确定性 Policy/Finalizer（git push 与破坏性命令需人工批准、无审批通道时 fail-closed）。除独立 CLI 外，还以 MCP 服务器形式供 Claude Code 等代理调用，或作为 DeepSeek Harness 插件安装。声明处于 research beta，未在 SWE-bench 重新基准测试，README 明确提示勿用于生产。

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

- 将代理声明与工作区实测变更比对，输出 matched/contradicted/out_of_scope 判定
- append-only 账本 + 哈希链，支持按 ID 回放并产出逐字节一致的结果
- 确定性策略层：git push、破坏性命令须人工批准，无审批通道时 fail-closed
- 以 MCP 服务器（4 个核验工具）或 DeepSeek Harness 插件接入其他代理

## 适用场景

- 代理报告完成后，审计会话日志与 Git 工作区是否一致
- 在 Claude Code / DeepSeek Harness 中挂载 MCP 工具，交付前核验文件改动
- 要求代理只读、fail-closed 运行的安全敏感工作区

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12:  Your agent says it's done. Xenon checks.
> L55: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L91: xenon mcp-serve --workspace /path/to/repo --permission read-only

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 54 --> 72
    line [55, 56, 55, 56, 57, 56, 70, 71, 71]
```

2026-11-22 55 → 2026-12-21 71（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e50d9b7d423` · [字段定义](../../DATASET.md)*
