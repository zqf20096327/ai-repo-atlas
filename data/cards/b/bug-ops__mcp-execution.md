# bug-ops/mcp-execution

⭐ 48 · Rust · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/bug-ops/mcp-execution) · 组织维护

**把 MCP 服务器编译成 TypeScript SDK，降低 agent 上下文消耗**

Rust 编写的 CLI 与库集合：内省 MCP 服务器后为每个工具生成一个 TypeScript 文件、一份类型签名目录 catalog.ts 和运行时桥接，模型只需读取签名并编写脚本，循环、联接与大结果留在代码中执行，仅脚本输出进入模型上下文。提供 generate/call/run/skill/stats/drift/scripts 等子命令，支持 dry-run 策略、输出截断、超时与漂移检查。生成文件需 Node.js 22.18+（或 Bun/Deno）运行；从源码构建需 Rust 1.100+。README 声明 run 非沙箱，脚本以用户权限执行。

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

- generate 内省 MCP 服务器并生成逐工具 TypeScript 文件与类型签名目录
- 渐进式加载：先读 catalog.ts 签名，按需打开完整工具文件
- run 脚本执行带输出预算、超时、退出码约定与 --dry-run/--restrict 选项
- skill 子命令生成 SKILL.md，可保存命名脚本并用 drift 检测工具列表变化

## 适用场景

- agent 需要对 MCP 工具做多次调用、分页或跨工具联接时改用脚本
- 为大型 MCP 服务器生成按需读取的类型目录以控制上下文
- 把验证过的脚本保存为技能内的命名 recipe 并检查工具漂移

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L10: Turn any MCP server into a typed TypeScript SDK that a model programs against. Loops, joins and large results stay 
> L22: `mcp-execution-cli generate` introspects a server and writes one TypeScript file per tool, a type-only `catalog.ts`
> L35: ### Relation to a Host's Code Execution Mode

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/mcp-execution 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-13", "2026-11-20", "2026-12-02"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-10-30 46 → 2026-12-02 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `a70c5f6ff57c` · [字段定义](../../DATASET.md)*
