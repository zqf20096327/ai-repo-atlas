# trustabl/trustabl-rulebook

⭐ 68 · Python · GPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/trustabl/trustabl-rulebook) · 组织维护

**为开发者解析 Agent 可靠性分析器每条规则的威胁模型文档集**

trustabl 静态分析器的规则说明文档仓库：规则 YAML 存于 companion 仓库 agent-reliability-rules，此处存放规则索引与 rationale 文档（威胁模型、检测方式、参考），覆盖 8 个 agent 框架、MCP 协议与 Claude Skills 三个规则族。仓库为纯文档，引擎不读取；索引由工具生成并在 CI 中校验 rationale 覆盖完整性，人类可借此查阅规则为何触发。风险分按 severity 权重×confidence 计算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 8 个 agent SDK 框架、MCP 协议与 Claude Skills 的规则索引
- 每条规则配威胁模型 rationale 文档并由 CI 强制校验覆盖
- POLICY_INDEX.md 由 tools/gen_index.py 自动生成防手工漂移
- 提供规则贡献流程与文档模板

## 适用场景

- 查阅 trustabl 分析器某条规则为何触发及其威胁模型
- 为 agent 可靠性规则贡献新规则与配套说明文档
- 按 SDK 浏览 agent 框架的可靠性风险规则清单

## 场景标签

 · 领域:AI 工程/Agent 可观测与安全

## 证据(README 行号)

> L5: Index and rationale docs for the trustabl
> L8: repo links into them and explains the threat model behind each rule.
> L66: This repo is **documentation only** — it contains no rule YAML and the trustabl
> L30: |docs/Policy/|Paired rationale docs (threat model, detection, references)|

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-rulebook 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 39 --> 71
    line [41, 43, 46, 47, 51, 41, 62, 63, 64, 69, 68, 68]
```

2026-10-27 41 → 2026-11-29 68（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a3a935c497f0` · [字段定义](../../DATASET.md)*
