# shepsci/kaggle-skill

⭐ 116 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/shepsci/kaggle-skill) · [官网](https://github.com/shepsci/kaggle-skill) · 个人维护

**让 AI 编码代理查询与操作 Kaggle 竞赛的技能插件**

一个非官方的 `kaggle` 技能/插件，供 Claude Code、Codex 及其他加载 SKILL.md 的代理使用，经由 skills.sh、ClawHub 分发。功能包括：读取竞赛信息、方案总结与讨论，查询账号排名/配额，下载数据集与模型，检查并提交文件（默认先 dry run、需确认），推送与运行 notebook。账户操作需 Kaggle 凭证；公开读取仅需 Python 3.11+。提供只读环境变量开关与提示注入防护，本地保存提交记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多通道安装：Claude Code 插件市场、Codex、skills.sh、ClawHub、手动克隆
- 提交/发布等写操作默认 dry run，需 --yes 确认，支持 READ_ONLY 环境变量
- 将来自 Kaggle 的文本标记为数据以降低提示注入风险
- 公共内容读取无需凭证，本地留存提交与得分记录

## 适用场景

- 让代理列出当前有奖金的竞赛及其指标与截止日期
- 提交前检查 submission.csv 格式并先试运行
- 下载竞赛数据集、推送 notebook 并等待得分

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: An independent, unofficial skill and plugin named `kaggle`, for Claude Code,
> L13: Codex and other agents that load `SKILL.md` packages. Not affiliated with,

## 星数曲线

```mermaid
xychart-beta
    title "shepsci/kaggle-skill 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 105 --> 117
    line [106, 110, 112, 113, 114, 115, 116, 115, 116, 116]
```

2026-11-02 106 → 2026-12-05 116（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8afb190bc05d` · [字段定义](../../DATASET.md)*
