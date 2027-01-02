# omnigent-ai/omnigent

⭐ 12,006 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/omnigent-ai/omnigent) · [官网](https://omnigent.ai) · 组织维护

**统一编排多种 AI 编码 agent 的开源元框架**

Omnigent 定位为 meta-harness，为 Claude Code、Codex、Cursor、OpenCode、Goose、GitHub Copilot、Devin 等多种 agent 以及用户自定义 YAML agent 提供统一编排层：可在同一会话混合多个 agent、互换 harness 而无需重写、通过策略控制审批/花费上限/工具范围，并用 bwrap/seatbelt/Job Object 做沙箱隔离。会话跨终端、浏览器、手机与 macOS 桌面应用实时同步，支持 Modal、E2B、Kubernetes 等云沙箱运行。README 标注状态为 alpha，需 Python 3.12+。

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

- 同一会话混合编排多种 harness 与自定义 YAML agent
- 策略治理：风险操作审批、花费上限、工具访问限制
- 会话跨终端/浏览器/手机/macOS 桌面应用实时同步
- 支持 Modal/E2B/Kubernetes/Databricks 等云沙箱运行

## 适用场景

- 在终端、浏览器和手机之间接续同一个 agent 会话
- 让一个 agent 审查另一个 agent 的工作或拆分任务协作
- 统一治理团队 agent 的审批、花费与工具权限
- 在云沙箱中运行 agent 而不占用本地机器

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source meta-harness for all your AI agents.
> L5: Omnigent is an open-source **meta-harness** that gives you a common orchestration layer over Claude Code, Codex, Cur
> L49: - **🛡️ Govern your agents.** Create

## 星数曲线

```mermaid
xychart-beta
    title "omnigent-ai/omnigent 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11633 --> 12033
    line [11666, 11683, 11688, 11695, 11709, 11739, 11750, 11761, 11772, 11790, 11805, 11814, 11833, 11848, 11866, 11875, 11889, 11899, 11916, 11925, 11939, 11948, 11952, 11979, 11991, 12000, 12000]
```

2026-12-04 11,666 → 2027-01-02 12,000（+334）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d0816cff4a5b` · [字段定义](../../DATASET.md)*
