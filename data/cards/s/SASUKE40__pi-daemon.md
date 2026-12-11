# SASUKE40/pi-daemon

⭐ 34 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/SASUKE40/pi-daemon) · 个人维护

**把 Pi 编码 agent 跑成持久会话，手机 PWA 远程访问**

以守护进程形式运行 Pi 编码 agent 的服务器组件：在持久会话中承载模型与工具调用，通过本机回环端口提供移动端 PWA 界面，支持 Tailscale Serve 或 Cloudflare Tunnel + Access 精确邮箱策略两种接入方式。提供 curl 一行安装向导、Docker/Compose 镜像、Nix flake 与 Home Manager 模块；会话可在浏览器关闭或网关重启后继续，支持多会话并行与自定义模型配置（models.json）。安全模型是单邮箱授权而非逐操作确认。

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

- 持久会话运行 Pi 编码 agent，浏览器关闭不中断运行
- Cloudflare Tunnel + Access 单邮箱策略，向导自动创建资源并支持二维码授权
- 提供 Docker/Compose、Nix flake、Home Manager 三种部署方式
- 通过 models.json 接入 Ollama、LM Studio、vLLM 等自定义模型后端

## 适用场景

- 在手机上远程控制家或服务器里的编码 agent 会话
- 用 Cloudflare Tunnel 让无公网端口的机器可安全访问
- 在无头开发板上通过二维码完成云隧道授权
- 为多个项目并行维护可恢复的编码 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Pi Daemon runs the Pi coding agent in a persistent server session, serves a focused mobile PWA on loopback, and make
> L100: Pi Daemon loads Pi's standard custom model configuration from `<agentDir>/models.json` (normally `~/.pi/agent/mode
> L130: Type `/` at the start of the web composer to discover Pi's complete public built-in command set together with ever

## 星数曲线

```mermaid
xychart-beta
    title "SASUKE40/pi-daemon 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-19", "2026-12-11"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-12 32 → 2026-12-11 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0e82b81c635a` · [字段定义](../../DATASET.md)*
