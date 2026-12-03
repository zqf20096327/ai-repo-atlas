# xinity-ai/xinity-ai

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/xinity-ai/xinity-ai) · [官网](https://xinity.ai) · 组织维护

**企业本地化 AI 平台：数据不出内网运行 LLM 并集中管理**

面向受监管、数据无法出云的企业（GDPR、银行保密、商业机密等场景）的开源 AI 平台，运行在自有基础设施上，声明零数据外流。功能覆盖模型编排、OpenAI 兼容 API 网关、带 RBAC/SSO/2FA 的管理仪表盘、多组织租户隔离、审计追踪、用量追踪，以及数据标注与导出供下游微调。多节点部署时守护进程运行在 GPU 节点上，底层使用 Ollama/vLLM 作为推理引擎。提供 CLI、Docker Compose、NixOS 三种部署路线，TypeScript 编写，Bun 运行时。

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

- OpenAI 兼容 API，现有 OpenAI SDK 代码改 base URL 即可接入
- 管理仪表盘含 RBAC、SSO(OIDC)/passkey/2FA、多组织租户隔离
- 多模型与多 GPU 编排、负载均衡、金丝雀部署
- MCP server 支持通过 Claude/Cursor 等助手管理基础设施

## 适用场景

- 在自有服务器上运行 LLM 且要求零数据外流的合规场景
- 多团队/多组织共用一套内部 AI 平台并隔离租户
- 为下游微调收集标注与导出对话数据
- 通过 MCP 让 AI 助手以自然语言管理推理基础设施

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The open-source AI platform for enterprises that cannot send data to the cloud:
> L25: Xinity gives them a complete AI platform: model orchestration, an OpenAI-compatible API, a management dashboard, da
> L59: **Xinity isn't a model runner: it's the full operations layer.** Ollama and vLLM are excellent inference engines (X

## 星数曲线

```mermaid
xychart-beta
    title "xinity-ai/xinity-ai 星数(近 9 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 58 --> 69
    line [61, 59, 63, 64, 65, 66, 67, 68, 68]
```

2026-10-31 61 → 2026-12-03 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `42446a3cb6b4` · [字段定义](../../DATASET.md)*
