# augura-os/augura

⭐ 20 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/augura-os/augura) · [官网](https://auguraos.com/en) · 组织维护 · 中文 README

**手游买量团队的本地优先创意素材智能系统**

面向移动游戏 UA（用户获取）团队的本地部署工具：将视频素材经视觉模型解析为 hook/conflict/gameplay/reward 等结构化元素，写入 Neo4j 五层知识图谱；合并/拆分/迭代裁定由 LLM 自一致性投票预审后交人工裁决并永久记忆；上传投放 Excel 后按 rules-v3 的 18 条具名规则生成带 reason_code、金额优先级与置信度的 Daily Brief。低置信结果路由人工复核，超阈值时自动判定降级为仅建议。单实例单项目，需 Docker Desktop，端口仅绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 视觉模型帧采样解析视频为结构化创意元素 JSON
- Neo4j 五层创意知识图谱与合并守卫（否决过的合并永久记忆）
- 18 条具名规则的 Daily Brief，每条建议附 reason_code 与置信度
- OpenAI 兼容端点任选，内置 ~95MB 本地 embedding 模型可离线

## 适用场景

- 把素材评审积累为可复用的团队知识库
- 上传投放数据后获得可解释的素材迭代/暂停建议
- 多游戏项目各跑隔离实例分别管理

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L68: - **AI creative analysis** — videos are frame-sampled and read by a vision model into structured JSON (hook / confl
> L69: - **Creative graph** — a five-layer knowledge graph (Neo4j) visualizes your entire creative world. Same filename wi
> L73: - **Explainable verdicts** — the Daily Brief's calls come from a registry of 18 named rules (`rules-v3`), each retu

## 星数曲线

```mermaid
xychart-beta
    title "augura-os/augura 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-10", "2026-12-24"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-25 18 → 2026-12-24 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4e89948087db` · [字段定义](../../DATASET.md)*
