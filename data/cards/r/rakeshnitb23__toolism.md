# rakeshnitb23/toolism

⭐ 61 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/rakeshnitb23/toolism) · [官网](https://pypi.org/project/toolism/) · 个人维护

**为 Agent 开发者测量并削减 LLM 工具/MCP Schema 的 token 成本**

面向把工具定义随请求发给 LLM 的 Agent 开发者：以 Python 库与 CLI 形式提供 measure/slim/diff/check 四个子命令，自动识别 OpenAI、Anthropic、MCP 与 Bedrock Converse 格式的 JSON Schema，删除模型已知冗余字段（重复 title、nullable anyOf 包装、default: null、未用 $defs 等），并提供基于 hypothesis-jsonschema 的等价性验证与按 baseline 的 CI 门禁（含 GitHub Action）。支持从文件、stdin、stdio MCP 命令或 HTTP 端点读取工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 条默认安全规则均为 validation-equivalent，可选用 --verify 做双向等价检查
- 支持 --mcp/--mcp-config/--mcp-url 直连本地或远程 MCP 服务器列出工具
- check 子命令配合 baseline 文件与 --max-increase/--max-total 阈值形成 CI 门禁
- 提供 Python API（slim_tools）与 GitHub Action 及 14 条文档化重写规则

## 适用场景

- 给 Agent 削减随每次请求发送的工具定义 token 开销
- 在 CI 中监控工具 schema 体积增长并阻止成本回升
- 直接测量自己 MCP 客户端已配置的全部服务器工具成本
- 审查 Pydantic/FastMCP 生成的 schema 冗余并预览 diff

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Your agent pays for its tool definitions on every single request. toolism measures that cost
> L16: `$defs`. toolism removes exactly that, proves or tests that the result accepts the same tool
> L17: calls, and gives you a CI gate so the cost can't creep back up.

## 星数曲线

```mermaid
xychart-beta
    title "rakeshnitb23/toolism 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 17 --> 65
    line [49, 50, 52, 53, 21, 54, 60, 61, 60, 61, 61]
```

2026-10-27 49 → 2026-11-29 61（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5d240189e588` · [字段定义](../../DATASET.md)*
