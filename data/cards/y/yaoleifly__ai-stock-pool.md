# yaoleifly/ai-stock-pool

⭐ 114 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yaoleifly/ai-stock-pool) · [官网](https://monk.party/invest/pool/) · 个人维护 · 中文 README

**面向投资研究者的 AI 产业链股票池工作台（美股/A股映射）**

面向投资研究的美股与 A 股产业链工作台，整合关系图谱、特征矩阵、主动发现、政策压力与机构拥挤度等模块。数据来自 stock-pool.csv、官方信号、新闻与 arXiv 论文，经 Python 发现引擎生成候选评分与日报，候选须人工核实后才入池。前端无 React/数据库依赖，读取静态 CSV/JSON 与同域 API；支持 Vercel 与 Cloudflare Workers 两条部署路径，行情来自 Yahoo Finance 或腾讯财经。README 明确其非自动交易系统、不构成投资建议。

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

- 关系图谱覆盖上游/中游/下游布局与美股/A股映射
- 主动发现联合官方信号、新闻、arXiv 论文与行情位置评分
- 政策压力指数由六项宏观指标加权计算
- 支持 Vercel 与 Cloudflare Workers 一键部署，无需 API Key

## 适用场景

- 整理和审计 AI 产业链的美股与 A 股标的映射
- 追踪 arXiv 论文与新闻对研究优先级的推动
- 评估政策压力与机构拥挤度对持仓标的的影响

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: 面向投资研究的美股 / A 股产业链工作台：关系图谱、主动发现、arXiv 信号、行情位置与政策压力。
> L15: > 这是研究与信息组织工具，不是自动交易系统。股票池映射、候选评分和政策压力均不构成投资建议。
> L105: - `/api/mobile/analyze` 需要通过 `npx wrangler secret put DEEPSEEK_API_KEY` 配置密钥；未配置时返回明确的 503 状态。可选 `DEEPSEEK_MODEL`，

## 星数曲线

```mermaid
xychart-beta
    title "yaoleifly/ai-stock-pool 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-23"]
    y-axis "stars" 111 --> 115
    line [113, 112, 113, 114, 114]
```

2026-11-24 113 → 2026-12-23 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `cc76b91924dc` · [字段定义](../../DATASET.md)*
