# fzxbl/terminal-mcp

⭐ 14 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fzxbl/terminal-mcp) · 个人维护 · 中文 README

**给 LLM Agent 提供可观察、可人工接管的真实 PTY 终端的 MCP 服务器**

Go 编写的 Model Context Protocol 服务器，为 Agent 提供持久 PTY 会话（非一次性 exec），支持交互式程序、SSH 与本地模式。核心机制：每个会话带实时 web 终端 URL 供人观看；take over/release 让人接管同一会话，人工输入以 [rc=n] $ cmd 形式回传给 Agent 续跑；会话启动时注入模型不可见的 ulimit 资源护栏并在 shell 切换时重注入；sentinel 标记命令边界，输出剥离 ANSI、超长结果以 output_ref 按需探查；工具调用与原始字节流留档审计，可经 LB 横向扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人与 Agent 共享同一持久 PTY 会话，take over 后人工命令回传给 Agent 保持上下文
- 会话级 ulimit 资源护栏，跨 ssh/su/docker exec 自动重注入
- sentinel 命令边界检测与 ANSI 剥离的 LLM 友好输出，超长结果 output_ref 按需读取
- 全量审计日志与会话回放，session-level routing 支持 LB 后多节点部署

## 适用场景

- 让 AI 编码助手的 Agent 在真实终端里 ssh 排查远程服务问题
- 人实时观看 Agent 终端操作并在其跑偏时立即接管修复
- 为自主 Agent 设置统一的 ulimit 安全上限
- 在既有 MCP 服务器上以库形式挂载终端工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: `terminal-mcp` is a Model Context Protocol server that gives an LLM agent a **real PTY terminal** (not a one-shot `
> L17: Built in Go, single binary, official MCP SDK, Streamable HTTP. Drop it into Cursor, Claude, Comate, or any MCP clie

## 星数曲线

```mermaid
xychart-beta
    title "fzxbl/terminal-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f0bb893d45df` · [字段定义](../../DATASET.md)*
