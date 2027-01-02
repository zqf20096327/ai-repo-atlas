# Gald3r-Labs/gald3r

⭐ 31 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Gald3r-Labs/gald3r) · [官网](https://www.gald3r.ai/) · 组织维护

**给多种 AI 编码工具共享同一份项目记忆的开发工具**

gald3r 在项目内放置一个持久化"大脑"：任务、bug、计划与约束存储在 PostgreSQL 看板中，Claude Code、Cursor 等多种 AI 编码工具通过引擎读写同一份记录，跨工具、跨会话保留上下文。核心机制包括任务门控 hook、身份分文件管理、远程资源同步、外部审查与 swarm 工作流；确定性引擎部分不调用 LLM。提供 Windows MSI、macOS pkg、Linux 归档及 Throne 桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种 AI 编码工具共享 PostgreSQL 项目看板
- 确定性引擎执行常规操作，零 LLM 调用
- 任务门控 hook 与约束文件规范 agent 行为
- 提供 CLI 与 Throne 桌面端，覆盖 Windows/macOS/Linux

## 适用场景

- 在 Cursor 与 Claude Code 之间切换开发而不丢失项目上下文
- 为项目编写一次约束，让所有 AI agent 遵守
- 用看板管理任务与 bug 并在团队/多工具间同步

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  gald3r drops a persistent brain into your project — tasks, bugs, plans,
> L126: gald3r keeps your project board in PostgreSQL. Every AI coding tool you use reads
> L49: - **Enforced `platform_native` workflow:** Auto-approval at creation strictly on `platform_native` (`lite`, `full`,

## 星数曲线

```mermaid
xychart-beta
    title "Gald3r-Labs/gald3r 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-23", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-04 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `81273e9e27c3` · [字段定义](../../DATASET.md)*
