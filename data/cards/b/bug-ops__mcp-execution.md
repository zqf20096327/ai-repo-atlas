# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/bug-ops/mcp-execution) · 组织维护

**给 AI agent 用的 MCP 服务器到 TypeScript SDK 生成器**

Rust 编写的 CLI：内省 MCP 服务器后生成每个工具一份的 TypeScript 文件、仅含签名的 catalog.ts 和运行时桥接，模型读签名后写脚本调用工具，只将脚本输出带回上下文，以减少中间结果占用的 token。支持逐工具直接调用、脚本批量执行（带超时、输出上限、退出码、dry-run 与 restrict 限制），可生成 SKILL.md。生成文件需 Node.js 24.7+、Bun 或 Deno 运行；从源码构建需 Rust 1.100+。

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

- 内省 MCP 服务器生成带类型的 TypeScript SDK 与类型签名 catalog
- 脚本模式让循环、join 与大结果留在代码中，仅输出进入模型上下文
- 提供 stats 命令估算各级别上下文字节与 token 占用
- 脚本执行带超时、输出截断、dry-run 策略与 restrict 文件/网络限制

## 适用场景

- 为 Claude 等宿主生成 MCP 工具的 TypeScript SDK
- 一次脚本完成列表遍历、分页或多工具 join，减少模型往返
- dry-run 与策略文件控制脚本对写操作的执行

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`
> L37: Some hosts offer their own code execution mode for MCP tools. This project does not replace it: it produces the typ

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c6f5b5b97adc` · [字段定义](../../DATASET.md)*
