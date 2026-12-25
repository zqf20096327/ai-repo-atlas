# flyingrobots/graft

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/flyingrobots/graft) · [官网](https://www.npmjs.com/package/@flyingrobots/graft) · 个人维护

**为编码 agent 管控上下文的读取策略服务器，返回最小结构视图**

位于 agent 与代码仓库之间的上下文管控层：对大文件返回 Tree-Sitter AST 大纲与跳转表而非完整源码，对密钥、二进制、lockfile、构建产物直接拒绝读取，每次响应附带计量回执。提供 MCP 服务器、CLI/git 子命令、TypeScript 库三种接入方式，并索引符号级历史（blame/churn/死代码/重构难度/PR 结构化审查），支持跨仓库常驻 daemon 与会话状态保存恢复。支持 TS/JS/Python/Rust/Go 等语言的语法解析。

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

- 受控读取：大文件返回 AST 大纲，密钥/二进制/构建产物硬拒绝，附字节计量回执
- MCP 服务器、CLI（git graft 子命令）、进程内 TypeScript 库三种接入面
- 符号级结构历史：blame、churn、死符号检测、重构难度、PR 结构化审查
- 多仓库 Unix-socket daemon 与会话因果活动追踪（tripwires、handoff）

## 适用场景

- 控制 coding agent 的上下文消耗，避免整文件与 lockfile 进入窗口
- 在 agent 读取链路上拦截 .env/.pem 等敏感文件
- 对 PR 做零噪声的结构化审查与破坏性变更检测
- 编辑器或浏览器中内嵌脏缓冲区的结构化投影

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **A context governor for coding agents.** Graft enforces read policy so agents consume the smallest structurally cor
> L16: 4. **Three Native Surfaces** — Use Graft as an **MCP server** (repo-local or shared multi-repo daemon), a **CLI / `

## 星数曲线

```mermaid
xychart-beta
    title "flyingrobots/graft 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-19 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5d081b04a54d` · [字段定义](../../DATASET.md)*
