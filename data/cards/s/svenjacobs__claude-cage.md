# svenjacobs/claude-cage

⭐ 18 · Dockerfile · 推送 2026-07-06 · [GitHub](https://github.com/svenjacobs/claude-cage) · 个人维护

**在隔离的 Podman 沙箱中运行 Claude Code**

一个 Shell 工具：构建面向 Node.js 与 Android 开发的容器镜像（预装 Claude Code、Android SDK 与 JDK），并把当前工作目录挂载到 /workspace 后在其中启动 Claude Code。配置与历史保存在命名 Podman 卷中以跨会话持久化，同时不触碰宿主主目录。容器内参数原样转发给 claude 命令；容器内不支持 git commit，需在宿主机提交。要求宿主机安装 Podman（推荐 rootless 模式）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 容器隔离：Claude Code 只能访问显式挂载的目录
- 命名卷保存 ~/.claude 配置与历史，支持 --volume 多实例
- 首次使用自动构建镜像，--rebuild 可随时重建
- 参数原样转发，提供完整 Claude Code CLI

## 适用场景

- 在不受信任的项目目录中让 Claude Code 运行而不暴露宿主文件系统
- 同一机器维护多套独立的 Claude Code 配置与历史
- 为 Node.js/Android 项目快速准备带 SDK 的 Claude Code 环境

## 场景标签

 · 领域:开发工具/安全隔离

## 证据(README 行号)

> L3: Run Claude Code in an isolated Podman sandbox.
> L9: - **Isolation** — Claude Code runs inside a container; it cannot reach your host filesystem beyond the directory you

## 星数曲线

```mermaid
xychart-beta
    title "svenjacobs/claude-cage 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 19
    line [11, 14, 15, 16, 15, 16, 17, 18, 18]
```

2026-12-12 11 → 2027-01-01 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `886b5a3ab26e` · [字段定义](../../DATASET.md)*
