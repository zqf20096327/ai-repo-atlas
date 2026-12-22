# kyronelabs/kyrone

⭐ 52 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kyronelabs/kyrone) · [官网](https://kyrone.org) · 组织维护

**核验第三方 AI API 背后模型真伪的链上验证平台**

Kyrone 通过探针法核验第三方 AI API 提供的模型是否与宣称一致：每轮 epoch 用秘密种子生成的探针集（数学、代码、JSON、逻辑等），同时调用目标端点与模型官方参考 API，经相似性检验与嵌入 MMD 检验得出 match/inconclusive/mismatch 判定，结果与 Merkle 数据根发布在 Robinhood Chain（chain id 4663）。Provider 需质押 USDG 上架，确认 mismatch 即罚没；提供 CLI 独立复验 epoch。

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

- 秘密种子探针集 + 开链前提交哈希、结算后揭示，防止事后篡改
- 双检验统计判定：相似性置换检验 + 哈希 n-gram 嵌入 MMD，Bonferroni 合并 p 值
- 判定与原始回答上链（Merkle dataRoot），kyrone-cli 可独立复算验证
- Provider 质押 USDG 机制，mismatch 罚没并分给发现问题的 hunter

## 适用场景

- 验证购买的第三方 API 是否真的在用官方模型
- 作为 hunter 提交探针参与发现 mismatch 获取分成
- 用 CLI 独立复核链上已发布判定与探针集一致性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The touchstone for AI models.** Kyrone checks whether the model behind a third-party AI API is the one you pay for
> L11: - **Probes.** Every epoch uses a fresh probe set (maths, code output, strict JSON, logic, counting, facts) generate

## 星数曲线

```mermaid
xychart-beta
    title "kyronelabs/kyrone 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-21 52 → 2026-12-22 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9e19c4d0b8bc` · [字段定义](../../DATASET.md)*
