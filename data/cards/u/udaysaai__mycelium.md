# udaysaai/mycelium

⭐ 18 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/udaysaai/mycelium) · [官网](https://mycelium-agents.netlify.app) · 个人维护

**为多智能体系统提供本地语义路由的协议与 SDK**

Mycelium 是一个语义边缘路由协议实现：用本地 ChromDB 向量库与 all-MiniLM-L6-v2 嵌入把自然语言意图解析到专用 agent 端点，绕过用云端 LLM 做工具选择的路径。提供 Python（pip）与 JavaScript（npm）SDK、FastAPI 注册服务器、LangChain 适配器与 Anthropic MCP 桥接，并内置 HOL 工具执行拦截、HMAC-SHA256 载荷签名、速率限制与联邦注册表同步。README 提供多组基准数据（100k 节点规模下的延迟与准确率表）。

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

- 本地语义路由：向量发现 + LRU 缓存（冷查询 ~9.6ms，热查询 <0.5ms）
- Python 与 JavaScript 双 SDK，含 LangChain 适配器与 MCP stdio 服务器
- OWASP Agentic ASI02/ASI03 对应的防御机制（HOL Guard、能力注册、速率限制）
- 注册表联邦同步（SHA-256 内容校验、TrustEngine 评分）

## 适用场景

- 多智能体系统规模扩大后降低工具发现的延迟与 API 成本
- 为 Claude Desktop/Cursor 等 MCP 客户端提供本地工具发现层
- 需要对 agent 工具调用做人工确认与权限隔离的场景

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: Mycelium is a decentralized, high-performance **Semantic Edge Routing Protocol**. Powered by a local **ChromaDB Vec
> L85: Mycelium provides native, drop-in SDKs for both Python and JavaScript ecosystems.

## 星数曲线

```mermaid
xychart-beta
    title "udaysaai/mycelium 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7fc2f912ef96` · [字段定义](../../DATASET.md)*
