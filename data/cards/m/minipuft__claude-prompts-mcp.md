# minipuft/claude-prompts-mcp

⭐ 192 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/minipuft/claude-prompts-mcp) · [官网](https://github.com/minipuft/claude-prompts-mcp/tree/main/docs) · 个人维护

**给 AI 编程客户端提供可复用提示词与工作流链的 MCP 服务器**

以 MCP 服务器形式为 AI 编程客户端（Claude Code、Cursor、Gemini CLI 等 8 种）提供四类原语：版本化 YAML 提示词模板、自我评估/命令验证门、推理框架叠加、输出风格，支持用 `>>`、`-->`、`::` 等算子组合多步链并在步骤间传递上下文、向子代理移交步骤。内置 53 个提示词分 9 类，经 resource_manager 由 AI 创建与回滚；可编译导出为各客户端原生 skill。部分客户端 hooks 全量支持，其余仅 MCP 工具调用。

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

- 四类原语（模板/门/框架/风格）以 YAML 编写，支持热重载、版本化与回滚
- 算子语法组合多步链，支持上下文传递与向客户端原生子代理移交
- :: verify 运行 shell 命令读取退出码，测试失败自动循环重试
- skills:export 将同一 YAML 源编译为 Claude Code/Cursor/Codex/OpenCode 原生 skill，并提供漂移检测

## 适用场景

- 把团队里重复使用的提示词沉淀为版本化模板并共享
- 在 AI 编程客户端里编排实现→扫描→验证的多步工作流
- 让 AI 迭代执行直到 npm test 通过的自动修复循环

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Your client executes with its own tools, agents, and context.
> L8: Claude Prompts adds reusable prompt resources, composable chains, validation gates, and client-native skill export.
> L150: Everything above reaches your client through three MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "minipuft/claude-prompts-mcp 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 191 --> 193
    line [192, 192]
```

2026-12-01 192 → 2026-12-30 192（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e20a286b3a9a` · [字段定义](../../DATASET.md)*
