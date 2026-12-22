# sign-protocol/sign-lang

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/sign-protocol/sign-lang) · [官网](https://sign-protocol.github.io/sign-lang/) · 组织维护

**面向 agent 的知识交付规范：编制索引与按需取用的知识文件**

SIGN 是一个开放文件格式规范（Apache 2.0），用于将领域知识、规则与治理约束编译为 agent 可消费的两层结构：Layer 1 索引（每文档约一条摘要，约 400 token，注入系统提示），Layer 2 全文通过 get_canon_doc(id) 按需获取。配套 Node.js 编写的验证器与编译器，无需安装依赖，git clone 后即可运行；compile 输出索引、bundle、manifest 及 SHA-256 校验。README 另推广同公司商业产品 Charter，需区域负责人审批流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两层交付机制：索引注入系统提示，全文按 ID 按需获取
- 验证器零依赖，Git + Node.js 18 即可运行
- 表达结构、关系、推理规则、约束、溯源与治理元数据
- 声明 token 效率对比：同文档较 JSON 减少 50–61% token

## 适用场景

- 为生产级 agent 系统提供带治理的领域知识与业务规则
- 在 token 预算受限下向 agent 注入知识索引
- 为知识文档建立版本、审批与生命周期管理

## 场景标签

 · 领域:AI 基础设施/agent 知识规范

## 证据(README 行号)

> L42: SIGN is the contract layer between a governed knowledge graph and the agents that consume it. It expresses structur
> L3:  How SIGN delivers knowledge to an agent. Your SIGN files compile into two layers. Layer 1, the index, holds the ID,
> L83: git clone https://github.com/sign-protocol/sign-lang.git

## 星数曲线

```mermaid
xychart-beta
    title "sign-protocol/sign-lang 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4025c0be9f06` · [字段定义](../../DATASET.md)*
