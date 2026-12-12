# Pipelex/pipelex

⭐ 951 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/Pipelex/pipelex) · [官网](https://pipelex.com) · 组织维护

**让编码 agent 构建并运行可复用 AI 方法（.mthds）的运行时**

Pipelex 提供一种用 MTHDS（开放标准）描述的多步骤确定性 AI 过程：每步显式、输出带类型、可重复运行。用户在编码 agent（Claude Code/Codex/Mistral Vibe）中通过插件让 agent 生成方法，再以 CLI、托管 API、聊天机器人 MCP 连接器、生成的 webapp 或 TypeScript/Python SDK 运行。运行时可托管（无需自备 provider key）或本地自备各 provider key/本地模型。以 Python 包（uv 安装）分发，附 VS Code 扩展做语法高亮与流程图可视化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .mthds 开放标准文件声明式定义 AI 方法，支持链式组合与嵌套
- 跨 provider 模型路由、结构化输出解析与流水线编排
- 同一方法可经 CLI/托管 API/MCP/webapp/SDK 多种目标运行
- 提供 Claude Code/Codex/Vibe 插件与 .mthds 编辑器扩展

## 适用场景

- 用自然语言让编码 agent 生成发票信息抽取等 AI 流程
- 把团队的专业流程封装为方法供聊天机器人直接调用
- 在自有软件中通过 API 或类型化 SDK 调用 AI 方法
- 用本地模型（无 API key）运行 AI 流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L96: This repository is the Pipelex runtime: the Python package that reads a `.mthds` file and runs it. Install it and r
> L186: From here, Pipelex handles model routing across providers, structured output parsing, and pipeline orchestration.

## 星数曲线

```mermaid
xychart-beta
    title "Pipelex/pipelex 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12"]
    y-axis "stars" 949 --> 953
    line [950, 951, 952, 951, 950, 951, 950, 951, 951]
```

2026-11-13 950 → 2026-12-12 951（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `deec7feadca0` · [字段定义](../../DATASET.md)*
