# yaoleifly/ai-stock-pool

⭐ 115 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yaoleifly/ai-stock-pool) · [官网](https://monk.party/invest/pool/) · 个人维护 · 中文 README

**面向投研者的美股/A股 AI 产业链股票池研究工作台**

把股票池数据、关系图谱、主动发现、arXiv 论文信号、行情位置与政策压力指数整合到同一套可审计的页面与 CSV/JSON 数据结构中。前端不依赖 React/Vue/数据库，直接读静态文件加同域 API。部署支持 Vercel（Python Functions）与 Cloudflare Workers 两条路径，无需 API Key；主动发现只产出研究候选，不自动入池，移动端分析功能需另行配置 DeepSeek 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 美股/A股供应链映射与上游/中游/下游关系图谱
- 主动发现联合官方信号、新闻、arXiv 论文与行情位置评分
- 六项指标政策压力指数与机构拥挤度两套独立信号
- 支持 Vercel 与 Cloudflare Workers 一键部署，部署全程无需密钥

## 适用场景

- 把美股 AI 主线映射到 A 股供应链标的做研究
- 跟踪 arXiv 论文与新闻发现新的研究优先方向
- 监测政策压力与机构拥挤度辅助判断风险
- 自托管一套可审计的股票池研究页面

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: 面向投资研究的美股 / A 股产业链工作台：关系图谱、主动发现、arXiv 信号、行情位置与政策压力。
> L15: > 这是研究与信息组织工具，不是自动交易系统。股票池映射、候选评分和政策压力均不构成投资建议。
> L66: 前端不依赖 React、Vue 或数据库，直接读取静态 CSV / JSON 和同域 API。部署产物透明，用户可以检查每一条候选的来源、评分与处理状态。

## 星数曲线

```mermaid
xychart-beta
    title "yaoleifly/ai-stock-pool 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-30", "2026-12-31"]
    y-axis "stars" 112 --> 116
    line [113, 114, 115, 115]
```

2026-12-02 113 → 2026-12-31 115（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c2b0d686a36f` · [字段定义](../../DATASET.md)*
