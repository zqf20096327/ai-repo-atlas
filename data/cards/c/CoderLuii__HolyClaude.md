# CoderLuii/HolyClaude

⭐ 2,705 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CoderLuii/HolyClaude) · [官网](https://holyclaude.coderluii.dev) · 个人维护

**为开发者打包 Claude Code 等 AI 编码工具的 Docker 工作站镜像**

一个将 Claude Code、Web UI、无头浏览器（Chromium/Xvfb/Playwright）、8 个 AI CLI 及 50+ 开发工具打包进单个 Docker 镜像的项目，通过 docker compose 一键启动。用户复用已有的 Anthropic 订阅（OAuth 登录或 API key），项目本身不中转凭证；提供 Full/Slim 两种镜像变体、AMD64/ARM64 双架构构建，使用 s6-overlay 管理进程，绑定挂载持久化配置与工作区。运行依赖已安装的 Docker 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键容器化部署 Claude Code 与 Web UI（默认端口 3001）
- 捆绑 8 个 AI CLI：Gemini CLI、OpenAI Codex、Cursor、Junie、OpenCode、Pi 等
- 内置无头浏览器环境：Chromium + Xvfb + Playwright（shm_size 2g）
- 支持复用现有 Anthropic 订阅认证，不中转凭证

## 适用场景

- 在浏览器中远程使用 Claude Code 进行编码
- 在 VPS 或 NAS 上搭建随身 AI 开发环境
- 免去手动配置 Chromium、Xvfb 与权限问题直接开箱开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: One command. Full AI development workstation. Claude Code, web UI, headless browser, 8 AI CLIs, 50+ dev tools — con
> L121: HolyClaude bundles those tools in one Docker image.
> L142: HolyClaude runs the **official Claude Code CLI** from Anthropic. Your existing account works out of the box.

## 星数曲线

```mermaid
xychart-beta
    title "CoderLuii/HolyClaude 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2685 --> 2706
    line [2687, 2686, 2687, 2689, 2691, 2688, 2690, 2692, 2697, 2698, 2699, 2700, 2701, 2704, 2705, 2704, 2703, 2705, 2705]
```

2026-12-04 2,687 → 2027-01-02 2,705（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `e403ab841131` · [字段定义](../../DATASET.md)*
