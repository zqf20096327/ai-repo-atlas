# l0vest0rm/mcp-server

⭐ 4 · C · MIT · 推送 2026-12-29 · [GitHub](https://github.com/l0vest0rm/mcp-server) · [官网](https://ping4u.cc/lab) · 组织维护 · 中文 README

**让 Gemini/ChatGPT 网页版和手机 App 安全操作 Mac 的 MCP 网关**

纯 C23 编写的 macOS 单进程 MCP 网关（mcpd，约 7,709 行），通过 OAuth 2.1 + PKCE 向 Gemini/ChatGPT 网页版与手机 App 暴露本机文件、Git、搜索、脚本执行等 14 个内置工具，并提供 compact 模式：默认仅暴露 search_tools/call_tool 两个入口按需加载工具定义，减少工具清单占用的上下文。安全机制包括目录白名单锁死、SHA-256 CAS 乐观锁写入、可执行文件白名单。需自行编译，仅支持 Apple Silicon macOS，外部访问需 Tailscale Funnel 或反向代理暴露 HTTPS。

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

- compact 工具发现：默认仅暴露 2 个元工具，按需加载工具定义
- OAuth 2.1 + PKCE 外部平面与 127.0.0.1 静态 Bearer Token 本机平面双平面隔离
- 文件操作锁定白名单目录，写入带 expected_sha256 乐观锁，进程执行走白名单
- 附带 Chrome 扩展支持提示词模板与定时自动发任务（ChatGPT/Gemini/豆包）

## 适用场景

- 用已订阅的 Gemini/ChatGPT 网页额度直接读写本机代码库和笔记
- 手机上让网页版 AI 定时执行每日简报等固定任务
- 给网页版 AI 挂大量 MCP 工具时不撑爆上下文

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **让你已经付费的 Gemini 网页端和手机 App（同时支持 ChatGPT / Codex）直接安全操作你的 Mac，把闲置的 Gemini 网页订阅额度真正用起来。**
> L62: - **Gemini（网页版 / 手机 App / Gemini CLI）**：在客户端的 MCP / Connector 设置中填入 `https://<你的域名>/mcp` 并完成跳转授权（粘贴授权码）；`mcpd` 会自动识
> L103: - **双平面隔离与 OAuth 2.1**：外部平面（`:8790`）完整实现 OAuth 2.1 Protected Resource / Authorization Server 发现文档、`/oauth/register

## 星数曲线

```mermaid
xychart-beta
    title "l0vest0rm/mcp-server 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `144e4aa42311` · [字段定义](../../DATASET.md)*
