# Vir-Multiplicis/ai-frameworks

⭐ 31 · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Vir-Multiplicis/ai-frameworks) · 个人维护

**提升 LLM 推理可靠性与引用审计的提示词框架集**

配套 Medium 上 AI 安全、治理与对齐系列文章的提示词框架仓库，包含两个框架：ELT（通过对话算子认知签名建模、置信度门控、W 形注意力加权、上下文治理等组件，改善长上下文下的推理质量与对齐）和 TC（检验声称来源是否真正支撑论断，用于文本归因、AI 幻觉检测与法律/医学引用审计）。框架以提示词/markup 形式提供，放在仓库文件夹内，使用方式为在会话中加载，不涉及代码安装；组件按 Deployed/Beta/开发中标注状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ELT 含 8 个已部署组件（AC/ECG/AG/OA/TB/CM/CVR/IY）与 1 个 beta 组件
- TC 提供 Core/Legal/Medical 三个版本，用于引用与证据审计
- 组件以提示词 markup 形式在 GitHub 文件夹中提供
- CC BY 4.0 许可，文档随 Medium 系列更新

## 适用场景

- 长上下文对话中改善模型推理与置信度校准
- 检测 AI 生成的不实引用与幻觉出处
- 法律与医学领域的引用可靠性审计

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A repository of prompt frameworks developed alongside the AI safety, governance, and alignment series published on M
> L116: See the `/Epistemic Lattice Tethering (ELT)` folder for current prompts and implementations of the ELT components,

## 星数曲线

```mermaid
xychart-beta
    title "Vir-Multiplicis/ai-frameworks 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-18", "2026-12-10"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-11 30 → 2026-12-10 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `c8bb78d3b3a0` · [字段定义](../../DATASET.md)*
