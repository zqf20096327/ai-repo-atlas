# envhaven/envhaven

⭐ 28 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/envhaven/envhaven) · [官网](https://envhaven.com) · 组织维护

**为 AI 编码代理提供预装 17 个 CLI 工具的自托管容器工作区**

一个 Docker 镜像加 Haven CLI 组成的 Linux 开发环境：镜像内预装 17 个 AI 编码代理 CLI（Claude Code、Codex、OpenCode 等）及 Node.js、Python、Go、Rust 等运行时，代理默认拥有容器内完全权限、无需逐项确认，本地机器不被改动。支持浏览器内 code-server 直接使用，或通过 Haven CLI 与本地编辑器做约 200ms 双向文件同步，代理在容器内运行；会话跨设备持久保留。提供自托管（Docker）与付费托管（$12/mo 起）两种模式。不预设 API key，需自行配置。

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

- 镜像内置 17 个 AI 编码代理 CLI，开箱即用
- 容器提供隔离，代理默认完全权限、无确认弹窗
- Haven CLI 支持本地编辑器与容器间约 200ms 双向同步
- 会话与开发服务器持续运行，可从任意设备恢复

## 适用场景

- 在一台服务器上自托管预配置的 AI 编码环境，多设备访问
- 让自主代理在容器中全权限运行，避免影响本地机器
- 保留本地定制编辑器的同时把代理任务放到远端容器执行
- 长期运行 24/7 的机器人脚本并随时接续会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: EnvHaven is an isolated, remote environment with every major AI coding tool built-in. The container provides the is
> L29: The landscape moves too fast to manage manually. EnvHaven ships with 17 AI CLI tools (Claude Code, OpenCode, Codex,
> L96: ### AI Coding Agents

## 星数曲线

```mermaid
xychart-beta
    title "envhaven/envhaven 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2027-01-01 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2580f133e433` · [字段定义](../../DATASET.md)*
