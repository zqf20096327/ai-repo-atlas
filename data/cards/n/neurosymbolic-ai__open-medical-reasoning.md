# neurosymbolic-ai/open-medical-reasoning

⭐ 17 · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/neurosymbolic-ai/open-medical-reasoning) · [官网](https://ypipe.com/reasoning/open-medical-reasoning/) · 组织维护

**面向科研的确定性神经符号医学知识模块集合，可本地运行**

收录 14 个以 .knowledgemodule/.rules/.triples 格式表达的神经符号临床知识模块，将临床研究与指南符号化为可机读的规则、实验室区间、评分公式与 RDF/SKOS 本体，并附 PMID/DOI 溯源。模块设计为在 YPipe 平台上以 0.8B–32B 本地模型配合确定性规则离线执行，也可通过 MCP 服务器接入 Claude、ChatGPT、Cursor 等 agent 查询模块参数。声明仅供研究与教育用途，非医疗建议。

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

- 14 个临床知识模块，含规则、半开区间、评分公式与 RDF/SKOS 本体
- 规则附逐字来源引文，直接链接 PMID/DOI
- 支持 100% 本地离线执行（CPU/NPU，0.8B–32B 模型）
- 提供 MCP 服务器供 AI agent 检索与执行模块

## 适用场景

- 在本地离线环境复现临床研究中的阈值与公式推理
- 让 AI 编码代理通过 MCP 查询临床阈值与参数而非凭记忆作答
- 为医疗 AI 研究提供可验证的符号化规则与本体数据

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L32: ## Modules (14)
> L34: |Study|Areas & Keywords|License|Links|
> L5: Declarative, machine-verifiable **deterministic neuro-symbolic AI** clinical KnowledgeModules (`.knowledgemodule.ypi

## 星数曲线

```mermaid
xychart-beta
    title "neurosymbolic-ai/open-medical-reasoning 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 9, 11, 15, 17, 17]
```

2026-12-18 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `334cf819ff6b` · [字段定义](../../DATASET.md)*
