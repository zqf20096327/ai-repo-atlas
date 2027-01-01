# wan-huiyan/agent-review-panel

⭐ 41 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/wan-huiyan/agent-review-panel) · 个人维护

**Claude Code 多 Agent 代码与方案评审插件：评审团辩论、裁判裁决**

以 Claude Code 插件形式安装，针对用户的代码、方案或文档运行 Gather→Review→Debate→Verify→Adjudicate→Report 共 16 阶段流程：4–6 个以不同角色设定运行的评审员先独立阅读并评分，进行 1–3 轮对抗辩论，再由验证 Agent 核对行号引用与发现，最后由 Opus 裁判给出裁决。输出 markdown 报告、过程日志与 HTML 仪表盘三个文件。README 明示所有评审员为同一基础模型的不同角色，属结构化自我批判；每次运行约花费 $3–$20、耗时 6–15 分钟；支持预算模式、多轮合并、自定角色等模式，报告须标注降级运行横幅。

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

- 4–6 个角色化评审员独立评审后进行 1–3 轮对抗辩论，裁判统一裁决
- 16 阶段流水线含盲评、引用核对、裁判产出复核等反群体思维机制
- 输出三件套：markdown 报告、逐字过程日志、可展开卡片 HTML 仪表盘
- 提供预算模式（约 20–25% 成本）、多轮运行合并、深度研究与自定角色等模式

## 适用场景

- 上线前对高风险方案或架构决策做多方评审
- 安全敏感代码的红队式审查
- 对必须准确的技术文档做多视角核验
- 用预算模式以较低成本获得压缩版评审

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **4–6 AI reviewers read your code, plan or docs separately, debate each other's findings, and a judge writes one 
> L97: **Gather → Review → Debate → Verify → Adjudicate → Report.** Reviewers read alone, rate their own confidence, debat

## 星数曲线

```mermaid
xychart-beta
    title "wan-huiyan/agent-review-panel 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-12-03 38 → 2027-01-01 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2cd2748cc87f` · [字段定义](../../DATASET.md)*
