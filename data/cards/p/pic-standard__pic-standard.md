# pic-standard/pic-standard

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/pic-standard/pic-standard) · [官网](https://madeinpluto.com/pic) · 组织维护

**为 AI agent 的高风险工具调用提供意图与溯源验证门**

PIC 是一个开放协议及其 Python 参考实现：在 agent 执行工具前插入验证门，要求动作提案包含 intent、impact、provenance、claims、evidence、action 七个字段，并用 Ed25519 签名与规范化 attestation 将证据绑定到具体动作。提供 pic-cli 命令行、MCP 工具守卫、LangGraph PICToolNode、OpenClaw 插件与 HTTP 验证 API。验证在本地代码中运行，无需托管账户或模型 API key；协议规范在 v1.0 冻结前仍为草案，v0.9.2 为当前包版本。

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

- 七类影响分级（money/privacy/irreversible 等强制证据绑定）
- Ed25519 签名证据与规范化 PIC-ATT/1.0 attestation 动作绑定
- MCP 守卫与 HTTP bridge 校验实参和已验证提案的一致性
- 91 条一致性测试向量与 Python/TypeScript 双实现

## 适用场景

- agent 发起付款、退款、数据导出前强制验证签名批准
- 将 PIC 作为 LangGraph/MCP 工作流的执行前置门
- 拦截提示注入或伪造发票驱动的越权工具调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: PIC adds a verification gate before tool execution. It checks the action proposal, verifies supporting evidence aga
> L139: |LangGraph|`PICToolNode` verifies proposals and tool names before invoking tools|Integration guide|

## 星数曲线

```mermaid
xychart-beta
    title "pic-standard/pic-standard 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-20", "2026-12-06"]
    y-axis "stars" 67 --> 76
    line [68, 71, 72, 74, 75, 74, 74]
```

2026-11-06 68 → 2026-12-06 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `588be587c855` · [字段定义](../../DATASET.md)*
