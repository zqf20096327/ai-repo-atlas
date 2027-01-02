# StevSant/HireSense

⭐ 18 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/StevSant/HireSense) · [官网](https://hiresense-demo.vercel.app) · 个人维护

**自托管 AI 求职助手：抓取职位、语义排序并管理全流程**

自托管的求职流水线应用：从职位板与公司 ATS 门户抓取职位，按稳定身份去重，用 pgvector ANN 对全语料语义预排序，再叠加技能重叠过滤与分层 LLM 打分生成候选名单。提供申请状态跟踪、按岗位定制 CV 与求职信生成、面试轮次记录、薪资与转化分析，以及定时抓取与邮件入站跟踪的 Autopilot。依赖 PostgreSQL 16 + pgvector，Docker Compose 一键起整套栈；APP_MODE=local 可在无 LLM key 时退化为启发式匹配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pgvector 全语料 ANN 预排序 + 分层 LLM 打分（便宜模型筛尾部、强模型排名次）
- 适配约 30 个职位来源（含 Greenhouse/Lever/Ashby 等 ATS）并按稳定身份去重
- 按岗位模板化生成 CV 与求职信，含面试轮次与 .ics 日历导出
- 支持无 LLM key 的 local 模式与 Docker Compose 自托管部署

## 适用场景

- 把多个职位板的重复岗位收敛成一份排序候选名单
- 为每个目标岗位生成定制 CV 与求职信
- 跟踪从投递到 offer 的每条申请进度并分析市场定位

## 场景标签

`语义搜索` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: HireSense pulls postings from job boards and company ATS portals, ranks them against your
> L82: - **Semantic matching** — global pgvector ANN pre-ranking over the whole corpus, blended
> L205: |**LLM / embeddings**|LangChain provider abstraction (Anthropic default), `all-mpnet-base-v2` embeddings|

## 星数曲线

```mermaid
xychart-beta
    title "StevSant/HireSense 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-04 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0ad354d9bb2b` · [字段定义](../../DATASET.md)*
