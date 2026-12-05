# gabrielekarra/mcp-anything

⭐ 69 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/gabrielekarra/mcp-anything) · 个人维护

**从 API/代码生成 MCP 服务器的 CLI，并为 agent 可用性评分**

CLI 工具，将 OpenAPI/GraphQL/proto 规范、代码目录或自然语言 brief 转换为完整的 MCP 服务器包（含 SKILL.md 与 eval 用例），并把生成结果一键写入 claude-code/claude-desktop/cursor/vscode 配置。另一条功能线是 grade：按 15 条确定性规则静态评审任意 MCP 服务器的工具列表并给出分数，可输出 SVG 徽章并在 GitHub Actions 中作为 CI 阈值检查；eval 支持直连调用或交给模型执行用例。LLM 步骤可用 anthropic/openai/openrouter/ollama/本地 OpenAI 兼容后端，也可用 --no-llm 全确定性运行。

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

- 从 API 规范、代码目录或 brief 生成可 pip 安装的 MCP 服务器包
- 15 条确定性规则对任意 MCP 服务器工具列表静态评分（A 级/百分制）
- 支持 Claude Code 插件形式使用，无需手动安装
- 支持 27 种源类型、8 个生态的静态检测，无 LLM 也可运行

## 适用场景

- 把现有 Flask/FastAPI/Spring 应用封装成 MCP 工具
- 在 CI 中为 MCP 服务器的 agent 可用性设最低分数门槛
- 评测不同 MCP 服务器对 agent 的易用程度并发布排行榜

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: MCP-Anything turns an API spec, a codebase, or a plain-language brief into a fully implemented MCP server, and grad
> L79: The grade is a static review of the tool list, the part of a server an agent actually sees, on fifteen rules. Every
> L159: |`--model`|Provider|Needs|

## 星数曲线

```mermaid
xychart-beta
    title "gabrielekarra/mcp-anything 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 52 --> 70
    line [55, 53, 56, 57, 58, 59, 60, 61, 63, 65, 66, 67, 68, 69, 69]
```

2026-11-02 55 → 2026-12-05 69（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `87fd1993ba88` · [字段定义](../../DATASET.md)*
