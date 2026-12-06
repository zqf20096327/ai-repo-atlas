# rakeshnitb23/toolism

⭐ 61 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rakeshnitb23/toolism) · [官网](https://pypi.org/project/toolism/) · 个人维护

**面向 agent 开发者：测量并安全削减 LLM 工具/MCP schema 的 token 成本**

一个 Python CLI 与库，读取 OpenAI/Anthropic/MCP/Bedrock Converse 格式的工具定义 JSON，测量每次请求随 schema 发送的 token 开销；通过一组默认等价改写规则（去除重复 title、冗余 anyOf、无用 $defs 等）压缩 schema，输出与输入同格式的精简结果；可选 --verify 用 hypothesis-jsonschema 反例搜索验证等价性，等价失败时回滚对应规则。提供 diff 预览、CI 基线门禁（check 命令与 GitHub Action）防止成本回升。需安装 toolism[mcp] 扩展才能直连 MCP 服务器；精简效果依赖原始 schema 的冗余程度，手工精调的 schema 节省有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 测量 OpenAI/Anthropic/MCP/Bedrock Converse 工具定义 token 成本，格式自动检测
- 默认安全规则压缩 schema，声称在基准语料上总计削减 33.2%
- --verify 双向等价校验，命中反例时按规则回滚
- check 命令与 GitHub Action 提供基线门禁，退出码区分超支/错误/分词器缺失

## 适用场景

- 压缩 MCP 服务器的工具定义，降低 agent 每次请求的 token 开销
- 在 CI 中用基线门禁防止工具 schema 成本随迭代增长
- 评估 Pydantic/FastMCP 生成 schema 的冗余程度

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Your agent pays for its tool definitions on every single request. toolism measures that cost
> L12: Every tool you give an LLM (OpenAI function, Anthropic tool, MCP server tool) is sent as JSON
> L237: `slim_tools` is cached by input and returns fresh objects each call. See

## 星数曲线

```mermaid
xychart-beta
    title "rakeshnitb23/toolism 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 17 --> 65
    line [21, 54, 60, 61, 60, 61, 61]
```

2026-11-06 21 → 2026-12-06 61（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `203b13ddb2d0` · [字段定义](../../DATASET.md)*
