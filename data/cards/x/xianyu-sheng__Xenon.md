# xianyu-sheng/Xenon

⭐ 71 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**为 AI 编码代理提供声明与实际改动核验的审计工具**

Xenon 以审计与 MCP 服务器两种形态运行：读取 Claude Code、Codex、DeepSeek Harness、Pi、OpenHands、SWE-agent 等代理的会话日志，与 Git 工作区对比，区分声明与实测改动，输出 matched/contradicted/out_of_scope 判定。机制上采用单一 LoopRuntime 内核、追加式账本、证据哈希链与确定性校验，不用 LLM 评审；默认只读且 fail-closed。需 Python 3.10–3.12 与 Node.js 20+，声明为 research beta，不可用于生产。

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

- 审计外部代理日志：将声明与工作区实测改动对比并输出冲突清单
- 以 MCP 服务器形式提供 xenon_verify/xenon_evidence/xenon_audit 等 5 个工具
- 追加式账本+哈希链，同一账本前缀重放得到字节一致的投影
- 确定性策略与审批控制副作用，git push 与破坏性命令需人工批准

## 适用场景

- 核对编码代理声称的文件改动是否真实发生在工作区
- 在代理回答前通过 MCP 校验文件变更
- 需要可重放审计证据的代理工作流

## 场景标签

 · 领域:AI 编码工具/代理基础设施

## 证据(README 行号)

> L49: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L85: xenon mcp-serve --workspace /path/to/repo --permission read-only
> L209: Requires **Python 3.10–3.12** and **Node.js 20+** (the interactive UI is a TypeScript front-end; the wheel ships i

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 54 --> 72
    line [55, 56, 55, 56, 57, 56, 70, 71, 71]
```

2026-11-19 55 → 2026-12-18 71（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d0f0110216f8` · [字段定义](../../DATASET.md)*
