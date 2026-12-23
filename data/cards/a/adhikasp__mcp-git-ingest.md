# adhikasp/mcp-git-ingest

⭐ 315 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/adhikasp/mcp-git-ingest) · 个人维护

**读取 GitHub 仓库结构与关键文件的 MCP 服务器**

实现 Model Context Protocol 的服务器，提供读取 GitHub 仓库目录结构与重要文件的工具（git_directory_structure、git_read_important_files），供 MCP 客户端在对话中调用以分析代码库。内置安全机制：路径需为 https/ssh/scp 形式的仓库 URL、拒绝绝对路径与 .. 段、解析符号链接并限制在克隆目录内、.git/ 禁止访问、单文件上限 512 KiB，并可通过 MCP_GIT_INGEST_ALLOWED_HOSTS 限制主机。0.1.1/0.1.2 修复了相关安全问题。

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

- 提供仓库目录结构与重要文件读取两个 MCP 工具
- 路径安全控制：符号链接解析、.. 段拒绝、.git/ 禁止访问
- 单文件 512 KiB 上限，可用环境变量覆盖
- 支持通过 MCP_GIT_INGEST_ALLOWED_HOSTS 限制可访问主机

## 适用场景

- 让支持 MCP 的客户端读取并分析 GitHub 仓库代码
- 在对话中获取仓库目录结构以理解项目组织
- 结合 llm 等工具询问某仓库的技术实现细节

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that helps read GitHub repository structure and important files.
> L7: ## Configuration

## 星数曲线

```mermaid
xychart-beta
    title "adhikasp/mcp-git-ingest 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 314 --> 317
    line [316, 315, 315]
```

2026-11-24 316 → 2026-12-23 315（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ca54bbf693a5` · [字段定义](../../DATASET.md)*
