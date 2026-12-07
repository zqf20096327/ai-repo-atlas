# j0hanz/filesystem-mcp

⭐ 37 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/j0hanz/filesystem-mcp) · [官网](https://github.com/j0hanz/filesystem-mcp#readme) · 个人维护

**让 AI 助手安全读写本地文件的 MCP 服务器**

一个 Model Context Protocol 服务器，本机运行后向 Claude、VS Code、Cursor 等 MCP 客户端提供 14 个文件工具：目录树列出、按名/内容搜索（RE2 正则）、整读或按行读取、diff 比较、edit/patch/replace_text 编辑、移动、删除与 undo。默认只开放用户指定的文件夹，屏蔽 .env 与密钥文件，删除非空目录等高风险操作需客户端确认，支持 --read-only 与按目录只读；通过 npx、npm 全局安装或 Docker 运行，传输支持 stdio 与 HTTP。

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

- 14 个文件工具：搜索、读取、编辑、patch、diff、move、delete、undo
- 默认屏蔽 .env/密钥文件，高风险操作先询问，undo 可撤销最近更改
- 支持 --read-only、--read-only-root 与 --deny 模式配置权限
- stdio 与 Streamable HTTP 两种传输，macOS/Linux/Windows 可用

## 适用场景

- 让 Claude Desktop 或 Cursor 在指定项目文件夹内搜索和修改代码
- AI 批量重命名/替换后先看 diff 再确认写入
- 只读模式下让 AI 分析日志与代码而不改动文件
- 用 Docker 挂载只读目录，双重阻止写入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L56: Filesystem MCP is an MCP server: a small program that runs on your computer
> L90: - It works with any MCP client, over stdio or HTTP, on macOS, Linux, and
> L92:  extension, or build your own client on it.

## 星数曲线

```mermaid
xychart-beta
    title "j0hanz/filesystem-mcp 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-07"]
    y-axis "stars" 25 --> 38
    line [26, 32, 34, 35, 36, 37, 37]
```

2026-11-07 26 → 2026-12-07 37（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `48fc7d1fd634` · [字段定义](../../DATASET.md)*
