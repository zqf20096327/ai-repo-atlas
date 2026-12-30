# kkkano/FinSight

⭐ 66 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kkkano/FinSight) · 个人维护 · 中文 README

**AI 金融研究平台：多角色 agent 生成有出处的投研结论**

基于 FastAPI、React 19 与 PostgreSQL(pgvector) 的自托管金融研究平台：用户在 Chat 中提问，由 7 个专家角色的多 agent 运行时并行执行研究任务，回答附带编号引用并经只读事实核验，图表直接绑定市场/财报数据支持区间切换与导出。量化脚本在 Docker 隔离沙箱内运行。支持关注清单、个人预测与 US20 公开基准台账，以及跟踪问题的更新回访。在线版可用，也可通过 Docker Compose 自托管或本地开发运行。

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

- 7 个专家角色的自主多角色研究，主研究员动态规划并行任务
- 每条声明链接原始来源 [1][2] 并经只读事实核验
- 量化脚本运行于网络隔离的 Docker Python 沙箱
- 个人预测与 US20 五日公开基准的独立台账

## 适用场景

- 提问苹果服务增长能否抵消硬件下滑并回看更新后的结论
- 跟踪某个 ticker，新财报或新闻出现时收到草稿并复核后发送
- 对比关注清单中两家公司的行情与财务指标
- 按 ID 回看个人预测的条件与结果

## 场景标签

`多智能体` `RAG` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source financial research with AI agents. Check filings and market data, then revisit your conclusions as evi
> L51: - **Autonomous Multi-Role Research** — A lead researcher plans steps dynamically and fans out parallel tasks across
> L87: Open **finsight-ai.chat**, click **Direct Market View** to browse dashboards without signing in, or log in with Git

## 星数曲线

```mermaid
xychart-beta
    title "kkkano/FinSight 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-17", "2026-12-30"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-12-01 64 → 2026-12-30 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d90851db04a4` · [字段定义](../../DATASET.md)*
