# scverse/acumen

⭐ 43 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/scverse/acumen) · [官网](https://acumen-skills.readthedocs.io/) · 组织维护

**为 Python 包构建与优化 agent 技能的训练工具包**

面向 Python 包维护者的技能开发工具：技能是一组帮助编码 agent 正确使用包的纯文本指令。acumen 仿照模型训练流程迭代生成技能——每轮由编码 agent 尝试训练任务，从其错误中改写技能，在留出的验证任务上评分并按早停规则终止，最优版本最后在测试集上评估。以 pip 包发布，运行后端支持 Claude 或 Codex，需相应 API key 或登录，文档提供入门教程与 API 参考。属 scverse 项目，由 NumFOCUS 财务赞助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以训练循环方式迭代优化技能：训练/验证/测试三分与早停
- 从 agent 执行错误中自动改写技能文本
- 支持 Claude 与 Codex 两种运行后端
- 随附 arXiv 论文与完整文档教程

## 适用场景

- 为我的 Python 包生成帮助 agent 正确调用的技能
- 对比带技能与不带技能时 agent 完成包相关任务的成功率
- 将技能纳入包的发布流程并持续基准化

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: `acumen` is a python package to build, benchmark and optimize agentic skills for any Python package.
> L19: In every epoch, coding agents attempt the training tasks, and `acumen` learns from the errors they make to rewrite 
> L43: `acumen` runs its agents with Claude, Codex, or both, and you only need to install the backend you use.

## 星数曲线

```mermaid
xychart-beta
    title "scverse/acumen 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 45
    line [20, 22, 23, 31, 36, 39, 41, 43, 43]
```

2026-12-02 20 → 2026-12-31 43（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `72ac6e17d016` · [字段定义](../../DATASET.md)*
