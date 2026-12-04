# CoderLuii/HolyClaude

⭐ 2,687 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CoderLuii/HolyClaude) · [官网](https://holyclaude.coderluii.dev) · 个人维护

**容器化 AI 编码工作站：Claude Code+Web UI+多 CLI 一键启动**

以 Docker 镜像交付的 AI 开发环境：预装官方 Claude Code CLI、CloudCLI Web UI、无头浏览器（Chromium+Xvfb+Playwright）、8 个 AI 编码 CLI 与 50+ 开发工具，提供 Full/Slim 两种镜像变体和 AMD64/ARM64 架构。用户复用已有的 Anthropic 订阅或 API key，凭证由容器内工具直接对接各服务商，项目本身不做凭证中转。通过 docker compose 启动，Web UI 暴露在 3001 端口，支持 Linux/macOS/Windows WSL2 与 NAS 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 docker compose up -d 启动完整 AI 编码工作站
- 直接运行官方 Claude Code CLI，支持 Max/Pro 订阅 OAuth 或 API key
- 捆绑 8 个 AI CLI（Codex、Gemini、Cursor、OpenCode 等）与无头浏览器环境
- Full/Slim 双镜像变体，支持 AMD64/ARM64 多架构

## 适用场景

- 在浏览器里使用 Claude Code 而不装本地环境
- 在 NAS/VPS 上部署一个随时可用的远程 AI 编码环境
- 一次容器化获得多 AI CLI 和 Playwright 测试环境

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: One command. Full AI development workstation. Claude Code, web UI, headless browser, 8 AI CLIs, 50+ dev tools — con
> L59: **This runs the real Claude Code CLI.** Not a wrapper. Not a proxy. Not a knock-off.
> L121: HolyClaude bundles those tools in one Docker image.

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyClaude 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2580 --> 2696
    line [2601, 2602, 2589, 2633, 2651, 2656, 2658, 2659, 2662, 2661, 2662, 2671, 2675, 2676, 2678, 2680, 2679, 2680, 2682, 2684, 2685, 2687, 2687]
```

2026-11-01 2,601 → 2026-12-04 2,687（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `4b4200416621` · [字段定义](../../DATASET.md)*
