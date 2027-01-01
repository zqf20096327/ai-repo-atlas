# j-i-l/contAIn

⭐ 10 · Shell · NOASSERTION · 推送 2026-10-20 · [GitHub](https://github.com/j-i-l/contAIn) · 个人维护

**为 OpenCode 编码 agent 提供容器化隔离沙箱环境**

cont[AI]n 用 rootful Podman 容器运行 OpenCode 编码 agent，使其只能读写指定的项目目录，同时保持与宿主系统隔离。机制包括 UID/GID 与宿主用户映射、systemd Quadlet 服务管理、文件监听服务修正新文件权限、按小时定时提交容器状态以保留已安装工具、交互式 TUI 连接头less 服务器，以及生成的 OpenCode 权限策略文件硬性拒绝项目路径之外的一切访问。运行需 Linux、systemd 250+、Podman 4.0+ 与 jq，容器限制 2GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rootful Podman 容器内运行 OpenCode，仅挂载指定项目目录读写
- 生成的 v2 policies 文件硬性拒绝项目路径外的访问，仓库无法削弱
- systemd Quadlet 服务管理与 socket 按需启动（空闲 20 分钟后停止）
- 每小时定时提交容器状态，保留已安装工具与缓存

## 适用场景

- 让 AI 编码 agent 在隔离沙箱中修改我的项目文件
- 限制 agent 只能访问指定目录与敏感文件之外的内容
- 通过 TUI 或 neovim 插件连接容器内运行的 OpenCode 服务器

## 场景标签

 · 领域:开发工具/安全隔离

## 证据(README 行号)

> L14: cont[AI]n provides a secure, containerized environment for running an AI coding assistant that can read and write f
> L20: cont[AI]n creates a sandboxed environment where an AI coding agent (OpenCode) can:
> L273: - **Sandbox policy enforced by OpenCode** — A generated v2 `policies` file

## 星数曲线

```mermaid
xychart-beta
    title "j-i-l/contAIn 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6d2afcf691e2` · [字段定义](../../DATASET.md)*
