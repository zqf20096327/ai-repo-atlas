# OpenRootdev/Lysis

⭐ 6 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/OpenRootdev/Lysis) · [官网](https://trylysis.me) · 个人维护

**为新手贡献者排序 GitHub issue：找出真正容易完成的问题**

对任意公开仓库的开放 issue 打分排序，预测首次贡献者提交的 PR 获合并的可能性；不依赖 good first issue 标签，而是从历史已关闭 issue 中学习首次贡献者成功案例的特征。后端用 scikit-learn 梯度提升模型（按仓库分组的 5 折交叉验证评估），提供约 1,900 仓库的目录浏览、语言与经验级别筛选、点赞反馈存储，并每周由 GitHub Action 重训重建；前五条结果可用 LLM 生成说明文字（不改变排序）。MIT 许可、免账号可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 梯度提升模型对开放 issue 按首次贡献者成功概率排序，带时效衰减
- 自动归一化标签别名（如 beginner、E-easy）并结合 issue 文本、作者关联等特征
- 按语言与经验级别浏览约 1,900 个仓库的打分目录
- REST API 提供 /rank、/repos、/model 等端点，附 Docker 镜像与部署说明

## 适用场景

- 我想给开源项目做首次贡献，先找最可能被合并的 issue
- 维护者想给新人推荐更靠谱的入门任务
- 按语言和难度浏览适合新手的项目目录

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L29: Lysis ranks a repository's open issues by how likely it is that a first-time contributor gets a pull request merged
> L58: 4. **Model.** Gradient boosting, evaluated with 5-fold cross-validation grouped by repository, so a repo never appe
> L60: 6. **Explain.** An LLM writes a short note for the top five. It never changes the ranking.

## 星数曲线

```mermaid
xychart-beta
    title "OpenRootdev/Lysis 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-03 3 → 2026-12-12 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6ad1c566a34d` · [字段定义](../../DATASET.md)*
