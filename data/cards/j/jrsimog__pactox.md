# jrsimog/pactox

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/jrsimog/pactox) · [官网](https://jrsimog.github.io/pactox/) · 个人维护

**MCP 服务器合约审计 CLI：破坏性变更、多 LLM 兼容与安全检查**

以单个 Rust 静态二进制提供的 MCP（Model Context Protocol）服务器审计工具：通过 stdio 与 Streamable HTTP/SSE 捕获服务器工具目录，生成规范合约 lockfile，检测破坏性变更并给出 SemVer 建议，校验工具 JSON Schema 对多 LLM 提供方配置的兼容性，检查 PR token 预算与提示注入、工具投毒、跨服务器遮蔽等安全问题。提供 GitHub Action 与 SARIF 2.1.0 CI 门禁、交互式 HTML 报告、内置只读 MCP 服务器与零依赖 LSP。面向开发与运维 MCP 服务器的团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 破坏性变更 diff 与 SemVer 升级建议（lockfile 基线对比）
- 多 LLM 提供方 JSON Schema 兼容检查（claude/gemini/openai 等配置）
- token 预算控制与 PR 内脱敏粘性评论
- SARIF 2.1.0 报告与 GitHub Action CI 门禁

## 适用场景

- 在 CI 中拦截 MCP 服务器的破坏性合约变更
- 确保工具 schema 同时兼容多家 LLM 提供方
- 审计 MCP 工具元数据中的提示注入与遮蔽风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: All-in-one Rust auditor for **Model Context Protocol (MCP)** servers: live `stdio` and Streamable HTTP/SSE capture (
> L177: `pactox` replaces fragmented Node and Python scripts with **one deterministic Rust binary** built as the `oasdiff`

## 星数曲线

```mermaid
xychart-beta
    title "jrsimog/pactox 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1aae11e055cf` · [字段定义](../../DATASET.md)*
