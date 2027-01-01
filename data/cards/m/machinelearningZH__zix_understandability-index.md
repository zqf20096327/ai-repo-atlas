# machinelearningZH/zix_understandability-index

⭐ 13 · Jupyter Notebook · MIT · 推送 2026-12-06 · [GitHub](https://github.com/machinelearningZH/zix_understandability-index) · 组织维护

**为德语文本评分可读性并估算 CEFR 等级的 Python 库**

ZIX 是苏黎世统计局数据团队维护的 Python 库，输入德语段落，输出 -10 到 10 的可理解性分数并映射到 A1–C2 的近似 CEFR 等级。模型为基于六个文本指标的岭回归（平均句长、简化 RIX、常用词得分、歌德学院 A1/A2/B1 词表重叠），模型与词表随包分发，安装后离线运行、无需 API key。限制：短于五个词不可靠，训练标签为估算而非官方评级，仅分析句法与词汇，纯语言规则需另行审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线评分：安装后本地运行，无需 API key
- 基于六个文本指标的 ridge regression 模型
- 分数直接映射 A1–C2 近似 CEFR 等级
- 附带数据集、训练与评分示例 notebook

## 适用场景

- 对比德语文稿修改前后的可读性变化
- 标记德语文章中需要简化处理的段落
- 为德语学习材料粗略估算 CEFR 难度等级

## 场景标签

 · 领域:自然语言处理/文本可读性

## 证据(README 行号)

> L7: ZIX estimates how easy a German text is to understand. Use it to compare a
> L19: The trained model, scaler, and vocabulary files ship with the package.
> L21: dependencies installed, scoring runs locally without an API key.

## 星数曲线

```mermaid
xychart-beta
    title "machinelearningZH/zix_understandability-index 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ec1a887af853` · [字段定义](../../DATASET.md)*
