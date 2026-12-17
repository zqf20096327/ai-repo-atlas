# FindAny/ghfind

⭐ 310 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/FindAny/ghfind) · [官网](https://ghfind.com) · 个人维护 · 中文 README

**给 GitHub 开发者算 0–100 评分与风险信号的平台**

ghfind 输入 GitHub 用户名，按六个维度（账号成熟度、原创项目、贡献质量、生态影响、社区影响力、活跃度真实性）与封顶的风险规则（刷星、刷 fork、自合并 PR、bot 等）计算确定性 0–100 分，同一证据与版本得到同一分数。评分公式与风险规则以 TypeScript/Go/Python 三语言同一 fixtures 锁定的公开模块提供，SDK 可在本地复算任意已发布扫描。AI 仅从固定分数生成标签与文字报告，不改分数。另有 GitHub App 打分标签、REST API、MCP server 与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性评分：公开 scoring/ 模块，同证据同版本同分
- SDK 可本地复算发布扫描：ghfind verify scan.json
- AI 报告不改变分数，仅基于固定分值写标签与文字
- 提供 REST API、MCP、npm/PyPI SDK 与 Go CLI 集成面

## 适用场景

- 查询某 GitHub 账号的评分与风险信号
- 用 GitHub App 给新 issue/PR 打上作者分数段标签
- 通过 API/MCP/SDK 把开发者评分接入自己的工具

## 场景标签

 · 领域:开发者工具/开发者评估

## 证据(README 行号)

> L15: - **Measure.** Enter a GitHub handle to get a deterministic **0–100 score** across six dimensions, a level and rati
> L25: - **Deterministic.** Six dimensions — account maturity, original projects, contribution quality, ecosystem impact, 
> L33: - **AI never changes the number.** The report model writes tags and prose from the fixed score.

## 星数曲线

```mermaid
xychart-beta
    title "FindAny/ghfind 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 284 --> 312
    line [286, 287, 288, 290, 292, 293, 294, 295, 296, 298, 302, 303, 305, 306, 307, 309, 308, 309, 310]
```

2026-11-18 286 → 2026-12-17 310（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bb797e084ef7` · [字段定义](../../DATASET.md)*
