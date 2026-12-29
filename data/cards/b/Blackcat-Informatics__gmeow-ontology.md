# Blackcat-Informatics/gmeow-ontology

⭐ 18 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Blackcat-Informatics/gmeow-ontology) · [官网](https://blackcatinformatics.ca/gmeow) · 组织维护

**把 LLM 输出落为带出处声明的本体引擎与 agent 记忆库**

GMEOW 是一个以 RDF 1.2 为原生逻辑的本体引擎，将每条事实建模为带持有者、置信度、证据与可修订状态的'声明'而非真理，冲突以并存立场保留而非覆盖。围绕同一引擎提供三个产品：Rust CLI（检查本体、验证 bundle、转译 RDF、运行 MCP server）、Grounded-memory MCP server（store_claim/recall/revise_belief 三个工具调用）、GTS ai-package 单文件 agent 记忆格式。术语对齐 85 个外部词表并向 OWL/SHACL/schema.org 等做有损投影。工具层 AGPL-3.0，词表层 CC BY 4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明级溯源建模：持有者/证据/置信度/时间域齐备，含 confabulation 标志
- Grounded-memory MCP server 提供 store_claim/recall/revise_belief 工具
- GTS ai-package：内容寻址、只追加、可签名的单文件 agent 记忆
- 单一声明构造向 OWL/SHACL/JSON-LD/schema.org 等 15+ 词表投影并对齐 85 个外部词表

## 适用场景

- 为 agent 提供可区分'记得的事实'与'模型编造'的记忆层
- 知识工程中记录互相冲突的断言而不强行裁决
- 需要签名验证与审计追踪的 agent 记忆分发

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L17: whether it has since been defeated.** Its flagship use is **grounded agent memory** — store
> L54: |**Grounded-memory MCP server**|`store_claim` / `recall` / `revise_belief` tool-calls for agents, backed by the cla
> L46: - **Friendly front, rigorous engine.** Flat JSON / Pydantic / MCP tools are the front door

## 星数曲线

```mermaid
xychart-beta
    title "Blackcat-Informatics/gmeow-ontology 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 15 --> 19
    line [16, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4b4b40fcde87` · [字段定义](../../DATASET.md)*
