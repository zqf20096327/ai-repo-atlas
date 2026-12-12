# BakaryGibba/oss-issue-radar

⭐ 4 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/BakaryGibba/oss-issue-radar) · 个人维护

**每 6 小时扫描开源研究项目并汇总未认领 issue 的 GitHub Action**

以 GitHub Actions 形式每 6 小时运行一次，检查 watchlist.json 中关注的项目（Hugging Face、PyTorch、scikit-learn、NumPy、JAX/Keras、TensorFlow、MONAI 等）最近 7 天新开的 issue，过滤掉已关联 PR、已有认领评论、报告者自行认领、评论过多或带排除标签的条目，其余以单条 issue 发布到本仓库并触发通知，已报告条目记录在 seen.json。可本地用 GITHUB_TOKEN 直接运行 radar.py 做 dry run，通过编辑 watchlist.json 配置项目、回溯窗口与标签过滤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 6 小时定时扫描 watchlist.json 中的项目
- 多条件过滤未认领 issue：无关联 PR、无认领评论、≤2 条评论等
- 结果以 GitHub issue 形式发布并触发原生通知，seen.json 去重记忆
- 支持按 label 过滤（good first issue、help wanted 等）并区分回溯窗口

## 适用场景

- 找还没有人认领的开源 issue 及时出手认领
- 跟踪大型 ML/IR 项目中适合外部贡献者的 issue
- 向自己关注的项目发送新任务提醒

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # OSS Issue Radar
> L3: Finds new, **unclaimed** issues in the open-source research projects I contribute to and in major projects (Hugging 
> L12: Remaining issues are posted as one issue in this repository, which triggers a normal GitHub notification. Reported 

## 星数曲线

```mermaid
xychart-beta
    title "BakaryGibba/oss-issue-radar 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5cbfdd21a5de` · [字段定义](../../DATASET.md)*
