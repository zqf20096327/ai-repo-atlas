# BerriAI/litellm-observatory

⭐ 10 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/BerriAI/litellm-observatory) · 组织维护

**为 LiteLLM 部署提供端到端测试与结果推送的编排工具**

面向 LiteLLM 部署的测试编排服务器：通过 HTTP API 触发预定义测试套件，覆盖 provider 可靠性（OpenAI/Azure、Bedrock、Vertex AI 伪造端点路径）、MCP 端点可用性与连通性检查；请求进入队列并以默认 5 并发执行，重复请求返回 409，测试完成后将结果发送到 Slack。用 Poetry 安装，以 Python 运行服务器，所有接口需 API key 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP API 触发测试套件，队列执行并支持并发控制与去重
- 内置 5 类测试套件：OpenAI/Azure 可靠性、Bedrock/VertexAI 伪造端点路径、MCP 端点轮询、连通性检查
- 测试结果通过 Slack webhook 推送
- /health 端点暴露部署版本

## 适用场景

- 对自建 LiteLLM 网关做长时间可靠性回归测试
- 验证部署可达性与 API key 配置
- 持续轮询 MCP 服务器工具可用性
- 把测试结果自动推送到团队 Slack 频道

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Testing orchestrator for LiteLLM deployments. Run test suites against your LiteLLM instances and receive results via
> L78: |`TestOAIAzureRelease`|Long-running reliability test for OpenAI/Azure providers. Catches HTTP client lifecycle regr
> L81: |`TestMCPRelease`|Long-running reliability test for MCP endpoints. Continuously polls `/v1/mcp/tools` and verifies 

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm-observatory 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ae7d6013fabc` · [字段定义](../../DATASET.md)*
