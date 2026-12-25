# aarora79/my-ai-assets

⭐ 24 · HTML · MIT-0 · 推送 2026-12-21 · [GitHub](https://github.com/aarora79/my-ai-assets) · 个人维护

**面向 Claude 等 LLM 用户的提示词模板与 Agent 技能合集**

仓库收集两类 AI 资产：可复制粘贴的提示词模板与可被 coding agent 加载的技能。提示词部分包含基于 Feynman 技巧的学术论文分析（附 per-paper 生成脚本与 worked examples）和基于 Damodaran 估值框架的股票组合分析；技能部分提供 writing（含 prose-scan.py 检测脚本）、poster-making（生成 A4 海报 HTML/PNG/PDF）、explainer（生成自包含 HTML 讲解页）。使用方式为复制模板、填入占位符、粘贴到 Claude/Perplexity 等助手。MIT-0 许可，声明仅供教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Feynman 技巧学术论论文分析模板，附批量生成脚本与实例结果
- Damodaran 估值框架的股票/组合分析模板，个人输入留在本地
- 三个 Agent Skills：writing、poster-making、explainer，含 prose-scan.py 检测工具
- 技能可放入 .claude/skills/ 供 Claude Code 等加载

## 适用场景

- 用结构化模板拆解和理解学术论文
- 按估值框架分析股票与投资组合
- 让 coding agent 自动改写文案或生成海报/讲解页

## 场景标签

`提示工程` `AI 写作` `金融量化` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: A collection of prompt templates and reusable skills for working with Claude and other LLMs.
> L9: - **Prompts** (`prompts/`) - copy-paste prompt templates that guide a model through a specific analytical or educati
> L10: - **Skills** (`skills/`) - reusable Agent Skills that a coding agent or assistant loads to change how it works on a

## 星数曲线

```mermaid
xychart-beta
    title "aarora79/my-ai-assets 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `87f5512033fa` · [字段定义](../../DATASET.md)*
