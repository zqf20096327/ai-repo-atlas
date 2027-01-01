# startGalway/gemini-bridge

⭐ 10 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/startGalway/gemini-bridge) · 个人维护

**把已登录的 Gemini/ChatGPT 网页会话挂载为本地编码 Agent 的异步子代理**

零依赖的本地桥接与编排层：通过 Chrome/Edge 扩展复用已登录的 Gemini 与 ChatGPT 网页会话，将网页模型转化为 Codex CLI、Claude Code、Cursor 等本地编码代理的异步子代理，经 stdio MCP 提交/查询/取消任务。内置 Streamable HTTP Workspace MCP 服务器（OAuth 2.0 PKCE、动态注册）、git worktree 隔离、只读安全模式、多项目清单、审计日志与 Diff 查看、Cloudflare Tunnel 暴露。支持多模态文件上传。README 提示网页自动化非官方，限制单并发、15-30 秒随机冷却与每日 100 次请求上限。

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

- 通过 stdio MCP 将 Gemini/ChatGPT 网页会话暴露为异步子代理工具（submit/status/followup/cancel）
- 内置 OAuth 2.0（RFC 9728/8414/7591、PKCE S256）的 Workspace MCP 服务器与 Cloudflare Tunnel
- git worktree 沙箱锁定、一键只读模式与实时 MCP 工具审计日志
- 多模态本地文件上传（图片、PDF、音视频、代码）与零 npm 依赖

## 适用场景

- 让本地编码代理把任务委派给已登录网页会话中的 Gemini/ChatGPT 处理
- 通过 MCP 连接器让网页模型安全读写本地工作区文件
- 在只读模式下用网页模型做代码审查与架构探索

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: **Gemini Bridge** is a zero-dependency, **100% self-contained** local bridge and orchestration layer that turns you
> L43:   │  stdio MCP Tools:

## 星数曲线

```mermaid
xychart-beta
    title "startGalway/gemini-bridge 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 11
    line [5, 7, 9, 10, 10]
```

2026-12-18 5 → 2027-01-01 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bef1424d0ca6` · [字段定义](../../DATASET.md)*
