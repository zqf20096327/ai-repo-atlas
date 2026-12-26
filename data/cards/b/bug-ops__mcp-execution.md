# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/bug-ops/mcp-execution) · 个人维护

**把 MCP 服务器生成为 TypeScript SDK 的 CLI，降低模型上下文占用**

Rust 编写的 CLI 与库：内省 MCP 服务器并生成每个工具的 TypeScript 文件、类型签名目录 catalog.ts 与运行时桥接，模型读取签名后编写脚本调用工具，仅脚本输出进入上下文。提供 generate/skill/call/run/stats 等子命令，支持 dry-run、policy 文件、输出预算与类型检查；脚本以当前用户权限运行，明确声明非沙箱。分发形式包括 crates.io 安装、GitHub 预编译二进制与源码构建，并以多个 crate 作为库供集成。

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

- generate 内省 MCP 服务器并生成带类型的 TypeScript 工具文件与 catalog.ts
- run 支持脚本执行，含 --dry-run、--policy、--restrict 与输出/超时预算
- skill 子命令生成 SKILL.md，可静态嵌入或在加载时动态获取 catalog
- stats 与场景 harness 输出各级文本的字节量与 token 估计

## 适用场景

- 为 MCP 工具生成类型化 SDK 供 AI agent 编写脚本调用
- 多次工具调用、跨工具 join 或大结果过滤场景下减少上下文占用
- 为 Claude 类 host 生成工具技能目录

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`
> L171: > Generated files are TypeScript that Node.js runs directly. This needs Node.js 24.7.0 or newer (the end-of-life 2

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/mcp-execution 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-27 48 → 2026-12-26 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8950fb69f161` · [字段定义](../../DATASET.md)*
