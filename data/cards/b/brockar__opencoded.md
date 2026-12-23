# brockar/opencoded

⭐ 18 · Shell · 推送 2026-12-05 · [GitHub](https://github.com/brockar/opencoded) · 个人维护

**用 Docker 容器运行 OpenCode 的基础设施仓库**

将 OpenCode 2 打包进 Docker 镜像（Debian 标准版与 Alpine 精简版），通过 Docker Compose 或 docker run 以 Web（浏览器，端口 4096）或终端 TUI 两种模式运行；支持持久化设置、会话与凭据、挂载 SSH 密钥做 Git 操作、每项目独立容器与端口，并提供 helper 脚本、shell 别名安装、镜像自定义与每日自动更新发布的 GitHub Actions 工作流。面向需要在容器中运行 OpenCode 的开发者。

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

- Docker Compose 与 docker run 两种启动方式，Web/TUI 双模式
- 重启后保留设置、会话与 provider 凭据
- 每项目一容器、独立端口与数据目录隔离
- GitHub Actions 每日检查更新并发布 GHCR 镜像

## 适用场景

- 在容器中为每个项目隔离运行一个 OpenCode 实例
- 通过浏览器访问远程服务器上的 OpenCode
- 自定义镜像安装额外系统包并本地重建

## 场景标签

 · 领域:开发工具/容器化基础设施

## 证据(README 行号)

> L7: This container runs OpenCode 2 inside Docker, in web or terminal mode.
> L11: - Use OpenCode in a browser or terminal.

## 星数曲线

```mermaid
xychart-beta
    title "brockar/opencoded 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 15 --> 19
    line [16, 18, 18]
```

2026-11-24 16 → 2026-12-23 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `432e938f4550` · [字段定义](../../DATASET.md)*
