# gaberil-org/gaberil

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/gaberil-org/gaberil) · [官网](https://gaberil.org) · 个人维护

**整理 Anthropic 错位研究中虚构语言 Gaberil 的资料库**

该仓库汇集 Anthropic 2026 年 12 月错位研究博客 Figure 25 中出现的虚构语言 Gaberil 的已知材料：原文引用、22 个词的机器可读词表，以及一个确定性风格模仿翻译器（浏览器/Node.js/命令行三种用法）。README 明确说明该语言无词典与语法、任何完整翻译均为猜测，并声明项目与任何代币无关。代码为 MIT 许可，词表附署名复用条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 Figure 25 原文与全部 22 个已知词的机器可读词表
- 确定性风格翻译器，提供浏览器脚本、Node.js 与 CLI 三种调用方式
- 附测试脚本 test.js 与来源考证说明
- 声明与 $GABERIL 代币无关

## 适用场景

- 查找 Gaberil 的原始出处与已知词汇
- 用翻译器生成 Gaberil 风格的字符串
- 研究 Anthropic 错位实验中该文本出现的背景

## 场景标签

 · 领域:AI 安全研究资料/数据集

## 证据(README 行号)

> L6: - the original text;
> L7: - all 22 words in machine-readable form;
> L8: - a small translator that imitates its style.

## 星数曲线

```mermaid
xychart-beta
    title "gaberil-org/gaberil 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `42f7f1ad6413` · [字段定义](../../DATASET.md)*
