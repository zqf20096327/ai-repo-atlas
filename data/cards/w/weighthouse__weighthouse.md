# weighthouse/weighthouse

⭐ 27 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/weighthouse/weighthouse) · [官网](https://weighthouse.ai/) · 个人维护

**自托管模型库：管理自有存储上的 Hugging Face 模型**

自托管的开源模型管理平台：从 Hugging Face 下载完整仓库或选定文件到自有存储，支持固定版本、校验本地副本、追踪上游变更和在存储位置间移动模型。提供 Web 界面供用户使用，内置 MCP 服务器和 API 并支持作用域密钥，供 AI agent 执行模型发现、下载、校验和移动操作。通过 Docker Compose 单容器部署，默认 SQLite，可选 PostgreSQL；支持多用户与个人收藏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管下载：完整仓库或选定文件，含重试、重启恢复与可选 Xet
- 内置 MCP 服务器与 API，为 agent 提供作用域密钥
- 版本固定、本地副本校验与上游变更审查
- 多用户共享库，支持个人收藏、共享备注与私有上传

## 适用场景

- 把 Hugging Face 模型下载到自有存储并固定版本
- 让 AI agent 通过 MCP/API 管理模型库的下载与校验
- 在命名存储位置之间迁移托管模型，可选 S3 后端

## 场景标签

 · 领域:AI 基础设施/模型管理

## 证据(README 行号)

> L6:  Download Hugging Face models onto storage you control. Pin revisions, verify local copies, track upstream changes, 
> L11:  Agent operations Built-in MCP and API, with scoped keys for model discovery, downloads, verification, and moves.
> L24: Weighthouse ships as a container. You need Docker and two host directories: one for model files, one for applicatio

## 星数曲线

```mermaid
xychart-beta
    title "weighthouse/weighthouse 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6 --> 27
    line [7, 10, 22, 25, 26, 26]
```

2026-11-02 7 → 2026-12-18 26（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d9e0f2d935d2` · [字段定义](../../DATASET.md)*
