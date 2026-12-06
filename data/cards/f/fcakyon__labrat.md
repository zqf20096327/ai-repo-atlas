# fcakyon/labrat

⭐ 498 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fcakyon/labrat) · 个人维护

**给 AI 编码 agent 装 11 项科研技能的插件：复现论文、设计实验等**

以插件形式为 Claude Code、Codex、Cursor、Antigravity CLI 提供 11 个研究技能：文献调研、论文复现、实验设计、训练启动（含 pre-flight 检查单）、调试、同时期对比、数据集偏差分析、数字核对、论文写作、rebuttal 与 setup。由作者基于 2200+ 次 Claude Code/Codex 会话中的真实错误提炼防护规则；技能教方法而非脚本，agent 会为 wandb、neptune 或本地文件编写适配代码。论文检索需 Paper Search CLI（uv、Python 3.10+）；同行评审 hook 与通知仅 Claude Code 支持；Claude.ai/Desktop 需付费计划。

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

- 11 项研究技能覆盖文献、复现、设计、启动、对比到发表流程
- Claude Code 中 fresh-context 同行评审 hook 将结论与实际产物核对
- 长任务配合 /loop 定时检查实验日志并触发 ntfy/Slack/邮件通知
- 防护规则源自 2200+ 次 agent 会话中的真实错误案例

## 适用场景

- 让 agent 按论文复现出可对比的 replication runs
- 为我的设置生成消融实验设计并安全启动训练
- 投稿前核对数字、BibTeX 并预演审稿人问题

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L6: Lab Rat teaches your AI coding agent to work like a careful ML researcher: reproduce papers, launch and compare runs
> L75: ## Skills
> L79: |Say|Skill|

## 星数曲线

```mermaid
xychart-beta
    title "fcakyon/labrat 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 439 --> 503
    line [444, 446, 455, 457, 458, 459, 461, 464, 466, 469, 481, 483, 487, 488, 490, 491, 492, 494, 495, 498]
```

2026-11-01 444 → 2026-12-06 498（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `835746b31821` · [字段定义](../../DATASET.md)*
