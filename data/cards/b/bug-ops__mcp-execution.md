# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/bug-ops/mcp-execution) · 组织维护

**把 MCP 服务器生成为 TypeScript SDK 的 CLI，节省模型上下文**

Rust 编写的命令行与库集合：内省 MCP 服务器后按工具生成 TypeScript 文件、类型签名目录 catalog.ts 和运行时桥，模型只需读取签名并编写脚本调用工具，脚本内循环、联接与大数据留在代码中，仅输出进入模型上下文。提供 stats 命令估算各级文本的 token 开销，并生成 SKILL.md 供 Claude Code 加载；支持从 Claude Code 多级配置发现服务器，带定义摘要校验与项目服务器审批机制。生成文件需 Node.js 24.7.0+（或 Bun/Deno）运行。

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

- 内省 MCP 服务器生成带类型的 TypeScript 工具文件与 catalog.ts 签名目录
- stats 命令输出各级文本字节数与估算 token 数
- 生成 SKILL.md 技能文件，支持加载时刷新 catalog 并预审批命令
- 服务器定义摘要校验：定义变更时拒绝调用并要求重新生成

## 适用场景

- 为 Claude Code 接入的 MCP 服务器生成可编程调用的工具 SDK
- 用单个脚本批量调用工具、跨工具联接或过滤大结果以减少上下文占用
- 为团队仓库分发带审批与凭据校验的 MCP 服务器配置

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`
> L151: mcp-execution-cli generate --from-config github

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/mcp-execution 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-29 48 → 2026-12-28 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `306e2f4534b4` · [字段定义](../../DATASET.md)*
