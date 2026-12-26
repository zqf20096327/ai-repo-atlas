# minipuft/claude-prompts-mcp

⭐ 192 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/minipuft/claude-prompts-mcp) · [官网](https://github.com/minipuft/claude-prompts-mcp/tree/main/docs) · 组织维护

**给 AI 编码客户端的 MCP 服务器：复用提示模板与多步工作流链**

一个面向 AI 编码客户端的 MCP 服务器，提供可版本化的提示模板、推理框架、输出样式与验证门（gate）四类原语，通过 >>、-->、:: 等操作符在对话中组合多步工作流，支持步骤间上下文传递、子代理交接与 shell 命令验证循环。通过三个 MCP 工具（prompt_engine、resource_manager、system_control）暴露能力；工作流以 YAML 编写，可导出为 Claude Code、Cursor、Codex、OpenCode 的原生技能。通过插件、npm 或 MCP 配置接入 8 种客户端，hook 覆盖程度因客户端而异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类可组合原语：模板 >>、验证门 ::、推理框架 ^、样式 #，全部热重载并支持版本回滚
- 多步链支持上下文线程、子代理交接与 shell 验证循环（:: verify:"npm test"）
- YAML 一次编写，skills:export 编译为 Claude Code、Cursor、Codex、OpenCode 原生技能
- 内置 52 个提示模板（9 类），AI 可经 resource_manager 自行创建与版本化新资源

## 适用场景

- 把重复使用的提示词沉淀为带参数的版本化模板供团队共享
- 在对话中组合多步代码审查/实现链并在步骤间做验证门检查
- 将同一套工作流导出为不同客户端的原生技能

## 场景标签

`提示工程` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: Claude Prompts adds reusable prompt resources, composable chains, validation gates, and client-native skill export.
> L25: |Client-native skill format|Author once as YAML, export to any client with `skills:export`|
> L33: - **Works with** Claude Code, Claude Desktop, Cursor, VS Code, OpenCode, Gemini CLI, Codex, and Windsurf. Hook cove

## 星数曲线

```mermaid
xychart-beta
    title "minipuft/claude-prompts-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 190 --> 193
    line [191, 192, 192]
```

2026-11-27 191 → 2026-12-26 192（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b624dd44d3e9` · [字段定义](../../DATASET.md)*
