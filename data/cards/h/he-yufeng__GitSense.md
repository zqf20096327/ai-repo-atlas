# he-yufeng/GitSense

⭐ 92 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/he-yufeng/GitSense) · 个人维护

**开发者找开源贡献机会的 CLI：按技能匹配 issue 并评估仓库**

面向想参与开源的贡献者的命令行工具：按用户声明的技能构建 GitHub 搜索查询，筛选开放、未认领的 issue，用 LLM 对匹配度 1-10 打分并给出切入建议；另含 Radar 模式，基于公开 PR 历史（合并速度、维护者响应时间、外部贡献者合并率等信号）为仓库评分。无 API key 时可退回确定性关键词排序。通过 pip 安装，需 GitHub token 提升 API 限额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按技能搜索并过滤 GitHub 开放未认领 issue
- LLM 对 issue 匹配度打分并给出修复切入提示
- Radar/triage/predict 基于公开 PR 信号评估仓库与 PR
- --no-llm 免费确定性关键词排序，无需 API key

## 适用场景

- 按自己的技能栈找可下手的开源 issue
- 提交 PR 前评估目标仓库的合并友好度
- 批量跟踪自己所有开放 PR 的下一步行动

## 场景标签

 · 领域:开发者工具/开源协作

## 证据(README 行号)

> L16: **GitSense** does the searching for you. It queries GitHub for open, unassigned issues across thousands of repos, t
> L93: GitSense uses an OpenAI-compatible API for ranking. Without an API key, it still works — you just don't get skill-m

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/GitSense 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-26", "2027-01-01"]
    y-axis "stars" 90 --> 93
    line [91, 92, 92]
```

2026-12-03 91 → 2027-01-01 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2d3c59e249e5` · [字段定义](../../DATASET.md)*
