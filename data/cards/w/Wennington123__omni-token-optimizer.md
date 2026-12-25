# Wennington123/omni-token-optimizer

⭐ 21 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Wennington123/omni-token-optimizer) · 个人维护

**为编码 agent 提供 9 层实测排序的 token 优化规则套件**

基于 41 篇论文（2023–2026）综述的行为规则套件，按实测影响排序：prompt 缓存纪律、观察遮蔽、任务边界压缩、最小代码上下文、经验记忆与遥测等 9 层，每条节省声明均引用 papers.md 中的论文。v2 纠正了 v1 的错误声明并移除未验证的节省预测，保留 Caveman/Punisher/Ponytail 三个社区项目的行为规则。通过 curl 安装脚本安装，重启 agent 会话后技能自动加载，含 OpenCode 上下文 hook 与本地 A/B 测量数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 层规则按实测影响排序，每条节省声明引用 arXiv 论文
- v2 基于 41 篇论文全读综述，纠正 v1 的错误声明并移除加性预测
- 核心结论：缓存前缀破坏的代价大于压缩节省，缓存读约为输入价 1/10
- 提供 2026-12-05 本地 A/B 测量（−24.8% 大工具输出）

## 适用场景

- 为 Claude Code/Cursor 类编码 agent 降低上下文与 API 成本
- 为 agent 套件设计缓存纪律与观察遮蔽规则时查证论文依据
- 对压缩策略做基准对照，避免激进压缩导致步骤数与终止率恶化

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Evidence-based token optimization for coding agents.** The suite is ordered by measured impact, not by intuition:
> L13: This is **v2**. It is based on a review of **41 papers (2023–2026)**, converted to Markdown and read in full. The r
> L25: Restart your agent session. The skill loads automatically. For a manual install, see Installation.

## 星数曲线

```mermaid
xychart-beta
    title "Wennington123/omni-token-optimizer 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 14 --> 22
    line [15, 17, 18, 19, 20, 21, 21]
```

2026-11-26 15 → 2026-12-25 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `421ce58a003a` · [字段定义](../../DATASET.md)*
