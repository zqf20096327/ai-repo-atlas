# pic-standard/pic-standard

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/pic-standard/pic-standard) · [官网](https://madeinpluto.com/pic) · 组织维护

**给 AI agent 的高危工具调用加证据验证门的开源标准**

PIC（Provenance & Intent Contracts）是一个开放协议及 Python 参考实现：在 agent 工具执行前插入验证环节，检查包含 intent、impact、provenance、claims、evidence、action 的结构化提案，用操作者配置的可信密钥做 Ed25519 签名/SHA-256 哈希验证，验证失败时由集成方拦截执行。提供 pic-cli、MCP guard、LangGraph 节点、HTTP 桥接与 OpenAPI 契约，含 93 条一致性测试向量。验证在本地代码中运行，不调用模型 API。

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

- 七级 impact 分类（read/write/external/compute/money/privacy/irreversible），高危操作强制声明可信来源
- 规范化 PIC-ATT/1.0 签名认证将证据绑定到具体工具与参数摘要
- 提供 MCP guard、LangGraph PICToolNode、HTTP 桥接与 OpenAPI 契约多种接入方式
- 93 条共享一致性测试向量，含 Python 与 TypeScript 双实现差分 CI

## 适用场景

- 在 agent 发起支付、导出隐私数据、删除资源前做验证拦截
- 为 MCP 服务器或 LangGraph 工具链加参数绑定校验
- 按操作者自管密钥建立签名信任链，拒绝自我声明信任

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: PIC adds a verification gate before tool execution. It checks the action proposal, verifies supporting evidence aga
> L40: PIC gives your application a contract for checking the proposed action and its supporting evidence before execution
> L139: |LangGraph|`PICToolNode` verifies proposals and tool names before invoking tools|Integration guide|

## 星数曲线

```mermaid
xychart-beta
    title "pic-standard/pic-standard 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-20", "2026-12-07"]
    y-axis "stars" 67 --> 76
    line [68, 71, 72, 74, 75, 74, 74]
```

2026-11-07 68 → 2026-12-07 74（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c6d178ab079c` · [字段定义](../../DATASET.md)*
