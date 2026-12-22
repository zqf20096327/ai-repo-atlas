# expectedparrot/edsl

⭐ 526 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/expectedparrot/edsl) · [官网](https://docs.expectedparrot.com) · 组织维护

**用 Python 库与编码 Agent 设计、运行、分析 AI 问卷与模拟实验**

EDSL 是 Expected Parrot 出品的 MIT 许可 Python 库，面向社会科学与市场研究者：用自然语言描述研究，由编码 Agent（Codex、Claude Code、Cursor 等）生成并运行 EDSL 代码。支持问卷逻辑（分支、追问、量表、预算分配）、LLM 模拟人像作答、真人问卷投放（链接/邮件/Prolific 招募）、数据标注与一致性核查，结果可 SQL 查询、导出 pandas/CSV，并缓存模型响应以复现实验。主要推理经 Expected Parrot 托管服务完成，也可自带模型密钥或连接本地模型服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Expected Parrot API key 可访问 OpenAI、Anthropic、Google 等多家模型的托管推理
- AI 模拟人像与真人作答可同表对比分析
- 支持数据标注、评分卡批量评估、总体预测元问卷等研究设计
- 实验设计以代码形式存在，可缓存模型响应并分享复现

## 适用场景

- 用 LLM 模拟人像做社会调查与市场研究的先导测试
- 把同一问卷同时投放给真人受访者与模型并对比结果
- 对文档、图片或表格批量做编码标注并核查一致性
- 设计跨措辞、人像与模型变量的控制实验

## 场景标签

`数据分析` `科研工具` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L5: Expected Parrot’s EDSL is an MIT-licensed Python library for surveys and simulations. You describe a study in natura
> L200: One Expected Parrot E[🦜] API key gives you access to models from OpenAI, Anthropic, and Google through hosted infe
> L216: |Compare AI models|Ask hundreds of models the same questions with one Expected Parrot key, use your own provider k

## 星数曲线

```mermaid
xychart-beta
    title "expectedparrot/edsl 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 520 --> 527
    line [521, 522, 523, 524, 525, 526, 525, 526, 526]
```

2026-11-23 521 → 2026-12-22 526（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `193781d23756` · [字段定义](../../DATASET.md)*
