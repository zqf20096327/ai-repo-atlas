# AnanyaP-WDW/AdTestPro

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AnanyaP-WDW/AdTestPro) · [官网](https://adtest.pro) · 个人维护

**用 AI 合成受众对广告创意做预测试的自托管工具**

自托管的 FastAPI 应用：上传图片广告、横幅或设计稿，配置 1–25 个 AI persona 组成的覆盖面板，按十项锚定 1–5 评分量表（每次最多选 5 维）生成评估，纯 Python 冻结均值、中位数、分布与分歧标记后再综合，输出可导出 PDF 的报告；每次运行将模型 ID、prompt 哈希、token 数等写入本地 SQLite 作为审计凭证。支持同面板合成 A/B 测试（Sign test、Wilcoxon、Holm-Bonferroni 等非参数检验）。README 声明其为实验性筛选信号，不替代人类研究，不做 CTR/销量因果宣称。需自备 provider API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1–25 persona 覆盖面板 + 十项锚定量表，评分由纯 Python 冻结后再综合
- 可选多模型去偏（ADTESTPRO_MODELS 在 OpenAI/Anthropic/DeepSeek/Zhipu 等间轮换）
- 观察 vs. 解读分离：可见文案与品牌主张需图像区域引文，缺失项标 unknown
- A/B 测试含位置交换盲评与精确非参数统计，全程 receipt 审计存 SQLite

## 适用场景

- 投放前快速筛选多个广告创意方向，选出候选再做人类调研
- 在同一 persona 面板上做 A/B 创意对比并查看统计显著性
- 需要可复现、带审计凭证的广告评估报告（自托管、自有 key）

## 场景标签

 · 领域:市场调研/广告工具

## 证据(README 行号)

> L8:  Screen ads, display banners, and design comps against a coverage panel of 1–25 AI personas,
> L9:  get deterministic evidence-linked scores on stable rubrics, and export a print-ready PDF report.
> L32: > **Honest label.** AdTestPro produces schema-valid, evidence-linked ad evaluations.

## 星数曲线

```mermaid
xychart-beta
    title "AnanyaP-WDW/AdTestPro 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b39db1efb48e` · [字段定义](../../DATASET.md)*
