# fcakyon/labrat

⭐ 492 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/fcakyon/labrat) · 个人维护

**为 AI 编码 agent 提供科研技能的插件：论文复现与实验管理**

以插件形式安装到 Claude Code、Codex、Cursor、Antigravity CLI 等编码 agent 中的技能包，包含 11 个技能，覆盖文献检索、论文复现、实验设计、启动训练（带 pre-flight 检查清单）、调试、同 epoch 对比运行、数据集偏差分析、论文检查与写作、rebuttal 准备等环节。技能教方法而非脚本，agent 会为用户的实验栈（wandb/neptune/本地文件）自行写代码。作者自述源自 2200+ 次 Claude Code 与 Codex 会话中的真实教训。论文检索需另装 Paper Search CLI（uv、Python 3.10+）；同行评审 hook 与通知仅在 Claude Code 中可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个科研技能：文献检索、复现、实验设计、启动、对比、论文写作与 rebuttal
- 启动前 pre-flight 检查清单与 fresh-context 同行评审 hook 核对结论与实际产物
- 支持 Claude Code、Codex、Cursor、Antigravity CLI 多平台插件安装
- 可选开启 ntfy/Slack/email 通知、命令白名单与 LaTeX

## 适用场景

- 复现一篇 arXiv 论文并验证结果可对齐
- 设计消融实验并管理多个训练运行的对比
- 让 agent 帮忙检查论文数字与代码一致性、准备投稿

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: Lab Rat teaches your AI coding agent to work like a careful ML researcher: reproduce papers, launch and compare runs
> L62: Every tool gets the same 11 skills. The research peer review and notifications run in Claude Code only. Paper searc
> L73: The skills teach the method, not a script, so the agent writes code for your setup (wandb, neptune, local files) an

## 星数曲线

```mermaid
xychart-beta
    title "fcakyon/labrat 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 440 --> 496
    line [444, 446, 455, 457, 458, 459, 461, 464, 466, 469, 481, 483, 487, 488, 490, 491, 492, 492]
```

2026-11-01 444 → 2026-11-29 492（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a2e68e1ad39b` · [字段定义](../../DATASET.md)*
