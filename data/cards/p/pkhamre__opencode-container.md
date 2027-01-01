# pkhamre/opencode-container

⭐ 76 · Shell · 推送 2026-12-29 · [GitHub](https://github.com/pkhamre/opencode-container) · 个人维护

**以安全加固容器隔离运行 OpenCode CLI 的启动器**

将 OpenCode CLI 封装在 Docker/Podman 容器中运行：只读根文件系统、移除全部 Linux capabilities、禁止提权、以非 root 用户运行，并施加 4 GB 内存/4 CPU 默认限额。API 密钥以文件形式挂载到 /run/secrets 而非命令行传入；当前目录挂载为唯一可写工作区，会话与配置持久化在 ~/.opencode-container/。提供包装脚本、Makefile 构建流程及代理/自定义 CA 构建支持。面向需要在隔离环境中运行 OpenCode 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层容器安全限制：只读根文件系统、cap-drop=ALL、no-new-privileges、非 root 用户
- 文件式密钥管理：API key 挂载只读、不进入镜像或命令行
- 当前目录作为唯一可写工作区，会话/缓存/设置持久化于 ~/.opencode-container/
- 支持 Docker 与 Podman 双引擎，含 SELinux :Z 标签适配

## 适用场景

- 在隔离容器中运行 OpenCode 处理本机项目代码
- 为 AI 编码 agent 的运行配置资源限额与密钥隔离
- 在 SELinux/Fedora 环境下以容器方式运行 AI CLI 工具
- 通过 --host-access 让容器内 agent 访问宿主机服务（如本地网关）

## 场景标签

 · 领域:开发者工具/AI Agent 运行环境

## 证据(README 行号)

> L3: Run the OpenCode CLI inside a locked-down container (Docker or Podman): read-only root filesystem, all Linux capabil
> L28: The OpenCode TUI starts inside the container. Your current directory is mounted at `/workspace`; sessions, cache, a

## 星数曲线

```mermaid
xychart-beta
    title "pkhamre/opencode-container 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 65 --> 77
    line [66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 76]
```

2026-12-02 66 → 2027-01-01 76（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `db2bdeb07650` · [字段定义](../../DATASET.md)*
