# AndreiGanin2910/Avito-ML-Cup-2026-RecSys

⭐ 3 · Python · 推送 2026-12-12 · [GitHub](https://github.com/AndreiGanin2910/Avito-ML-Cup-2026-RecSys) · [官网](https://ods.ai/competitions/avitotechrecsys2026) · 个人维护

**Avito ML Cup 2026 推荐排序竞赛方案：Transformer+LightGBM OOF 集成**

针对 Avito ML Cup 2026 个性与排序竞赛的参赛方案源码，按推荐流内部对广告排序。核心组件包括：编码用户历史（至多 256 个事件）并通过 cross-attention/self-attention 处理候选的 Transformer、基于表格特征的 LightGBM 排序器（用于空历史流）、带预训练编码器的早期神经排序器，以及数值特征时间修正项；各组件得分在 feed_id 内标准化后按固定权重融合。README 提供本地验证 NDCG 数值表、运行入口脚本与代码导读；需 Python 3.11+，竞赛数据、Parquet 文件与权重另行存放，完整重训需原始数据且仓库缺少部分辅助模块。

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

- Transformer 编码 256 事件用户历史，候选经 cross-attention 读取历史
- LightGBM 排序器单独处理空历史推荐流
- 组件得分 feed 内标准化后按 0.8/0.1/0.1/0.1 权重融合
- 提供从保存的预测组装集成的已验证入口 make_v16.py

## 适用场景

- 复现该竞赛方案的验证指标与提交文件
- 学习 Transformer 历史编码与 OOF 集成的排序实现
- 参考空历史场景的 LightGBM 兜底策略

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L5: Решение v16 ранжирует объявления внутри каждой рекомендательной ленты Авито. В основе — Transformer по истории польз
> L13: |`m9 → vft9`|Transformer кодирует до 256 событий истории. Кандидаты обращаются к истории через cross-attention и об

## 星数曲线

```mermaid
xychart-beta
    title "AndreiGanin2910/Avito-ML-Cup-2026-RecSys 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `386b0c2b3fa9` · [字段定义](../../DATASET.md)*
