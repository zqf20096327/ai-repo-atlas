# Senseitraknot/NutriVerse-Coach

⭐ 87 · 推送 2026-12-09 · [GitHub](https://github.com/Senseitraknot/NutriVerse-Coach) · 个人维护

**面向个人用户的情绪与时间感知健康饮食规划应用**

CogniPlate 是一款饮食管理应用，根据用户的作息时间、情绪打卡与饮食记录生成食谱建议和份量调整。核心机制包括：拖拽式周计划画布（根据用户改动调整后续推荐）、自然语言对话式饮食日志、多语言界面、家庭共享模式与每周饮食模式可视化。技术栈为 React/Node.js/PostgreSQL 前后端加 Python/scikit-learn 的 ML 微服务（提供 /predict 接口）与 Flutter 移动端。README 明确其为决策支持工具而非医疗器械，建议不构成医疗意见。开发预览阶段，需自行配置数据库与环境变量运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 情绪与时间上下文感知的食谱与份量建议
- 自然语言对话式饮食日志（解析语句并记录）
- 家庭共享模式合并采购清单
- ML 微服务以 /predict 接口输出个性化建议

## 适用场景

- 记录每日饮食与情绪并获得当餐食谱建议
- 为家庭多人口味统一生成购物清单
- 按周编辑和调整自动生成的膳食计划

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L56: |AI Engine|Python, scikit‑learn, custom LSTM for meal‑sequence prediction|
> L74: For the database schema, a `schema.sql` file is provided in `services/db/`. Apply it to your local Postgres instanc

## 星数曲线

```mermaid
xychart-beta
    title "Senseitraknot/NutriVerse-Coach 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-10 87 → 2026-12-11 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `bab253f1cb39` · [字段定义](../../DATASET.md)*
