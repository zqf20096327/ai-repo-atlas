# royalpriest/northstar-baseball

⭐ 55 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/royalpriest/northstar-baseball) · [官网](https://northstar-baseball.vercel.app) · 个人维护

**将 MLB Statcast 数据转化为击球手诊断的棒球分析项目**

将 2025 赛季 MLB Statcast 投球数据（742,080 个投球）处理为情境感知的击球手诊断（Selection、Contact、Damage 三个维度），通过 FastAPI 服务与 Next.js 网页应用呈现，支持搜索任意 2025 击球手、与 wOBA/xwOBA/RE24 等既有指标对照阅读，以及 2-4 名球员并排比较，并设有蓝鸟队与加拿大出生球员的专门视图。关键机制：得分概率模型仅使用打席前可得信息、按时间顺序切分训练/验证/留出集；报告了模型未超过 24 态基线的阴性结果，且不发布综合评分。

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

- 742,080 投球处理为 190,987 打席，基/出局状态从首球重建
- 模型仅用打席前信息、按时间顺序切分，避免信息泄漏
- 报告阴性结果：逻辑回归与 XGBoost 未显著超过 24 态基线
- 数据按七天分块下载为 Parquet，中断可续传

## 适用场景

- 查询某位 2025 MLB 击球手的选球、接触与破坏力诊断
- 将两名以上击球手并排比较
- 复现研究流程（scripts 提供 train/validate/audit/build 命令）
- 关注蓝鸟队及加拿大球员的表现分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: NorthStar is a baseball analytics project that turns a full season of MLB Statcast pitch data into
> L4: context-aware hitter diagnostics (Selection, Contact and Damage) and serves them through a FastAPI service
> L17: - Scoring-probability models were trained only on information available before each plate appearance, on a

## 星数曲线

```mermaid
xychart-beta
    title "royalpriest/northstar-baseball 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-23"]
    y-axis "stars" 20 --> 58
    line [23, 55, 54, 55, 55]
```

2026-11-24 23 → 2026-12-23 55（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `564d361d99f1` · [字段定义](../../DATASET.md)*
