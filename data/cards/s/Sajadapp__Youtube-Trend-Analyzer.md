# Sajadapp/Youtube-Trend-Analyzer

⭐ 42 · Python · 推送 2026-12-31 · [GitHub](https://github.com/Sajadapp/Youtube-Trend-Analyzer) · 个人维护

**面向内容创作者的 YouTube 趋势追踪与 LLM 情感/钩子分析 Telegram 报告工具**

用 Python 编写的 YouTube 频道追踪工具：读取频道 RSS（条目不足时补充主题搜索），按每小时观看量对近期视频排序，调用 LLM 对元数据与抽样评论估计受众情感并建议可能的钩子，生成波斯语策略报告经 Telegram bot 推送。需 YouTube Data API v3 key、LLM 提供方账号与 Telegram bot；数据存于本地 SQLite，支持单次运行与定时轮询（默认 60 分钟，可设 5 分钟以上）。模型输出仅为编辑参考建议，非病毒概率预测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS 优先读取频道以减少 API 调用，统计与评论仍需 YouTube Data API v3
- LLM 从元数据与抽样评论生成情感估计与钩子建议，报告为波斯语
- 支持 once/scheduled 两种运行模式，本地状态存 SQLite（data/trends.db）
- LLM 提供方可配置：默认 OpenAI 兼容端点，OpenAI 可作降级备用

## 适用场景

- 追踪多个 YouTube 频道哪些视频观看增速最快
- 获取波斯语的受众反应与选题建议报告
- 定时轮询并在有达标新视频时向 Telegram 频道推送

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Which videos are picking up views fastest, and what could you try next?** Track YouTube channels, rank recent uplo
> L15: The view count comes from YouTube. Velocity is the average since publication. The model estimates sentiment and sug
> L63: For channel monitoring, put channel IDs in the array, e.g. `["UC..."]`. With an empty list, discovery uses topic se

## 星数曲线

```mermaid
xychart-beta
    title "Sajadapp/Youtube-Trend-Analyzer 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-04 42 → 2027-01-02 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `731e154bfc28` · [字段定义](../../DATASET.md)*
