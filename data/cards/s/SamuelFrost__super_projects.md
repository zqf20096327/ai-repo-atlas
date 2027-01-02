# SamuelFrost/super_projects

⭐ 25 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/SamuelFrost/super_projects) · 个人维护

**团队共享的容器化开发环境模板，内置 AI 工具**

以 Dev Container 形式提供的父目录级开发环境模板：通过 Docker 与 devcontainer.json 将工具链、桌面 GUI、AI CLI 等配置编码进仓库，经 git 在团队间共享，各项目作为独立仓库放在其内。基于 Ubuntu 24.04 模块化镜像，用单一 feature_config.yaml 开关控制每个安装项与 sidecar；最小配置约 78 MB。默认含 git/gh、Docker CLI、Node.js、Python、mise、XFCE+VNC 桌面等，本地 LLM（Ollama）等 AI 功能默认关闭需手动开启。支持 VS Code/Cursor/CLI/纯 Docker Compose 启动，含 SSH agent 转发机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 feature_config.yaml 开关控制所有 Dockerfile 安装、sidecar 与卷
- 浏览器可访问的 XFCE + VNC + noVNC 桌面 GUI（端口 6080）
- SSH agent 自动转发（支持 1Password、Docker Desktop 桥接）
- 最小全关配置约 78 MB，零 apt-get、零 sidecar

## 适用场景

- 团队统一开发环境配置，新成员克隆即用
- 为 AI agent 提供带工具与桌面 GUI 的容器工作区
- 在一处维护公司内部工具与 AI CLI 的分发

## 场景标签

 · 领域:开发者工具/开发环境

## 证据(README 行号)

> L5: `super_projects` is a template for a containerized development environment designed to be your projects' parent dire
> L7: It is intended to be used as a template for your company's work environment with convenient tools for development an
> L150: - Opt-in IDEs, AI CLIs, local LLM (Ollama + Gemma 4), and unobtrusive agent attributes under `.agents/`

## 星数曲线

```mermaid
xychart-beta
    title "SamuelFrost/super_projects 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 25, 25]
```

2026-12-03 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `432af9512f41` · [字段定义](../../DATASET.md)*
