# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/bug-ops/mcp-execution) · 组织维护

**把 MCP 服务器生成为 TypeScript SDK，减少模型上下文占用**

Rust 编写的 CLI 工具：introspect 一个 MCP 服务器，为每个工具生成一个 TypeScript 文件、一个仅含签名的 catalog.ts 和运行时桥接；模型读取签名后编写脚本调用工具，仅脚本输出进入上下文，循环、join 与大结果留在代码中执行。生成文件可直接由 Node.js/Bun/Deno 运行，无需宿主特有功能。提供 generate/skill/call/run/drift/scripts 等子命令，支持 dry-run 策略与漂移检查，并明确声明 run 不是沙箱。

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

- 从 MCP 服务器生成按工具拆分的 TypeScript 文件与类型签名 catalog
- 分级读取机制：先读 catalog.ts，按需打开单个工具文件
- run 子命令支持 --typecheck、--dry-run 策略文件、--restrict 与超时/输出上限
- skill 子命令生成 SKILL.md，可保存脚本并做工具漂移检查

## 适用场景

- 让 AI agent 以脚本方式批量调用 MCP 工具并只回传汇总结果
- 为大结果需要过滤/聚合的 MCP 调用链减少上下文占用
- 把可复用的 MCP 调用脚本随技能保存并校验工具漂移

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/mcp-execution 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-20", "2026-12-08"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-11-08 46 → 2026-12-08 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a969496bf1be` · [字段定义](../../DATASET.md)*
