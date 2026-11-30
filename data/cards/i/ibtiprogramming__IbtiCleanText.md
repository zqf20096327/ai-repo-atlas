# ibtiprogramming/IbtiCleanText

⭐ 3 · HTML · MIT · 推送 2026-11-05 · [GitHub](https://github.com/ibtiprogramming/IbtiCleanText) · [官网](https://ibtiprogramming.github.io/IbtiCleanText/) · 个人维护

**浏览器端 TF-IDF 关键词排序教学工具：粘贴文本即得词重要性**

纯前端运行的文本处理教学应用，实现分句、分词、英文停用词过滤（保护 not/never 等否定词）、简单后缀词干化、规则式 POS 粗标注，以及基于原始计数/二值/TF-IDF 的文档-词矩阵展示。定位为教育用途，README 明确说明 POS 为规则猜测而非训练模型输出、TF-IDF 为统计分析而非语义理解。无需构建步骤或包安装，克隆仓库后打开 index.html 即用，文本全部在浏览器本地处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TF-IDF/原始计数/二值三种文档-词矩阵视图
- 停用词过滤时保护 not/never/nothing 等否定词
- 纯客户端运行，无需服务器或账号
- 无构建步骤，打开 index.html 即可使用

## 适用场景

- 教学演示分词、停用词、TF-IDF 等文本处理流程
- 粘贴一段文本快速查看词的重要性排序
- 学习文档-词矩阵与词频统计的计算方式

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L20: - Builds document-term matrices using raw counts, binary values, or TF-IDF.
> L36: CleanText is a client-side educational tool. It tokenizes text, optionally removes stop words while preserving list

## 星数曲线

```mermaid
xychart-beta
    title "ibtiprogramming/IbtiCleanText 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-11-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-11-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8c30e786f46c` · [字段定义](../../DATASET.md)*
