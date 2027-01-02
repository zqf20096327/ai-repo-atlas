# neurosymbolic-ai/open-medical-reasoning

⭐ 19 · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/neurosymbolic-ai/open-medical-reasoning) · [官网](https://ypipe.com/reasoning/open-medical-reasoning/) · 组织维护

**面向临床研究者的确定性神经符号医学知识模块库**

该仓库收录 186 个从临床研究与指南符号化而来的 KnowledgeModules，以 .knowledgemodule/.rules/.triples 格式提供确定性符号规则、半开区间实验室参考范围、精确评分公式与 RDF/SKOS 本体，并附带逐字来源引用（PMID/DOI）。运行需下载安装 YPipe 平台（macOS/Windows/Linux），在本地 CPU/NPU 离线执行 0.8B–32B 模型与符号规则；另通过 MCP Server 供 Claude、ChatGPT、Cursor 等 AI 助手接入。声明仅限研究与教育用途，不构成医疗建议。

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

- 186 个带 CC-BY-4.0 许可的临床知识模块，附 DOI/PMID 逐字溯源
- 确定性符号规则与精确公式执行，支持 100% 本地离线运行
- 提供 MCP Server 与 ypipe_inspect_module / ypipe_evaluate 接口
- RDF/SKOS 本体与 .ypipe 模块文件格式

## 适用场景

- 在本地复现临床研究中的阈值与公式计算
- 让 AI 助手通过 MCP 查询临床参数的精确区间与出处
- 在数据不出本地的约束下做临床知识推理研究

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: Declarative, machine-verifiable **deterministic neuro-symbolic AI** clinical KnowledgeModules (`.knowledgemodule.ypi
> L32: ## Modules (186)

## 星数曲线

```mermaid
xychart-beta
    title "neurosymbolic-ai/open-medical-reasoning 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 9, 11, 15, 17, 18, 19, 19]
```

2026-12-18 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ec36f77b8545` · [字段定义](../../DATASET.md)*
