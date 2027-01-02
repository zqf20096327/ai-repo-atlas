# yaoleifly/ai-stock-pool

⭐ 115 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yaoleifly/ai-stock-pool) · [官网](https://monk.party/invest/pool/) · 个人维护 · 中文 README

**面向投资研究者的 AI 产业链美股/A股股票池工作台**

以静态 CSV/JSON 数据加轻量 API 构成的研究信息组织工具：提供上下游关系图谱、特征矩阵、行情列表、主动发现候选队列与政策压力指数（六项指标加权）。主动发现联合官方信号、新闻、arXiv 论文与行情位置打分，但只输出 observe/reject 等研究建议，不入池需人工核实。前端不依赖 React/Vue/数据库；支持 Vercel 与 Cloudflare Workers 一键部署，也可本地运行 Python 服务。README 明确声明不是自动交易系统、不构成投资建议。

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

- 美股主线到 A 股供应链映射的关系图谱与特征矩阵
- 主动发现联合官方信号、新闻、arXiv、股票池与行情位置评分
- 政策压力指数六项指标（净支持率/标普500/美债/MOVE/VIX/CPI）
- Vercel 与 Cloudflare Workers 双部署路径，无需 API Key

## 适用场景

- 梳理一家公司在 AI 资本开支链条中的产业位置
- 将美股 AI 主线映射到 A 股供应链标的
- 跟踪 arXiv 论文与新闻把哪些方向推到研究优先级前列
- 监测政策压力与机构拥挤度等反向风险信号

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: 面向投资研究的美股 / A 股产业链工作台：关系图谱、主动发现、arXiv 信号、行情位置与政策压力。
> L15: > 这是研究与信息组织工具，不是自动交易系统。股票池映射、候选评分和政策压力均不构成投资建议。
> L106: - `/api/mobile/analyze` 需要通过 `npx wrangler secret put DEEPSEEK_API_KEY` 配置密钥；未配置时返回明确的 503 状态。可选 `DEEPSEEK_MODEL`，

## 星数曲线

```mermaid
xychart-beta
    title "yaoleifly/ai-stock-pool 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-30", "2027-01-02"]
    y-axis "stars" 112 --> 116
    line [113, 114, 115, 115]
```

2026-12-04 113 → 2027-01-02 115（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b2d6205b3fd4` · [字段定义](../../DATASET.md)*
