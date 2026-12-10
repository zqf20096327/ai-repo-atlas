# monaa-research/monaa-guard

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/monaa-research/monaa-guard) · [官网](https://monaa.tech/guard) · 个人维护

**为 Claude Code/Cursor 等 MCP agent 提供本地防火墙与 token 压缩的 CLI**

用 Pure Rust 编写的 MCP 代理/防火墙工具：把项目中的 MCP server 包在 monaa-guard proxy 之后，在工具执行前以 27µs 拦截 .env 读取、rm -rf、symlink 逃逸等行为；本地免费压缩 prompt/prefix 冗余（宣称 40%–65%），云端试用提供 17.8x KV-cache 压缩与 schema 锁定。附带 init/savings/doctor/mcp 等子命令，API key 全程本地保管（BYOK）。提供 curl 脚本、cargo install、安装包及让 IDE agent 自装的安装方式。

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

- 以 MCP 代理方式包裹现有 MCP server，本地 27µs 拦截危险工具调用
- 本地 token 压缩（宣称 40%–65%）免费无上限，云端 KV-cache 压缩为 7 天试用
- API key 全程留在本地（BYOK，0 密钥上传）
- Pure Safe Rust（forbid(unsafe_code)），预编译二进制覆盖 macOS/Linux/Windows x86_64/arm64

## 适用场景

- 让 coding agent 避免读取 node_modules 等大目录浪费 token
- 阻止 AI agent 读取 .env 或执行 rm -rf 等危险操作
- 统计并展示本地 agent 的 token/费用节省情况

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **Stop Claude Code, Cursor & Antigravity from burning $20 reading `node_modules`, leaking `.env`, or drifting mid-b
> L42: 2. Wires `.mcp.json` to proxy MCP tools through `monaa-guard`—your LLM API keys stay `100%` on your machine (`0` ke
> L49: monaa-guard mcp                                            # Run standalone MCP stdio server (5 security/compactor 

## 星数曲线

```mermaid
xychart-beta
    title "monaa-research/monaa-guard 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-30 3 → 2026-12-10 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `3665f23ca064` · [字段定义](../../DATASET.md)*
