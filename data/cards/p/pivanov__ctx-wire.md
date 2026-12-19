# pivanov/ctx-wire

⭐ 96 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pivanov/ctx-wire) · [官网](https://www.ctx-wire.dev/) · 组织维护

**为 AI coding agent 压缩命令输出的 CLI 过滤器工具**

ctx-wire 作为 agent 与 shell 之间的中间层运行：用声明式 TOML 过滤器压缩命令输出、清除密钥后返回精简结果，完整日志保留在本地磁盘供失败时恢复。通过 `ctx-wire init <agent>` 接入 agent 的 hook 或 PATH shim，支持 Claude Code、Cursor、Codex、Copilot、Cline 等多种编码 agent，还可压缩本地 Chrome DevTools/Playwright MCP 服务器的浏览器快照。提供 `gain` 命令统计节省的字节数与 token，过滤器可社区共享并从命令转录生成。以安装脚本分发，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 TOML 过滤器压缩命令输出并清除密钥，完整日志留盘可恢复
- 一条 init 命令接入 Claude Code/Cursor/Codex 等 agent 的 hook 或 PATH shim
- 识别本地 Chrome DevTools 与 Playwright MCP 服务器并压缩浏览器快照
- gain 命令统计净节省字节、近似 token 与各 agent 趋势

## 适用场景

- 减少 AI 编码 agent 执行 build/test/lint 时的 token 消耗
- 在命令输出进入 agent 上下文前清除密钥
- 为团队编写并发布自定义的命令输出过滤器

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L7: noise you pay tokens for. ctx-wire sits between the agent and the shell: it
> L34: - **Works with your stack.** Claude Code, Cursor, Codex, Gemini, GitHub Copilot,

## 星数曲线

```mermaid
xychart-beta
    title "pivanov/ctx-wire 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-18", "2026-12-19"]
    y-axis "stars" 92 --> 97
    line [94, 93, 94, 95, 96, 96]
```

2026-11-20 94 → 2026-12-19 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `29fd79c4a8f9` · [字段定义](../../DATASET.md)*
