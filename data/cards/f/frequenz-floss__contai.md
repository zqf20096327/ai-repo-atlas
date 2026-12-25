# frequenz-floss/contai

⭐ 62 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/frequenz-floss/contai) · 个人维护

**用 Docker 沙箱运行 AI CLI 工具，保护宿主系统**

一个基于 Docker 的沙箱包装脚本，将 OpenCode、Claude Code、Gemini CLI、Codex CLI、Copilot CLI 等预装 AI CLI 工具隔离在容器内运行。启动时按宿主 UID/GID 构建镜像，持久化容器 home 目录，自动挂载当前工作目录，并在启动时自动配置 RTK；内置 pkgx 支持免 root 安装额外工具。主机端仅需 Docker 与 bash；已知问题是目前主要针对 OpenCode 测试。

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

- 预装 OpenCode、Codex、Copilot、Gemini、Claude Code、RTK 等工具
- 宿主 UID/GID 映射与持久化容器 home 目录
- 启动时自动配置 RTK，并支持 Copilot 项目级集成
- 提供 contai-oauth 辅助完成容器内工具的浏览器 OAuth 登录

## 适用场景

- 在容器内安全运行 AI 编码 CLI 而不开放整个系统访问
- 多台/多用户环境下统一管理 AI CLI 工具的配置与凭据
- 通过符号链接以原工具名直接调用沙箱内工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: `contai` is a very opinionated Docker-based sandbox for running AI CLI tools
> L9: - **Sandboxed Environment**: Runs AI CLI tools in an isolated Docker container
> L35: On the host you need Docker, usable

## 星数曲线

```mermaid
xychart-beta
    title "frequenz-floss/contai 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-25"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-11-26 61 → 2026-12-25 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `89114af452e5` · [字段定义](../../DATASET.md)*
