# orbi-build/orbi

⭐ 295 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/orbi-build/orbi) · [官网](https://orbi.build) · 组织维护 · 中文 README

**自托管的 GitHub Issue 自动交付流水线：打标签即得已评审合并的 PR**

Orbi 是面向 GitHub 的软件交付系统：在 Issue 中写明目标与验收标准并标记 ai-ready 后，它在隔离 worktree 中驱动底层编码 Agent 完成规划、实现、测试，创建 PR 并经独立评审会话修复发现项，仅在 CI 通过与评审通过后合并；请求发布时执行发布门禁并生成 tag 与 release notes。以 GitHub Issues 作为唯一状态存储，无数据库、队列或守护进程，通过 systemd/launchd 定时器每 5 分钟触发一次运行；不可恢复失败将 Issue 标记为 ai-blocked 等待人工决策。AGPL-3.0 与 Sustainable Use License 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ai-ready 标签触发闭环：实现→独立评审→合并门禁→合并→发布
- GitHub Issues 为唯一状态存储，无数据库/队列/守护进程
- 独立评审会话审查 PR，AI 不得合并或推送受保护分支
- 提供 Claude Code 插件及 Cursor、GitHub Copilot 集成

## 适用场景

- 将带验收标准的 GitHub Issue 自动转化为已评审合并的 PR
- 无人值守的后台代理交付流水线，定时调度运行
- 需要独立评审与 CI 门禁约束的自动化代码变更流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Orbi is an open-source **software dark factory**: a software delivery system for GitHub. You define the goal and ac
> L82: - **Independent review + merge gates**: after a PR opens, an independent review session reviews it and fixes findin
> L99: - Supports `orbi add` for dispatching work, `status` for viewing the queue, `session` for following the Pi session,

## 星数曲线

```mermaid
xychart-beta
    title "orbi-build/orbi 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 262 --> 277
    line [263, 264, 267, 269, 270, 271, 272, 273, 274, 275, 276, 276]
```

2026-12-03 263 → 2027-01-02 276（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f76bb4fa1632` · [字段定义](../../DATASET.md)*
