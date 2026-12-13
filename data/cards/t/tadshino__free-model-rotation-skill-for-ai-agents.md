# tadshino/free-model-rotation-skill-for-ai-agents

⭐ 56 · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tadshino/free-model-rotation-skill-for-ai-agents) · 个人维护

**给 AI Agent 的免费 LLM 轮换运维技能（SKILL.md 手册）**

一份以 SKILL.md 形式发布的操作手册，让读取该文件的 AI Agent 按固定流程运营免费 LLM：月度调研从一手信息捕捉新模型、免费额度与下线变化，写入候选池；用一份使用顺序表固定各角色的第1/2/3选择并禁用网关自动路由；以每周固定微任务的基准测试与实测规则驱动模型升降级；附带错误分类表与陷阱清单。不含代码安装，放入 Agent 的技能目录即被读取。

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

- 月度调研流程：从一手来源更新免费模型候选池
- 固定使用顺序表替代网关自动选择，按实测规则换模型
- 每周3个固定微任务的低成本基准测试与429率等指标
- 错误分类表（速率限制/日配额/上下文超限）

## 适用场景

- 只用免费额度的模型日常运行中防止中途被换模型
- 自动跟进免费模型的新增、限制收紧与下线
- 为 Agent 配置稳定的模型回退顺序

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **無料モデルを使い続けると必ずぶつかる3つの困りごとを、仕組みで楽にするAIエージェント向けスキル（SKILL.md）です。**
> L42: - お使いのAIエージェント（Claude Code、Hermes Agent、Muse 等）のスキル置き場に `SKILL.md` を置くだけで、手順書として読み込まれます

## 星数曲线

```mermaid
xychart-beta
    title "tadshino/free-model-rotation-skill-for-ai-agents 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 51 --> 57
    line [52, 55, 56]
```

2026-12-10 52 → 2026-12-13 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `10f08c822ea2` · [字段定义](../../DATASET.md)*
