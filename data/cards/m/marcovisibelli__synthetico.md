# marcovisibelli/synthetico

⭐ 13 · Python · 推送 2026-12-01 · [GitHub](https://github.com/marcovisibelli/synthetico) · 个人维护

**数据科学者的合成表格数据生成器：规则/学习模型/自然语言三种方式**

Synthetico 是一个 Python 库，为原型、测试、ML 实验和演示生成保留隐私的合成表格数据。提供三种生成模式：从真实 CSV 拟合 Gaussian-copula 生成模型并采样；用 Claude 从一句自然语言设计严格 JSON schema（行在本地生成，无逐行 API 成本）；以及内置规则引擎生成 locale 感知的姓名、邮箱、电话等字段。附带评估模块计算保真度（列分布、列对相关性）与隐私指标（精确匹配率、DCR）。通过 pip 或 git clone 安装，提供 CLI 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种生成模式：学习真实数据、自然语言描述、JSON/Python 规则定义
- Gaussian copula 模型含标识符检测、稀有类别合并等隐私保护机制
- 评估模块输出保真度与隐私指标（精确匹配率、DCR 比率）
- schema 为纯 JSON，可审查、编辑、提交，支持 reproducible seed

## 适用场景

- 真实数据不可用、敏感或昂贵时为 ML 实验生成合成数据
- 为原型和演示快速造出带种子可复现的测试数据集
- 评估合成数据与真实数据的保真度和隐私风险

## 场景标签

 · 领域:数据科学/数据生成

## 证据(README 行号)

> L12: Synthetico creates realistic, privacy-preserving datasets for prototyping, testing,
> L19: |🧠|**Learn**|a real CSV|fits a **Gaussian-copula generative model** that learns each column's distribution and the 
> L20: |💬|**Describe**|a sentence|asks **Claude** to design a typed schema (columns, distributions, category mixes, ranges
> L22: |📊|**Evaluate**|real + synthetic CSVs|scores **fidelity** (per-column and pairwise) and **privacy** (exact-match ra

## 星数曲线

```mermaid
xychart-beta
    title "marcovisibelli/synthetico 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-11 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9322b659ebc7` · [字段定义](../../DATASET.md)*
