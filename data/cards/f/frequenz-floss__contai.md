# frequenz-floss/contai

⭐ 62 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/frequenz-floss/contai) · 个人维护

**用 Docker 沙箱安全运行 AI CLI 工具的脚本**

一个基于 Docker 的沙箱脚本，把 OpenCode、Codex CLI、Copilot CLI、Gemini CLI、Claude Code 等 AI CLI 工具隔离在容器中运行，避免其直接访问宿主系统。机制包括：宿主 UID/GID 映射保证文件权限、持久化容器 home 目录、自动挂载当前工作目录、启动时自动配置 RTK、可定义 sidecar 容器托管凭据、contai-oauth 辅助完成容器内 OAuth 登录。限制：容器可修改项目且有网络访问；宿主需 Docker 与 bash，可符号链接为工具名直接调用。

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

- 预装 OpenCode、Codex、Copilot、Gemini、Claude Code 等 AI CLI 工具
- 持久化 home 目录与 UID/GID 映射，容器会话间配置保留
- sidecar 容器可托管凭据，仅向 AI 容器暴露服务
- contai-oauth 解决容器内 OAuth 浏览器回调问题

## 适用场景

- 想运行 AI 编码 CLI 但不希望它直接访问整个系统
- 为 AI 工具持久保存配置并跨会话复用
- 让 AI 容器调用本地服务而不暴露凭据

## 场景标签

 · 领域:开发者工具/容器沙箱

## 证据(README 行号)

> L3: `contai` is a very opinionated Docker-based sandbox for running AI CLI tools
> L9: - **Sandboxed Environment**: Runs AI CLI tools in an isolated Docker container
> L45: On the host you need Docker, usable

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `03d6469289b9` · [字段定义](../../DATASET.md)*
