# eclipse-langium/langium-ai

⭐ 33 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/eclipse-langium/langium-ai) · 组织维护

**帮助开发者围绕 Langium DSL 构建与评估 LLM 工具链的套件**

Eclipse Langium 旗下的一套 npm 包，包含核心库 langium-ai-tools（评估器、按 AST 节点切分器、语法规则分析器、vitest 风格评估测试 API）、CLI 工具 lai（init/gen/evaluate/analyze 等命令，驱动描述符生成→系统提示词生成→评估→分析的迭代流程），以及面向 Claude Code、Codex 等编码代理的 markdown 技能文档集，还可生成将 DSL 解析器/校验器暴露为 MCP 工具的服务器。面向使用 Langium 定义 DSL 的开发者，MIT 许可。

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

- 核心库提供 LLM 生成 DSL 代码的评估器与结构化诊断评分
- CLI 支持描述符、系统提示词、评估套件的生成与多 runner 对比矩阵
- 附带可安装到 Claude Code/Codex/Gemini CLI 等代理的技能文档
- 可生成 MCP 服务器，将 DSL 解析器与校验器暴露为 MCP 工具

## 适用场景

- 为自定义 DSL 生成并评估系统提示词
- 按 AST 结构切分 DSL 文档以供向量库摄入
- 为编码代理安装理解自家 DSL 的技能文档
- 生成 MCP 服务器实现 DSL 代码的实时校验

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L14: Langium AI is a suite of tools that make it easier to integrate AI applications with Langium DSLs. It provides a co
> L33: **langium-ai-tools** is the core library. It provides provider-agnostic building blocks that leverage your existing

## 星数曲线

```mermaid
xychart-beta
    title "eclipse-langium/langium-ai 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-20 31 → 2026-12-19 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f47e5577f38e` · [字段定义](../../DATASET.md)*
