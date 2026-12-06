# xinity-ai/xinity-ai

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/xinity-ai/xinity-ai) · [官网](https://xinity.ai) · 组织维护

**面向无法上云企业的自托管 AI 平台：编排模型并提供 OpenAI 兼容 API**

面向因法规、合规或商业机密无法将数据发送到云端的企业，提供可在自有基础设施上运行的 AI 平台，包含模型编排、OpenAI 兼容 API、带 RBAC 的管理仪表盘、数据标注与导出、多节点扩展。底层使用 Ollama/vLLM 作为推理引擎，自身提供负载均衡、SSO/2FA 认证、多租户隔离、用量跟踪、审计 trail、Prometheus/Grafana 监控，以及供 AI 助手管理基础设施的 MCP server。提供 CLI、Docker Compose、NixOS 三种部署路径，daemon 需安装在 GPU 节点上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，现有 OpenAI SDK 代码只需改 base URL
- 带 RBAC 的 Web 仪表盘与多组织租户隔离、SSO/passkeys/2FA
- 多模型与多 GPU 编排、负载均衡与金丝雀发布
- MCP server 允许 Claude/Cursor 等 AI 助手以自然语言管理基础设施

## 适用场景

- 在受监管行业内部署零数据外流的 LLM 网关
- 统一管理多节点 GPU 上的多个模型并提供 API
- 通过仪表盘管理 API key、组织与用量审计
- 对录制的 LLM 调用进行标注并导出用于微调

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: Xinity gives them a complete AI platform: model orchestration, an OpenAI-compatible API, a management dashboard, da
> L59: **Xinity isn't a model runner: it's the full operations layer.** Ollama and vLLM are excellent inference engines (X

## 星数曲线

```mermaid
xychart-beta
    title "xinity-ai/xinity-ai 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-06"]
    y-axis "stars" 58 --> 69
    line [59, 63, 64, 65, 66, 67, 68, 68]
```

2026-11-06 59 → 2026-12-06 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `89bc1e450dc4` · [字段定义](../../DATASET.md)*
