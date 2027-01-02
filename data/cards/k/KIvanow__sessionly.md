# KIvanow/sessionly

⭐ 274 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/KIvanow/sessionly) · [官网](https://sessionly.dev) · 组织维护

**本地记账 Claude Code/Codex/Cursor/Grok 会话的成本与留存率**

以本地优先方式为五种编码 agent（Claude Code、Codex、Cursor、Grok、OpenCode）的会话建账：通过钩子捕获工具调用、文件改动与费用，归一化为本地 SQLite 台账，并统计 agent 写入的行在后续文件和 PR 评审中的留存比例。捕获、解析与脱敏在本机完成，上传需显式连接服务器，源代码不上传。以 Rust 二进制发布（Linux/macOS），服务器端可选自托管或使用托管服务；ee/ 目录含商业特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五类 agent 会话归一化为同一记录格式
- 以行留存率（含 PR 评审后留存）替代代码行数指标
- 本地 SQLite 台账，可删除后由 sync --force 重建
- GitHub Action 报告 PR 中 agent 编写比例，双方只传哈希

## 适用场景

- 统计个人或团队使用编码 agent 的费用
- 评估 agent 生成代码在评审后的留存情况
- 在不上传源码的前提下汇总团队 agent 会话数据

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L22: Sessionly keeps a ledger of your Claude Code, Codex, Cursor, Grok and OpenCode sessions, on your own
> L55: - **Lab-neutral.** Sessionly is not any agent maker's tool. It reads every agent's sessions the
> L106: 1. **Capture.** A hook appends each agent event to a local file in 2–4 ms. It only observes: it

## 星数曲线

```mermaid
xychart-beta
    title "KIvanow/sessionly 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2027-01-02"]
    y-axis "stars" 179 --> 288
    line [189, 188, 277, 279, 278, 277, 276, 275, 274, 274]
```

2026-12-04 189 → 2027-01-02 274（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `71079b9c6a2b` · [字段定义](../../DATASET.md)*
