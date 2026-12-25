# huizhi-ai/Agent-for-Catalog-Curation

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huizhi-ai/Agent-for-Catalog-Curation) · 组织维护 · 中文 README

**电商目录内容治理 AI Agent：草稿-人审-安全回写**

面向产品目录维护的 AI Agent 工具链：由 LLM 生成目录字段草稿，经确定性 YAML 规则门（RuleGate）拦截编造数字与冲突承诺，人工在 CLI 或本地 Review Studio 审阅词级 diff 并以 SHA-256 token 签批；回写阶段要求显式 --write、检测并发编辑漂移（stale_snapshot）、不做盲目重试，最后通过 readback 校验并支持回滚。默认离线 mock Provider，无网络无 API key 即可运行演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草稿、确定性规则检查、人工 diff 审批、事务性写回四阶段分离
- 本地 Review Studio 展示词级 diff，UI 设计上不含目标写端点
- 内置 stdio MCP（7 Tools/2 Resources/3 Prompts），附 SKILL.md 与 llms.txt
- stale_snapshot 漂移跳过、幂等键与 write_uncertain 状态保证写安全

## 适用场景

- 批量修订商品目录文案但要求人工审批后才落库
- 多人协作目录中防止覆盖他人同时段的编辑
- 把目录治理工具接入 Claude Code/Cursor 等 MCP agent 使用

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Safety-gated AI agent for product-catalog content curation: draft with an LLM, enforce deterministic YAML rules, a
> L121: |`draft`|Asks the LLM provider for JSON and runs the deterministic rule pack.|
> L146: |`opencurator.llm_providers`|`mock`, `openai`|

## 星数曲线

```mermaid
xychart-beta
    title "huizhi-ai/Agent-for-Catalog-Curation 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4a275f265cdb` · [字段定义](../../DATASET.md)*
