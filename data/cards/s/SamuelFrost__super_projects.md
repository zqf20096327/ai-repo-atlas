# SamuelFrost/super_projects

⭐ 26 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/SamuelFrost/super_projects) · 个人维护

**给开发团队与 AI agent 的容器化共享开发环境模板**

以 devcontainer 为载体的父目录级开发环境模板：将 Docker、工具链、桌面 GUI、AI 工具配置、公司内部工具以 git 仓库形式固化，团队成员通过 IDE 或 Dev Containers CLI 获得一致的容器环境；各项目作为独立仓库放入该目录。内置 Ubuntu 24.04 镜像，提供 XFCE+VNC/noVNC 桌面、SSH agent 转发、known_hosts 只读挂载、Docker outside of Docker、mise 版本管理与 Chrome 远程调试端口等。通过 fork 重命名实现组织级分发与上游更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- devcontainer/Docker Compose 双启动路径，支持 IDE 与纯 CLI 使用
- SSH agent 转发与 known_hosts 只读挂载，容器内直接使用主机密钥
- XFCE 桌面 GUI 经浏览器 noVNC 访问（localhost:6080）
- 预置 Gemini/Cursor/VS Code/Claude/Codex 的 AI 工具配置

## 适用场景

- 为团队统一开发环境配置，免去逐机逐项目手工搭建
- 让 AI agent 在带有预置工具与行为指引的容器内工作
- 组织以 fork 方式分发并持续同步上游环境更新

## 场景标签

 · 领域:开发者工具/开发环境

## 证据(README 行号)

> L5: `super_projects` is a template for a containerized development environment designed to be your projects' parent dire
> L7: It is intended to be used as a template for your company's work environment with convenient tools for development an
> L143: - AI tooling configurations for Gemini, Cursor, VS Code, Claude, and Codex.

## 星数曲线

```mermaid
xychart-beta
    title "SamuelFrost/super_projects 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-20 24 → 2026-12-19 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `713501ea2811` · [字段定义](../../DATASET.md)*
