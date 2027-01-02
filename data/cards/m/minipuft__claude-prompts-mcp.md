# minipuft/claude-prompts-mcp

⭐ 192 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/minipuft/claude-prompts-mcp) · [官网](https://github.com/minipuft/claude-prompts-mcp/tree/main/docs) · 组织维护

**面向 AI 编码客户端的可复用提示词与工作流 MCP 服务器**

以 MCP 服务器形式为 AI 编码客户端补充可移植的工作流层：提供版本化 YAML 提示词模板（热重载、回滚）、多步链式工作流（>>、-->、:: 等操作符语法）、质量门（自评与 shell 命令验证）以及推理框架与样式原语。内置 53 个提示词、9 个分类，通过 prompt_engine/resource_manager/system_control 三个 MCP 工具暴露；可将模板导出为 Claude Code、Cursor、Codex、OpenCode 的原生 skill。以 npm 分发，MIT 许可。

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

- 四种原语：提示词模板 >>、门 ::、推理框架 ^、样式 #
- 多步链语法支持步骤间上下文传递与子代理移交（==>）
- verify: 用 shell 命令退出码做真值验证，支持循环重试预设
- skills:export 将 YAML 模板编译为各客户端原生 skill 包

## 适用场景

- 把反复使用的提示词沉淀为可版本管理的团队模板库
- 为代码审查等任务组装带验证门的多步工作流
- 一次编写提示词，导出到多个 AI 编码客户端作为原生 skill

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The portable workflow layer beside your AI coding harness.**
> L8: Claude Prompts adds reusable prompt resources, composable chains, validation gates, and client-native skill export.
> L150: Everything above reaches your client through three MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "minipuft/claude-prompts-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 191 --> 193
    line [192, 192]
```

2026-12-04 192 → 2027-01-02 192（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0f66eadcc2a5` · [字段定义](../../DATASET.md)*
