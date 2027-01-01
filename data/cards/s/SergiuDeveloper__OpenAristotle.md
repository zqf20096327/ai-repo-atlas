# SergiuDeveloper/OpenAristotle

⭐ 27 · Prolog · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/SergiuDeveloper/OpenAristotle) · [官网](https://open-aristotle.com) · 个人维护

**给 AI 代理提供可验证、可溯源的逻辑知识库与推理服务**

从维基百科条目中由 AI 抽取逻辑事实，构建开放知识库，用 SWI-Prolog 逻辑引擎（而非语言模型）推导答案，包括跨条目的多跳问题，每个答案附证明树并溯源到具体文章版本。提供免费 API、MCP 服务器（收录于官方 MCP Registry）、公开 SPARQL 端点，整库发布于 Hugging Face。模型仅负责把文本翻译成事实、把问题翻译成查询；定位为研究项目，事实可能错误或不完整，声明不构成医疗等建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SWI-Prolog 引擎做全部推理，答案可溯源到文章版本
- MCP 服务器与免费 API 供 AI 助手接入查询
- 知识库整库发布于 Hugging Face，并支持 SPARQL/RDF 导出
- 查询在只读沙箱中运行，有时间与内存限制

## 适用场景

- 让 AI 助手通过 MCP 查询可引用来源的事实
- 对药物禁忌等安全规则做确定性推理检查
- 研究神经符号问答与知识表示形式化

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L24:  🤗 The whole knowledge base is on Hugging Face: SergiuNistor/openaristotle, updated every time new facts are merged
> L35: - **2026-12-10** · OpenAristotle launches, with a free API and an MCP server listed in the official MCP Registry.
> L43: A knowledge base stores facts. OpenAristotle also **reasons** over them with a logic engine (SWI-Prolog), so it ans

## 星数曲线

```mermaid
xychart-beta
    title "SergiuDeveloper/OpenAristotle 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 28
    line [11, 13, 14, 15, 16, 17, 18, 20, 21, 24, 27]
```

2026-12-10 11 → 2027-01-01 27（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3c9bb416c87e` · [字段定义](../../DATASET.md)*
