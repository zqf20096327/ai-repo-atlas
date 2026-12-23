# ucsandman/declick

⭐ 27 · JavaScript · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/ucsandman/declick) · [官网](https://declick.dev) · 个人维护

**把 API/MCP/数据库编译成 CLI 供 agent 调用的工具**

declick 将 OpenAPI、Postman、HAR、GraphQL、MCP server、SQLite、CLI 二进制等十类来源一次性编译为具名动词的命令行适配器，每个动词返回统一信封与五种退出码；agent 按需加载单个动词的描述以减少上下文占用（自报对比 9 个 MCP server 实测 4.1x 压缩，附复现脚本）。declick setup 可采纳已有 MCP server、写入规则块并注册 Claude Code 钩子，且提供字节级快照的 --revert 回滚。要求 Node 24+，零运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十种引擎（openapi/postman/har/graphql/mcp/sqlite/cli/web/desktop/compose）编译为统一 CLI 输出契约
- 自报上下文压缩：258 工具的 MCP 列表 236,818 字节降至 58,309 字节（4.1x），附基准复现脚本
- compose 引擎把多步动词链编译为单一动词，单信封单退出码并逐步入审计日志
- setup 全程字节快照，--revert 精确回滚，支持卸载后独立恢复

## 适用场景

- 让编码 agent 用 shell 动词替代逐轮加载 MCP 工具 schema
- 把团队内部的 API/数据库适配器编译后通过共享目录或 git 分发
- 为已有 MCP server 补充 describe/--fields/--limit 等统一接口
- 对可变更操作用 --dry-run 预览请求再实际执行

## 场景标签

 · 领域:开发者工具/agent 基础设施

## 证据(README 行号)

> L3: A compiler for the interface your agent already has: the shell. MCP makes an agent carry every tool's schema on ever
> L5: The saving is measured, not claimed: against nine real MCP servers (258 tools), the raw tool listing an MCP client p
> L27: `declick setup` puts `~/.declick/bin` on PATH, adopts your agent's existing MCP servers as adapters, adds a rules b

## 星数曲线

```mermaid
xychart-beta
    title "ucsandman/declick 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-09", "2026-12-16", "2026-12-23"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 26, 27, 27]
```

2026-11-24 25 → 2026-12-23 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e91fc9368feb` · [字段定义](../../DATASET.md)*
