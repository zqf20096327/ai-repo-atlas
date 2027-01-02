# j0hanz/filesystem-mcp

⭐ 36 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/j0hanz/filesystem-mcp) · [官网](https://github.com/j0hanz/filesystem-mcp#readme) · 个人维护

**MCP 文件系统服务器：让 AI 助手安全读写本地文件**

一个运行在本地的 Model Context Protocol 服务器，向 AI 应用提供 14 个文件操作工具，覆盖列目录、按 glob 找文件、RE2 正则文本搜索、读取（含 head/tail/行区间）、精确替换、统一 diff 补丁、跨文件批量替换、移动/删除，以及 30 分钟窗口内的 undo 回退。安全机制包括：只允许用户指定文件夹、默认屏蔽 .env 与密钥、删除非空目录与覆盖写前需客户端确认、--read-only 与 --read-only-root 模式。需 Node.js 24+，经 npx、npm 全局安装、Docker 或 Claude Desktop 扩展安装，支持 stdio 与 Streamable HTTP。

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

- 14 个文件工具：搜索（RE2）、读取、编辑、patch、diff、replace_text、undo 回退
- 默认屏蔽 .env/密钥文件，删除与覆盖前向客户端请求确认
- --read-only / --read-only-root 模式与 :ro 挂载双层写保护
- 尊重 .gitignore，跳过 node_modules 等目录，读取前提供 token 估算

## 适用场景

- 让 Claude Desktop、Cursor、VS Code 等 AI 客户端安全操作项目文件
- 让模型跨多文件重命名并先预览 diff 再写入
- 让模型在大日志文件中定位错误而不读入全文
- 只读场景下给 AI 提供不可写 的文件访问

## 场景标签

 · 领域:开发者工具/AI 工具接入

## 证据(README 行号)

> L58: Filesystem MCP is an MCP server: a small program that runs on your computer
> L59: and gives the AI 14 tools for working with files. You choose which folders it
> L92: - It works with any MCP client, over stdio or HTTP, on macOS, Linux, and

## 星数曲线

```mermaid
xychart-beta
    title "j0hanz/filesystem-mcp 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 35 --> 38
    line [37, 36, 36]
```

2026-12-04 37 → 2027-01-02 36（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b4714a13f063` · [字段定义](../../DATASET.md)*
