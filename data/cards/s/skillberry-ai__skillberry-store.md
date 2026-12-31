# skillberry-ai/skillberry-store

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/skillberry-ai/skillberry-store) · [官网](https://skillberry-ai.github.io/skillberry-store/) · 组织维护

**Agent 技能仓库控制面：管理、搜索、执行并分发 skills/tools**

面向 agentic workflow 的技能仓库服务（SBS）：集中管理 skills、tools 与 snippets，提供语义与传统搜索、生命周期管理、命名空间分类，以及基于 Docker 沙箱的工具执行。分发通道包括 MCP frontend（虚拟 MCP 服务器）、WebDAV/NFS 可挂载文件系统、OpenAPI/Python SDK/CLI，以及通过 `npx skills add` 将技能安装进 Claude Code、Cursor、Codex 等约 70 个 agent。自带 React Web UI 与可观测性指标。运行需 Docker 或 Podman。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟 MCP 服务器：将任意技能子集暴露为独立 MCP 端点
- 技能经 `/.well-known/agent-skills` 约定一键安装进约 70 个 agent（npx skills add）
- 技能以 WebDAV/NFSv3 可挂载文件系统形式暴露（vNFS）
- 工具执行使用 Docker 沙箱，并提供指标与追踪

## 适用场景

- 为团队集中管理与分发 agent 技能和工具
- 把多个后端 MCP 服务器的工具聚合路由给 agent
- 以挂载网络盘的方式让任意工具读取技能文件
- 通过 MCP 客户端调用仓库控制 API 进行搜索与增删

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: This service implements a smart skills repository for agentic workflows. Manage, execute, and organize your skills,
> L49: - **MCP frontend**: Expose virtual MCP servers for any subset of the tools or all of them.
> L53: - **Agentic Framework Integration**: Connect to different agentic frameworks via the MCP frontend.

## 星数曲线

```mermaid
xychart-beta
    title "skillberry-ai/skillberry-store 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ebc6beed4c94` · [字段定义](../../DATASET.md)*
