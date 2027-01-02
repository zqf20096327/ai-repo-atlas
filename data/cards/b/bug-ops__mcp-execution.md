# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/bug-ops/mcp-execution) · 组织维护

**为 AI agent 把 MCP 服务器生成 TypeScript SDK 的 CLI 工具**

Rust 编写的 CLI/库：内省 MCP 服务器定义，生成每个工具一个的 TypeScript 文件、类型签名目录 catalog.ts 与运行时桥。模型读取签名后编写脚本调用工具，循环、联接与大结果留在代码中执行，仅脚本输出进入模型上下文，以降低上下文占用。支持从 crates.io 安装或预编译二进制，提供 stats 命令估算各级文本的 token 规模、配置多作用域服务器发现、调用审批与摘要校验、SKILL.md 生成。生成文件需 Node.js 24.7.0+（或 Bun/Deno）运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内省 MCP 服务器并生成按工具拆分的 TypeScript SDK 与 catalog.ts
- 渐进加载：模型先读紧凑签名，按需打开完整工具文件
- stats 命令与场景基准输出各级文本的 token 估算
- 服务器定义摘要校验与 .mcp.json 项目级审批机制

## 适用场景

- 让 Claude Code 中的 agent 以脚本方式批量调用 MCP 工具而少占上下文
- 为多个 MCP 服务器生成统一类型的 SDK 供模型编程
- 审计生成工具与服务器定义是否发生变更

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/mcp-execution 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-03 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `990dd7f5d033` · [字段定义](../../DATASET.md)*
