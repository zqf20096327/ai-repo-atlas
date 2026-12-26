# zz327455573/antigravity-gemini-mcp

⭐ 18 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/zz327455573/antigravity-gemini-mcp) · 个人维护 · 中文 README

**让 Gemini 手机应用远程驱动本地 Antigravity IDE 的 MCP 网关**

本地 FastAPI 网关将 Google Antigravity IDE 暴露为标准远程 MCP 服务器（/mcp），以 Gemini 应用作为前端界面，通过 OAuth 2.1 + PKCE 认证接入。提供 11 个 MCP 工具（任务分发、会话管理、文件读取与搜索等），针对移动网络做了 25 秒回执上限与 180 秒指纹去重防止超时与重复会话，并自带 Cloudflare Tunnel 僵尸进程检测与 20 边缘 IP 自动故障转移看门狗。仅支持 Windows 10/11，需 Python 3.9+ 与公网 HTTPS 隧道；也可被 Claude、Cursor 等兼容 MCP 客户端连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 MCP 工具：任务分发、状态轮询、停止任务、文件读取与搜索
- 25 秒硬上限回执 + 180 秒指纹去重自动续接，防移动端超时与重复会话
- OAuth 2.1（PKCE、RFC 7591 动态客户端注册），无共享密钥
- HTTP/2 强制协议 + /ready 僵尸检测 + 20 边缘 IP 自动故障转移看门狗

## 适用场景

- 在手机 Gemini 应用里下发任务并查看本地 IDE 的编码结果
- 把网页搜索/推理与本地代码修改合并在同一对话中完成
- 远程读取、搜索主机上的文件与项目代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: This project flips the pattern: it **exposes your local Google Antigravity IDE as a standard remote MCP server** an
> L66: - **antigravity-gemini-mcp** (this repo) — zero-install remote MCP endpoint (`/mcp`) for Gemini Mobile/Web or any O
> L107: |**Always-on Windows 10/11 PC**|A home desktop, mini PC, laptop, or Windows cloud PC. **Disable auto-sleep / lid-c

## 星数曲线

```mermaid
xychart-beta
    title "zz327455573/antigravity-gemini-mcp 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 4 --> 19
    line [5, 7, 10, 11, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-03 5 → 2026-12-26 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ad2a45e05840` · [字段定义](../../DATASET.md)*
