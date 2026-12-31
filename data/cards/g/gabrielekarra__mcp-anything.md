# gabrielekarra/mcp-anything

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/gabrielekarra/mcp-anything) · 个人维护

**从 OpenAPI/代码/简报生成 MCP 服务器并给 MCP 服务器评分的 CLI**

一个 Python CLI 工具：把 API 规范（OpenAPI/GraphQL/proto）、代码目录或自然语言简报转成完整实现的 MCP 服务器包（含 SKILL.md 与 eval 用例），并可把生成或现有的 MCP 服务器按 15 条确定性规则静态评分（A 等级/百分制），评估工具列表对 agent 的易用性；另提供 eval 对真实服务器做调用测试，支持生成 SVG 徽章与 GitHub Actions 检查。LLM 步骤可选 Anthropic/OpenAI/OpenRouter/本地模型，全部功能也可用 --no-llm 以确定性方式运行。需要 Python 3.10+，经 PyPI 安装。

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

- 从 OpenAPI/GraphQL/proto/代码目录/自然语言简报生成完整 MCP 服务器包
- 15 条确定性规则对任意 MCP 服务器工具列表评分，同一服务器得分可复现
- 支持 --agent 模式用模型带工具跑 eval 用例并输出通过率
- 生成模式静态检测 27 种源类型，覆盖 8 个生态，无需 LLM

## 适用场景

- 把现有 Flask/FastAPI/Spring 等应用包装成 MCP 工具给 agent 使用
- 在 CI 里对团队 MCP 服务器做评分门禁与徽章展示
- 对比不同 MCP 客户端生态里服务器的可用性并产出可复现榜单

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: MCP-Anything turns an API spec, a codebase, or a plain-language brief into a fully implemented MCP server, and grad
> L79: The grade is a static review of the tool list, the part of a server an agent actually sees, on fifteen rules. Every

## 星数曲线

```mermaid
xychart-beta
    title "gabrielekarra/mcp-anything 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 66 --> 85
    line [67, 68, 69, 70, 71, 73, 74, 76, 77, 78, 79, 80, 81, 82, 83, 84]
```

2026-12-02 67 → 2026-12-31 84（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a0d6c0e856a9` · [字段定义](../../DATASET.md)*
