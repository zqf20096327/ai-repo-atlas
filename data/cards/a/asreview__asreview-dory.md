# asreview/asreview-dory

⭐ 13 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/asreview/asreview-dory) · [官网](https://asreview.ai) · 组织维护

**为 ASReview LAB 增加深度学习与嵌入模型的官方扩展**

ASReview 官方扩展，由 ASReview LAB 团队维护，为 ASReview 软件提供新的分类器与特征提取器：特征提取器含 Doc2Vec、GTR T5、LaBSE、MPNet、Multilingual E5、MXBAI、TF-IDF+MXBAI 混合及 XLM RoBERTa；分类器含 AdaBoost、三种神经网络与 XGBoost。通过 PyPI 安装后在 ASReview 前端与 CLI 中可用，支持预加载模型缓存，兼容 ASReview 2 及以上版本；Python 3.14+ 下 Doc2Vec 不可用，macOS 使用 XGBoost 需先装 OpenMP。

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

- 提供 8 种特征提取器（含 Doc2Vec、GTR T5、LaBSE、MPNet 等）
- 提供 5 种分类器（含 XGBoost、三种神经网络、AdaBoost）
- asreview dory cache 命令可预加载模型避免运行时下载
- 兼容 ASReview 2+，插件在前端与 CLI 中均可用

## 适用场景

- 在 ASReview 系统综述筛选中使用嵌入模型替换轻量模型
- 为多语言文献筛选选择 Multilingual E5、LaBSE 等特征提取器
- 通过 cache 命令提前缓存模型以离线运行模拟
- 按自定义模型文档接入自己的分类器或特征提取器

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L8: ASReview Dory is an extension to the [ASReview
> L9: software](https://github.com/asreview/asreview), providing new models for
> L40:  GTR T5

## 星数曲线

```mermaid
xychart-beta
    title "asreview/asreview-dory 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-27", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-01 14 → 2026-12-31 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d13cf3ec3b11` · [字段定义](../../DATASET.md)*
