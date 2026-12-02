# digital-lake-ai/modelcanon

⭐ 3 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/digital-lake-ai/modelcanon) · [官网](https://github.com/digital-lake-ai/modelcanon#readme) · 组织维护

**给编码 agent 提供模型生命周期/弃用追踪的 MCP 服务器**

面向 AI 编码 agent 的确定性 MCP 服务器：从 Google Gemini、Anthropic Claude、OpenAI、DeepSeek、Kimi、xAI、Z.ai、Qwen 八个提供商的官方机器可读文档采集模型变更与弃用信息，提供 audit_model_id、get_latest_updates、list_active_models 三个只读工具，每条查询附带官方出处 URL。运行时调用 LLM；离线时回退到内置 seed.json 快照。通过 npx/uvx/pip 分发，支持 Linux/macOS/Windows，API key 仅用于可选的在线核对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个只读 MCP 工具：模型 ID 审计（含替代 ID、参数约束）、增量变更日志、活跃模型清单（含定价）
- 每次查询附带官方原始 URL 引用
- 运行时不调用 LLM，离线环境回退到 seed.json 快照
- 提供 CLI：启动 stdio 服务器、审计单个模型 ID、刷新本地缓存

## 适用场景

- 让编码 agent 核查某个 Gemini/Claude/OpenAI 模型 ID 是否已弃用并获取官方替代 ID
- 在 agent 管道中列出当前活跃模型及其上下文窗口与定价
- 追踪多个提供商的模型变更与下线计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Deterministic AI Model Lifecycle, Deprecation &amp; Live API Specification Engine for Coding Agents
> L29: AI coding agents and automated pipelines routinely fail due to **model lifecycle drift**: LLM training cutoffs caus
> L31: **ModelCanon provides a deterministic, citation-backed source of truth via the Model Context Protocol (MCP).** It i

## 星数曲线

```mermaid
xychart-beta
    title "digital-lake-ai/modelcanon 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `74d67dba3475` · [字段定义](../../DATASET.md)*
