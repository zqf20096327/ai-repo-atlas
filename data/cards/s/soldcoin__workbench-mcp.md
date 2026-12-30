# soldcoin/workbench-mcp

⭐ 3 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/soldcoin/workbench-mcp) · 个人维护

**多工作区 MCP 服务器：让 AI 客户端经安全边界操作 Git/GitHub/Shell**

部署在单个 Cloudflare Worker 上的多工作区 MCP 服务器：每个连接器 URL 绑定一个仓库工作区，通过单操作者 OAuth 2.1 鉴权，在工作机上运行组合的 Git、GitHub 与 Shell 工具，执行后端可选 InstaBox 机器或自托管本地 runner。工作区定义、执行后端与主机名均经 Worker 环境密钥配置。runner 强制路径禁锢、最小化子进程环境与令牌轮换，但 README 明确其不提供 OS 级隔离，需以专用 VM/容器/非 root 账户作为硬边界。支持 Linux/macOS。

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

- 单 Worker 托管多工作区，每个连接器 URL 绑定一个仓库工作区
- OAuth 2.1 单操作者鉴权与短时效 GitHub App 安装令牌
- 双执行后端：InstaBox 机器或自托管本地 runner（127.0.0.1 回环 + Bearer 令牌）
- runner 提供路径禁锢、最小化环境变量白名单与进程组清理

## 适用场景

- 让 Gemini 等 MCP 客户端安全地操作指定 GitHub 仓库工作区
- 为个人或团队多个项目分别配置隔离的 AI 连接器
- 在不暴露个人主机凭据的前提下远程执行 Git 与 Shell 任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: `workbench-mcp` is a multi-workspace MCP server running on a single Cloudflare Worker. Each connector URL pins one r
> L174: - **Multiple workspaces in Gemini web app**: configure custom subdomains and add one connector per workspace using

## 星数曲线

```mermaid
xychart-beta
    title "soldcoin/workbench-mcp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5114ad288789` · [字段定义](../../DATASET.md)*
