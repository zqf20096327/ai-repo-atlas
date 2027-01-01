# minipuft/claude-prompts-mcp

⭐ 192 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/minipuft/claude-prompts-mcp) · [官网](https://github.com/minipuft/claude-prompts-mcp/tree/main/docs) · 个人维护

**给 AI 编码客户端添加可复用提示模板与工作流链的 MCP 服务器**

一个 MCP 服务器，提供四个原语：版本化 YAML 提示模板、质量门（自评或 shell 命令验证）、推理框架、输出风格，用 >>、::、^、# 等算子组合成多步工作流链，支持步骤间上下文传递与子代理交接。内置 53 个提示、9 个分类，资源可经 resource_manager 由 AI 创建、版本化与回滚，热重载。以 Claude Code 插件、npm 安装器或 MCP 配置接入 8 个客户端；hooks 覆盖程度随客户端不同（2 完整、1 实验、1 部分、4 仅 MCP 工具）。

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

- 四种原语（模板/门/框架/风格）以算子语法组合成多步工作流链
- verify: 门执行 shell 命令并读取退出码做验证循环，支持重试预设
- skills:export 将 YAML 源导出为 Claude Code/Cursor/Codex/OpenCode 原生技能包
- resource_manager 支持资源的创建、版本化、回滚与热重载

## 适用场景

- 把重复编写的提示沉淀为版本化模板供团队共享
- 组合审查、安全扫描、实现等多步工作流并用测试做质量门
- 将工作流导出为客户端原生技能在对话中直接调用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The portable workflow layer beside your AI coding harness.**
> L8: Claude Prompts adds reusable prompt resources, composable chains, validation gates, and client-native skill export.
> L150: Everything above reaches your client through three MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "minipuft/claude-prompts-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 191 --> 193
    line [192, 192]
```

2026-12-03 192 → 2027-01-01 192（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c2205eb2601e` · [字段定义](../../DATASET.md)*
