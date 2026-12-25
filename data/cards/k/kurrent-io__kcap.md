# kurrent-io/kcap

⭐ 41 · C# · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/kurrent-io/kcap) · [官网](https://kcap.ai) · 组织维护

**为工程团队记录、编排并共享 AI 编码代理会话的工具**

kcap 在后台记录现有编码代理（Claude Code、Codex CLI、Cursor 等 12 种）的会话，采集转录、子代理树、工具调用、token 用量与 git/PR 关联，并流式传输到桌面应用与 Web 仪表盘。支持云团队工作区或完全本地运行；提供基于实现转录的 MCP PR 审查、跨代理的共享记忆与技能同步，以及多机守护进程托管远程代理。CLI 为自包含 NativeAOT 二进制，桌面应用覆盖 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动捕获会话转录、子代理树、工具调用与 token 用量
- kcap review 提供带实现转录上下文的 MCP PR 审查工具
- 支持云工作区或自包含本地版（macOS ARM64/Windows x64/Linux x64）
- 多机守护进程从单一工作区管理本地或远程代理

## 适用场景

- 实时监控团队中各成员 AI 编码代理的会话进展
- 基于代码背后的实现转录做 PR 审查
- 本地运行以完全掌控会话数据

## 场景标签

`代码审查` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3: > Observability, orchestration, and shared memory for your AI coding-agent sessions.
> L19: - **Context-aware PR reviews:** Run `kcap review` to give reviewers MCP tools backed by the actual implementation t
> L23: ## Supported Agents

## 星数曲线

```mermaid
xychart-beta
    title "kurrent-io/kcap 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-12-18 41 → 2026-12-25 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d263bc939e05` · [字段定义](../../DATASET.md)*
