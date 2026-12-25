# Larens94/codedna

⭐ 152 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Larens94/codedna) · [官网](https://larens94.github.io/codedna) · 个人维护

**为 AI 编程 Agent 提供代码库内嵌架构上下文的注释标准**

CodeDNA 是一套写入源码文件内部的注释协议与配套 CLI：通过 exports:/used_by:/rules: 等结构化头部，把架构上下文留在文件本身，供后续不同模型、不同工具的 Agent 会话直接读取，减少重复读文件与工具调用。提供 codedna scan/init/install 等命令、Git pre-commit 校验，以及面向 Claude Code、Codex、Cline、Cursor 等 11 种 Agent 工具的指令文件与 hooks 适配。标注可走 --no-llm 的纯结构路径，或接 LLM 生成语义规则。语言支持以 Python 最完善，其余语言用 tree-sitter 或结构解析器，作者声明实际使用较少。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源码内嵌注释协议：exports/used_by/rules/related 头部随文件传递上下文
- --no-llm 结构化路径无需模型 API key；--model 可接 DeepSeek 或本地 Ollama 模型
- 适配 11 种 Agent 工具的指令文件与 hooks（含 Git pre-commit 校验与 wiki 同步钩子）
- 提供 check/verify/manifest/impact 等 CLI 命令，verify 支持 --json 用于 CI

## 适用场景

- 多 Agent 跨会话维护同一代码库时保留架构约束
- Agent 修改高频被引用文件前查看依赖链与影响面
- 在 CI 中检查注释覆盖率与过期引用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: An in-source communication protocol where AI agents embed architectural context directly in the files they write. T
> L69: |Agent|`--tools`|Instructions|When the rules reach the agent|
> L127: |`codedna init <path>`|Annotate all files. `--no-llm` = free structural pass. `--model <m>` = add semantic `rules:

## 星数曲线

```mermaid
xychart-beta
    title "Larens94/codedna 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 150 --> 153
    line [151, 152, 152]
```

2026-11-26 151 → 2026-12-25 152（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c1f894edd8db` · [字段定义](../../DATASET.md)*
