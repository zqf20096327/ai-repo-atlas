# kylenguyen-cs30/repotrim

⭐ 3 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kylenguyen-cs30/repotrim) · [官网](https://github.com/kylenguyen-cs30/repotrim) · 个人维护

**给编码 agent 提供 token 预算内仓库上下文与破坏性变更检查的 CLI**

Rust 编写的命令行工具与库：将仓库裁剪为确定性的 Markdown/JSON 上下文包，保留焦点文件全文、把依赖裁剪为签名/类型/文档字符串，并强制 token 硬预算（默认 25,000）。提供 --impact 模式基于 AST 比对工作区变更，报告移除的公共 API、签名变更、环境变量删除、破坏性 SQL 及受影响的调用点与测试；可选 deep 模式调用本地工具链（tsc/pyright/go build/cargo check 等）确认风险。支持 --mcp 作为 stdio 工具服务器供 MCP 客户端使用。完全离线、仅读取本地文件系统。通过 Homebrew tap、crates.io 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 token 硬预算的仓库上下文打包（默认 25,000）
- AST 级 impact 检查：公共 API diff、env var、破坏性 SQL、受影响测试/调用点
- 可选 deep 模式调用本地工具链（tsc/pyright/go build/cargo check 等）产出 confirmed 证据
- --mcp 启动 stdio MCP 工具服务器，暴露 trim/impact 两个工具

## 适用场景

- 给编码 agent 组装不超 token 预算的仓库上下文
- AI 改码后在 CI 中以 --fail-on 拦截破坏性变更
- 作为 MCP 工具服务器接入 OpenCode 等客户端

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: Coding agents are only as good as the context they get. Feed them a whole repository and
> L36: - **MCP ready** — run `repotrim --mcp` as a stdio tool server for OpenCode and other MCP clients.

## 星数曲线

```mermaid
xychart-beta
    title "kylenguyen-cs30/repotrim 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9234f3cfe79c` · [字段定义](../../DATASET.md)*
