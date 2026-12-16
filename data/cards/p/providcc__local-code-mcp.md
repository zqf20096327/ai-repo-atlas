# providcc/local-code-mcp

⭐ 5 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/providcc/local-code-mcp) · [官网](https://www.npmjs.com/package/local-code-mcp) · 个人维护

**为 Gemini App 等本地编码代理提供全盘文件与 shell 访问的 MCP 服务器**

以 stdio 传输的 Node.js 单进程 MCP 服务器，将 Gemini App Task mode 等沙箱化的桌面代理接入本机完整环境：任意路径读写、真实 $HOME、登录 shell 环境注入、后台命令控制、Python 执行、网页抓取与语言服务器导航。工具名与 Gemini 客户端内置工具一一对应，无账户、无 API key、无遥测。macOS 原生运行，需 Node.js ≥20。安全上属完全授权模式，任何连接的 MCP 客户端可执行用户账户权限内的任意操作。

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

- 实现与 Gemini client:* 对应的 16 个工具（文件编辑、shell、后台任务、Python、web_fetch）
- 登录 shell 环境解析与注入（PATH、nvm/conda、SSH_AUTH_SOCK 等）
- ripgrep 内容搜索与基于已装语言服务器的定义/引用/符号导航
- 多文件补丁的预校验与回滚、原子写入、BOM/编码保留

## 适用场景

- 让 Gemini Task mode 编辑已连接文件夹之外的仓库
- 由代理运行构建、测试、lint 与开发服务器并交互式输入
- 读取系统日志、点文件等沙箱外路径
- 在 MUSE 等其他 MCP 客户端中复用同一套本地工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **A de-sandboxed local coding MCP server for Gemini App Task mode, MUSE and any MCP client.**
> L19: `local-code-mcp` is a Model Context Protocol (MCP) server that
> L76: ### Other MCP clients (MUSE, Antigravity-style agents, desktop hosts, SDKs)

## 星数曲线

```mermaid
xychart-beta
    title "providcc/local-code-mcp 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 3 --> 6
    line [4, 5]
```

2026-12-12 4 → 2026-12-16 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b927f8a78c04` · [字段定义](../../DATASET.md)*
