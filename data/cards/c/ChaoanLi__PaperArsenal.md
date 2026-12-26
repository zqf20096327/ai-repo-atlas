# ChaoanLi/PaperArsenal

⭐ 8 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ChaoanLi/PaperArsenal) · [官网](https://chaoanli.com/PaperArsenal/) · 个人维护 · 中文 README

**给定量论文研究者的自动化核验与自主修订工具包**

面向统计学、机器学习、数学、计量经济学等定量领域研究者的本地 Python CLI 工具包，零第三方 pip 依赖（Python 3.10+）。提供两种用法：一是对 LaTeX 论文做离线确定性审计，包括逐表数据比对 CSV/JSON、引用核验、期刊风格校准与离线 KaTeX diff 工作台；二是在 Git 分支上运行自主研究流程，含选题综合、预注册实验（本地或 Slurm）、Lean 4 数学命题验证与盲评多智能体修订。可独立运行，也可将 6 个技能装载进 Claude Code/Codex 等编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐单元格数据溯源：LaTeX 表格与 CSV/JSON 输出的 Decimal 精确舍入比对
- Lean 4 数学正确性门：新定理须零 sorryAx 编译通过
- 双盲多智能体评审：候选修改在工作树隔离运行，A/B 顺序交换投票
- SSH 终端与本地 Web 监控面板（arsenal top / serve）

## 适用场景

- 投稿前审计论文中每个数字、引用与格式是否有据可查
- 在 Git 分支上让 agent 自主探索课题并生成预注册实验
- R&R 返修时逐点核对修改并生成 side-by-side 对照

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: PaperArsenal (`arsenal`) is a local-first Python toolkit (zero third-party `pip` dependencies; Python 3.10+) for res
> L88: The `arsenal` Python CLI works standalone. You can also load the six bundled skills (`paper-rigor`, `academic-writi

## 星数曲线

```mermaid
xychart-beta
    title "ChaoanLi/PaperArsenal 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 9
    line [3, 7, 8, 8]
```

2026-12-23 3 → 2026-12-26 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7ae8c02dfca5` · [字段定义](../../DATASET.md)*
