# kmkarakaya/qwen-subagent-for-claude

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/kmkarakaya/qwen-subagent-for-claude) · 个人维护

**让本地 Qwen 写代码、Claude 规划与核查的子代理协作配置**

一组装入自己仓库的配置与脚本（.local/qwen）：Claude Code 担任规划与编排，为每个任务写简报；本地 Qwen Code 在独立分支上实现代码并逐步提交；检查代理对报告逐条核验，评分与验收判定由脚本（score.cjs 等）计算而非模型给出。任务产出 INDEX.md 汇总 token 成本、测试结果与百分制评分。要求 Claude Code、Qwen Code、OpenAI 兼容端点模型、Node.js 与 git；Qwen 以 yolo 模式运行，权限边界依赖沙箱配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner/Implementer/Checker/Referee 四角色分工，本地模型承担主要 token 开销
- 评分与验收由脚本计算，拒绝与实测结果矛盾的判定
- 一个提示词即可安装：Claude 克隆仓库并按 INSTALL.md 自行配置
- 输出 INDEX.md 与逐任务 evaluation.md，含成本与百分制评分

## 适用场景

- 在 Claude 订阅计划内把大量编码工作转移给本地免费模型
- 每个任务获得带证据的评分与检查报告再决定是否合并
- 在本地/局域网模型上运行多代理编码流水线而不产生云端账单

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L27: A setup that lets a **local, free model write real code in your repository** while expensive models do
> L77: |Planner / orchestrator|Claude (Claude Code)|Opens the task, writes a short English brief (checklist items `C1`, `C
> L97: - **Claude Code**, for the planning and the checking.

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/qwen-subagent-for-claude 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 21
    line [10, 15, 18, 19, 20]
```

2026-12-14 10 → 2026-12-21 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `4b5aa0777743` · [字段定义](../../DATASET.md)*
