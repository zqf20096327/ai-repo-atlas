# Sowiedu/Edict

⭐ 16 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Sowiedu/Edict) · 个人维护

**供 AI agent 直接生成并执行的 JSON AST 编程语言**

Edict 是一门以 JSON AST 为规范程序格式的静态类型编程语言，省去文本解析环节，让 agent 通过 MCP 工具调用直接产出 AST。编译管线包含结构校验、名称解析、类型检查、效果追踪（pure/reads/writes/io/fails），并用 Z3 在编译期验证前后置契约，失败时返回具体反例供 agent 自修复。验证后的程序编译为 WASM，可在 Node.js、浏览器、Cloudflare Workers 或独立 WASI 二进制中沙箱运行。运行需 Node.js 或 Docker，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 经 MCP 工具调用直接产出 JSON AST，无解析器
- 效果追踪 + Z3 编译期契约验证，错误带结构化上下文支持自修复
- 编译为 WASM 沙箱执行，宿主能力经 EdictHostAdapter 显式授予
- 提供 browser/quickjs 版本与 24 个 MCP 工具

## 适用场景

- 让 LLM agent 通过 MCP 直接编写并执行经过验证的程序
- 在沙箱中运行不可信的 agent 生成代码
- 为 agent 代码生成流程引入编译期契约与效果检查

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8: **A programming language designed for AI agents.** No parser. No syntax. Agents produce AST directly as JSON.
> L27: - **MCP interface** — All tools exposed via Model Context Protocol for direct agent integration.
> L45: The fastest way to use Edict is through the **MCP server** — it exposes the entire compiler pipeline as tool calls:

## 星数曲线

```mermaid
xychart-beta
    title "Sowiedu/Edict 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-25", "2026-12-31"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-02 14 → 2026-12-31 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ab3b7d4f6ebd` · [字段定义](../../DATASET.md)*
