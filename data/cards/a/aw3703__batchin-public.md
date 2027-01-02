# aw3703/batchin-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护

**为开源模型提供 OpenAI/Anthropic 兼容 API 网关及配套工具包**

BatchIn 提供单一 API 网关（api.batchin.tech），以 OpenAI 与 Anthropic 兼容协议暴露多个开源权重与多模态模型，面向使用编码 agent 和命令行客户端的开发者，附带 USD 按量计费、可选 Ed25519 签名用量回执、MCP server，以及可在本地无 API key 运行的开源包：JSON 修复引擎、流式竞速与预算护栏、Batch JSONL 工具、离线回执签名验证 SDK 和零依赖本地评测。Monorepo 含 TS/Python SDK、CLI、Agent Skills；Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容网关，指向现有客户端无需改写 SDK
- RFC 8032 Ed25519 签名用量回执，可离线验证
- 零 token 确定性 JSON/tool-call 修复引擎，附 100 条 fixture 测试
- 零依赖本地物理/控制评测 harness，约 4 秒运行

## 适用场景

- 让 Claude Code/Cline/Cursor 等编码客户端接入开源模型
- 对计费执行生成可审计的密码学签名回执
- 本地校验与切分 Batch API JSONL 任务并预估成本
- 检测多步数值任务上的量化异常或模型替换

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A single OpenAI- and Anthropic-compatible API gateway for coding agents and developers running frontier open-weigh
> L36: Use BatchIn's open-source agent infrastructure packages locally with **any** LLM provider (OpenAI, Anthropic, Ollam
> L113: |Python SDK|`packages/sdk-python`|Async/sync Python client & LangChain adapter|

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 72 --> 90
    line [89, 81, 73, 73]
```

2026-12-04 89 → 2027-01-02 73（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7578800a842f` · [字段定义](../../DATASET.md)*
