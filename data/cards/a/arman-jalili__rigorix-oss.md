# arman-jalili/rigorix-oss

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/arman-jalili/rigorix-oss) · [官网](https://rigorix.eu) · 组织维护

**AI agent 关键操作的执行边界与审计层**

面向安全/平台/风控团队的确定性执行边界：agent 意图编译为可审查的计划图，授权与执行时刻分离，在派发前按操作者策略做风险/预算/序列/前置条件检查，不通过即拒绝执行；每个决策写入 HMAC 签名、哈希链、外部锚定的审计账本。强制路径无 LLM，Rust 实现，verifier 开源发布于 crates.io/npm/PyPI（另有 Go/Java 实现）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划时与运行时双点的有序序列策略门控（promote/deny）
- HMAC-SHA256 绑定意图的单一用途、限时人工审批与防重放
- 三层审计证据（Ledger/Projection/Cache）与重推导验证
- 派发前外部前置条件检查，https 强制且结果签名

## 适用场景

- 在 agent 执行付款、数据库迁移、生产变更前做审批与拦截
- 向合规审计方提供防篡改的决策证据链
- 限制 agent 单次运行的调用数、时长与 token 预算
- 检测多步组合（各自合法但序列构成违规）

## 场景标签

`编码 Agent` `工作流自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L17: Rigorix is the deterministic execution boundary underneath your agents: it
> L24: **allowed** to do and proves what they **did** — with no LLM in the enforcement
> L30: `Copilot`, `Aider` and `Codex` keep their own loop and plug into Rigorix over MCP

## 星数曲线

```mermaid
xychart-beta
    title "arman-jalili/rigorix-oss 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-20", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c836e0f8c2f0` · [字段定义](../../DATASET.md)*
